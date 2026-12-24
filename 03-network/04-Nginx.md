> Nginx 配置：常用命令、配置目录结构、nginx.conf 全貌、HTTPS 站点
> 
------

## 基础

### 常用命令

```Shell
nginx -t                   # 检查配置文件语法
nginx -s reload            # 重载
nginx -s stop/quit         # 强制/优雅停止服务
nginx -c conf/nginx.conf   # 启动配置文件
nginx -V/v                 # 查看编译参数和版本
nginx -T                   # 测试并打印全部配置
nginx -T | grep server_name
nginx -s reopen            # 重新打开日志文件
ps -ef | grep nginx        # 看 master/worker 进程数，验证 worker_processes

# 启用新站点(创建软连接)
ln -s /etc/nginx/sites-available/newsite  /etc/nginx/sites-enabled/
```

### 核心原理

```bash
nginx为什么快
事件驱动 + 非阻塞 I/O + 多进程 + 单线程 worker + 内存池 + 零拷贝 + 阶段化。
1. epoll 管大量连接，无需一连接一线程。
2. 非阻塞：没数据就注册事件，不空等。
3. master 管配置/信号，worker 独立处理，利用多核、互不影响。
4. worker 单线程：无线程切换和锁竞争。
5. 内存池：批量分配释放，减少碎片。
6. sendfile 零拷贝：内核页缓存直接发网卡。
7. 请求分阶段，模块各管一段。
------------------------------------------------------------
1. master-worker 多进程模型
   master：读配置、管理 worker、处理信号（reload/stop/升级）。
   worker：实际处理请求，单线程 + 事件驱动，同时处理大量连接。
   worker_processes auto;  # 一般等于 CPU 核心数

2. 异步非阻塞 + epoll
   请求等待后端时不阻塞 worker，挂起后继续处理其他就绪连接；
   后端返回后再继续处理。这是高并发能力的根本。
------------------------------------------------------------
正向代理 vs 反向代理

正向代理：代理客户端；客户端知道目标服务器；场景：VPN、科学上网。
反向代理：代理服务器；客户端不知道后端；场景：网站入口、负载均衡、隐藏后端。

反向代理流程：
  客户端 -> Nginx -> 后端服务器 -> Nginx -> 客户端
```

### 一次完整的请求链路

```text
┌──────────┐
│  客户端   │
└────┬─────┘
     │ ① TCP 连接 80 端口
     ▼
┌─────────────────────────────────────────────────────────┐
│ 操作系统内核                                              │
│  - 三次握手建立连接                                        │
│  - 把连接放入监听 socket 的 accept 队列                    │
└────┬────────────────────────────────────────────────────┘
     │ ② Worker 通过 epoll 感知到新连接，accept
     ▼
┌─────────────────────────────────────────────────────────┐
│ Nginx Worker 进程                                        │
│                                                         │
│  ③ 解析 HTTP 请求                                        │
│     method=GET  uri=/api/users  Host=app.mysite.com     │
│                                                         │
│  ④ 选 server 块                                         │
│     listen 80 + Host=app.mysite.com                     │
│     → 命中 server_name app.mysite.com;                   │
│                                                         │
│  ⑤ 选 location 块                                       │
│     URI=/api/users                                      │
│     → 最长前缀 /api/ → 命中 location /api/                │
│                                                         │
│  ⑥ 执行 location /api/ 里的 proxy_pass                   │
│     → 建立到 127.0.0.1:3000 的连接                        │
│     → 转发请求，附加 Host / X-Real-IP / X-Forwarded-*     │
└────┬────────────────────────────────────────────────────┘
     │ ⑦ 转发
     ▼
┌──────────────────┐
│ 后端应用 :3000    │
│ 处理 /api/users   │
└────┬─────────────┘
     │ ⑧ 返回响应 (JSON)
     ▼
┌─────────────────────────────────────────────────────────┐
│ Nginx Worker                                            │
│  ⑨ 接收后端响应                                          │
│  ⑩ 过滤处理（gzip、header 调整等）                        │
│  ⑪ 写 access_log                                       │
│  ⑫ 把响应写回客户端 socket                                │
└────┬────────────────────────────────────────────────────┘
     │
     ▼
┌──────────┐
│  客户端   │  收到 JSON 响应
└──────────┘
```

## 配置 

### nginx.conf（总配置文件结构）

```conf
# 全局配置
user www-data;                         # 运行进程的用户和组
worker_processes auto;                 # 工作进程数
worker_rlimit_nofile  65535;           # 每个worker可以打开的最大文件描述符数
pid /run/nginx.pid;                    # 进程pid
include /path;                         # 引入其他配置文件
error_log /var/log/nginx/error.log [warm];  # 错误日志和级别

# 事件模型
events {
    worker_connections 1024;           # 每个worker的最大连接数
    use epoll;                         # 指定事件驱动模型
    multi_accept on;                   # 一次事件循环尽量多接受新连接（高并发短连接）
    accept_mutex off;                  # 互斥方式接受新连接（高并发短连接）
}

# 网站协议配置
http {
    # 基础参数
    ...

    # 负载均衡算法
    upstream backend {
        ...
    }

    # 一个 server 块代表一个虚拟主机 (网站)
    server {
        ...
    }

    server {
        ...
    }
}

# 四层代理（可选）
stream {
    upstream backend {
        ...
    }
    server {
        ...
    }
}
```

### http块基础参数

```conf
http {
    # 字符
    charset utf-8;                     # 字符
    include mime.types;                # MIME类型映射表
    default_type  application/octet-stream; # 默认类型
    gzip on;                           # 压缩 

    # 日志
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    # 字段含义：客户端 IP、远程用户、时间、请求行、状态码、响应体大小、Referer、UA、X-Forwarded-For
    access_log  /var/log/nginx/access.log  main;

    # 连接传输
    keepalive_timeout  65;                           # 客户端长连接空闲超时（秒）
    sendfile           on;                           # 零拷贝发送静态文件
    tcp_nopush         on;                           # 配合 sendfile 攒包发送
    tcp_nodelay        on;                           # 尾包立即发送，降低延迟
    client_max_body_size  50m;                       # 允许的请求体最大值，上传/大 JSON 必调

    # 其他
    include /etc/nginx/conf.d/*.conf;  # 引入其他站点配置文件
    server_tokens off;                 # 隐藏响应头 Nginx 版本号

    # 限流配置：登录、短信、搜索等接口的第一道防线
    limit_req_zone $binary_remote_addr zone=per_ip:10m rate=5r/s;
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;
    # rate=5r/s   稳态速率，Nginx 按毫秒级精度平滑放行
    # burst=10    允许瞬时突发的排队数
    # nodelay     突发请求也立即处理，但受速率限制约束
    # limit_conn  限制单 IP 并发连接数，抵御连接耗尽型攻击
}
```

### 负载均衡算法

```conf
upstream xxx {
    # 1.默认轮询（后端服务器配置相同、运行无状态服务）
    server backend1.example.com;
    server backend2.example.com;
    # 2.加权算法（根据服务器性能不同加权，承担流量%=weight/allweight）
    server localhost:3001 weight=2 max_fails=3 fail_timeout=30s;
    server localhost:3002 weight=3 max_fails=3 fail_timeout=30s;
    # 3.最少连接算法（把新请求发给活跃连接数最少的服务器）
    least_conn;
    server backend1.example.com;
    server backend2.example.com;
    # 4.IP哈希（同一个 IP 的请求始终会落到同一台机器上）
    ip_hash;
    server backend1.example.com;
    server backend2.example.com;
    # 其他参数
    server localhost:3003 backup;   # 备用服务器
    server localhost:3003 down;     # 不可用服务器
    keepalive 32;                   # 与后端保持的空闲长连接数
}
```

### server块基础参数

```conf
server {
    # 监听
    listen 80 default_server;       # 监听IPv4的80端口，并设为默认服务器
    listen 443 ssl;                 # https监听
    listen [::]:80 default_server;  # 监听IPv6的80端口
    server_name nbbro666.com;       # 网站域名
    # 站点配置
    root  /var/www/mysite;          # 网站根目录[拼接路径]  alias /var/www/mysite/;[替换路径]
    index index.html;               # 首页文件
    # 日志
    access_log /var/log/nginx/api.access.log;
    error_log  /var/log/nginx/api.error.log warn;
    # https证书
    ssl_certificate      /etc/nginx/ssl/example.com.crt;   # 证书链（含中间证书）
    ssl_certificate_key  /etc/nginx/ssl/example.com.key;   # 私钥
    ssl_protocols        TLSv1.2 TLSv1.3;                  # 仅启用安全协议版本
    ssl_session_cache    shared:SSL:10m;                   # 会话复用，减少握手开销
    ssl_session_timeout  10m;                              # 会话缓存有效期
    # 安全响应头
    add_header X-Frame-Options "SAMEORIGIN" always;        # 禁止被其他站点用 iframe 嵌入
    add_header X-Content-Type-Options "nosniff" always;    # 禁止浏览器 MIME 嗅探
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;  # 跨域时只发送源站信息
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;  # HSTS：一年内强制 HTTPS

    # 错误页
    error_page  404  /404.html;                  # 404 时返回根目录下的 404.html
    error_page  500 502 503 504  /50x.html;      # 5xx 统一错误页

    # URI 匹配与处理
    location /?/ {
        ...
    }
    
    location /?/ {
        ...
    }
}
```

### location匹配

```bash
# root 和 alias 的区别
location /img/ { root /data; }   # 访问 /img/a.jpg -> /data/img/a.jpg
location /img/ { alias /data/; } # 访问 /img/a.jpg -> /data/a.jpg


# 修饰符优先级
顺序：= → ^~ → 正则（按配置文件顺序）→ 最长前缀。

修饰符	 含义	                   优先级
=	    精确匹配	               最高
^~	    前缀匹配且命中后不再检查正则  高
~	    正则匹配（区分大小写）	     中
~*	    正则匹配（不区分大小写）	 中
无修饰符 普通前缀匹配	            最低（取最长匹配）
```

### 核心功能

```conf
静态资源服务
# 按文件类型分流缓存策略
server {
    listen 80;
    server_name static.example.com;   # 静态资源专用域名
    root /var/www/static;             # 静态文件根目录

    # 带内容哈希的静态资源（JS/CSS/图片/字体），设置长期缓存
    location ~* \.(?:css|js|jpg|jpeg|png|gif|svg|woff2?)$ {
        expires 1y;                                          # 浏览器缓存 1 年
        add_header Cache-Control "public, immutable";        # immutable 告诉浏览器无需再发校验请求
        try_files $uri =404;                                 # 文件不存在直接 404，不回退到 index
        access_log off;                                      # 静态资源访问量大，关闭日志减少 I/O
    }

    # HTML 文件不缓存，确保用户总能拿到最新页面
    location ~* \.(?:html|htm)$ {
        expires -1;                                          # 立即过期
        add_header Cache-Control "no-cache, no-store, must-revalidate";  # 禁止任何层级缓存
    }
}
```

```conf
反向代理
server {
    listen 80;
    server_name app.example.com;

    # 所有 /api/ 开头的请求转发到本地 8080 的后端应用（后端应用监听本地端口，对外暴露）
    location /api/ {
        # 把真实客户端信息传给后端
        proxy_pass http://127.0.0.1:8080;                    # 后端地址；注意末尾斜杠的有无会影响 URI 拼接
        proxy_set_header Host              $host;            # 传递原始 Host，后端据此生成正确链接
        proxy_set_header X-Real-IP         $remote_addr;     # 客户端真实 IP
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;  # 追加客户端 IP 到代理链
        proxy_set_header X-Forwarded-Proto $scheme;          # 原始协议（http/https），后端判断是否需跳转
        # 超时设置
        proxy_connect_timeout 5s;   # 与后端建立 TCP 连接超时
        proxy_send_timeout 30s;     # 向后端发送请求超时
        proxy_read_timeout 30s;     # 等待后端响应超时，504 常见调整点
    }

    # /ws/ 的请求转发到 WebSocket 代理（长连接场景）
    location /ws/ {
        proxy_pass http://websocket_backend;         # 指向 WebSocket 后端（通常是 upstream 组）
        proxy_http_version 1.1;                      # WebSocket 握手要求 HTTP/1.1，默认 1.0 会失败
        proxy_set_header Upgrade    $http_upgrade;   # 透传 Upgrade 头
        proxy_set_header Connection "upgrade";       # 明确要求协议升级
        proxy_set_header Host       $host;           # 传递原始 Host
        proxy_read_timeout 3600s;                    # 长连接空闲超时，需大于客户端心跳间隔
    }

    # 健康检查接口
    location = /health {
        add_header  Content-Type  text/plain;   # 明确响应类型，纯文本用 text/plain，JSON 用 application/json
        return  200  "ok\n";            # 返回 200 即代表健康；探测方通常只看状态码，不看 Body
        access_log      off;            # 健康检查频率高，关闭访问日志避免日志膨胀
        log_not_found   off;            # 避免错误日志中反复出现“文件未找到”的记录
    }
}
```

```conf
代理缓存
# ---- 在 http 块中定义缓存区 ----
proxy_cache_path /var/cache/nginx                       # 缓存文件存放目录
                 levels=1:2                             # 两级目录哈希，避免单目录文件过多
                 keys_zone=my_cache:10m                 # 共享内存区名称和大小（只存元数据）
                 max_size=10g                           # 缓存数据磁盘上限
                 inactive=60m                           # 60 分钟未被访问的缓存项被淘汰
                 use_temp_path=off;                     # 临时文件直接写在缓存目录，避免跨盘拷贝

# ---- 在 server 块的 location 中启用 ----
server {
    # ...
    location /api/public/ {
        proxy_pass http://backend;

        proxy_cache        my_cache;                        # 引用 http 块定义的缓存区，不写则不缓存
        proxy_cache_valid  200 302 10m;                     # 200/302 响应缓存 10 分钟
        proxy_cache_key    "$scheme$request_method$host$request_uri";  # 缓存键，区分协议/方法/域名/URI
    }
}
```

```conf
请求限流
# ---- 在 http 块中定义限流区 ----
limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;   # 登录接口：每 IP 每分钟 5 次
limit_req_zone $binary_remote_addr zone=api_limit:10m   rate=30r/s;  # 普通 API：每 IP 每秒 30 次

# ---- 在 server 块的 location 中应用 ----
server {
    location /api/login {
        limit_req zone=login_limit burst=3 nodelay;   # 允许突发 3 个请求，nodelay 表示突发请求立即处理
        limit_req_status 429;                         # 超限返回 429 Too Many Requests
        # proxy_pass ...
    }

    location /api/ {
        limit_req zone=api_limit burst=10 nodelay;    # 普通接口允许突发 10 个
        # proxy_pass ...
    }
}
```

```conf
端口跳转
# 独立 server 块：只做 HTTP → HTTPS 跳转
server {
    listen       80;
    server_name  example.com;
    return 301 https://$host$request_uri;        # 保留原始路径和查询参数
}

server {
    listen       443 ssl;
    server_name  example.com;
    # ... SSL 配置 ...

    error_page 404 /404.html;                    # 404 时返回根目录下的 404.html
    location = /404.html {
        internal;                                # 禁止用户直接访问 /404.html
    }
}
```

```conf
日志logrotate 标准模板
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 nginx nginx
    sharedscripts
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}
```

## 实战

### 场景 1：Nginx 502 Bad Gateway

**现象**：浏览器返回 `502 Bad Gateway`，Nginx 错误日志出现 `connect() failed` 或 `upstream prematurely closed connection`。

**可能原因**：

- 上游服务未启动或端口不对
- 上游进程崩溃、连接被 reset
- 上游 DNS 解析失败
- 请求头/响应头过大
- SELinux 阻止 Nginx 访问上游

**排查命令**：

```bash
tail -f /var/log/nginx/error.log  # 实时跟踪日志
curl -vI http://127.0.0.1:8080/  # 带调试信息检查 HTTP 响应
ss -lntp | grep ':8080'  # 查看 TCP 监听端口
nginx -t  # 检查 Nginx 配置
getenforce  # 查看 SELinux 模式
ausearch -m avc -ts recent  # 查询审计日志
```

**处理命令**：

```bash
systemctl start <upstream>  # 启动服务
# 修正 proxy_pass / upstream 地址
nginx -t && nginx -s reload  # 检查配置并平滑重载
```

**注意**：502 是“网关收到无效响应”，不是“上游超时”；504 才是超时。

------

### 场景 2：Nginx 504 Gateway Timeout

**现象**：浏览器返回 `504 Gateway Timeout`，Nginx 日志出现 `upstream timed out`。

**可能原因**：

- 上游应用处理慢
- 数据库慢查询、锁等待
- `proxy_read_timeout` 太短
- 网络丢包、上游负载高

**排查命令**：

```bash
tail -f /var/log/nginx/error.log  # 实时跟踪日志
curl -o /dev/null -s -w '%{http_code} %{time_total}\n' http://127.0.0.1:8080/slow  # 只输出状态码和耗时
nginx -T | grep -E 'proxy_(connect|read|send)_timeout'  # 查看代理超时配置
# 应用侧
top  # 实时查看系统资源
jstack <PID>  # 导出 Java 线程栈
# MySQL
SHOW PROCESSLIST;  # 执行 MySQL 查询
```

**处理命令**：

```bash
# 先优化应用和数据库，再考虑调整超时
proxy_connect_timeout 5s;  # Nginx 代理超时配置
proxy_read_timeout 60s;  # Nginx 代理超时配置
proxy_send_timeout 60s;  # Nginx 代理超时配置

nginx -t && nginx -s reload  # 检查配置并平滑重载
```

**注意**：单纯调大超时会把问题拖得更久，先确认上游为什么慢。

------

### 场景 3：Nginx 413 Request Entity Too Large

**现象**：上传文件或 POST 大请求时返回 `413 Request Entity Too Large`，error.log 出现 `client intended to send too large body`。

**可能原因**：

- `client_max_body_size` 太小（默认 1m）
- 请求体超过上游/应用自己的限制
- 经过多层代理，某一层限制更小
- `client_body_buffer_size` 不是限制，别混淆

**排查命令**：

```bash
nginx -T | grep -E 'client_max_body_size|client_body_buffer_size'  # 查看限制
tail -n 50 /var/log/nginx/error.log  # 看 413 记录
curl -v -F 'file=@big.iso' http://127.0.0.1/upload  # 复现
```

**处理命令**：

```bash
# http/server/location 任一上下文
client_max_body_size 20m;  # 按业务调整
nginx -t && nginx -s reload  # 检查并重载
```

**注意**：413 也可能来自上游应用/网关，不一定是 Nginx；看 `$upstream_status` 和应用日志。

------

### 场景 4：Nginx 499 Client Closed Request

**现象**：access.log 出现 499，客户端提前断开，后端可能仍在处理。

**可能原因**：

- 上游响应慢，客户端超时/主动取消
- `proxy_read_timeout` 太长或太短
- 大响应/慢网络
- 客户端/浏览器/APP 设置了短超时

**排查命令**：

```bash
tail -f /var/log/nginx/access.log  # 看 499 和 request_time
nginx -T | grep -E 'proxy_(connect|read|send)_timeout'  # 超时配置
curl -o /dev/null -s -w '%{http_code} %{time_total}\n' --max-time 5 http://127.0.0.1/slow  # 模拟客户端超时
```

**处理命令**：

```bash
# 先优化上游，不要只调大超时
proxy_read_timeout 60s;  # 按业务调整
proxy_ignore_client_abort on;  # 客户端断开后继续等上游，谨慎使用
nginx -t && nginx -s reload
```

**注意**：499 是客户端主动断开，不是 Nginx 的错；重点查上游耗时和客户端超时。

------

### 场景 5：Nginx 403/404（静态资源）

**现象**：静态文件返回 403 Forbidden 或 404 Not Found，但文件明明存在。

**可能原因**：

- `root`/`alias` 路径拼错，`alias` 末尾斜杠问题
- 文件权限/属主不对，Nginx worker 读不了
- SELinux 上下文不对
- `index` 缺失、`autoindex off`
- `try_files`/SPA 回落没配
- 符号链接被 `disable_symlinks` 限制

**排查命令**：

```bash
nginx -T | grep -E 'root|alias|try_files|index|autoindex'  # 看路径配置
ls -l /var/www/site/index.html  # 看权限
namei -l /var/www/site/index.html  # 逐级看权限
curl -I http://127.0.0.1/index.html  # 看状态
tail -n 50 /var/log/nginx/error.log  # 看 Permission denied
getenforce; ls -Z /var/www/site  # SELinux
```

**处理命令**：

```bash
chown -R nginx:nginx /var/www/site  # 按发行版用户调整，Debian 是 www-data
chmod -R 755 /var/www/site
restorecon -Rv /var/www/site  # SELinux
# SPA 回落
location / { try_files $uri $uri/ /index.html; }
nginx -t && nginx -s reload
```

**注意**：403 是“拒绝访问”，404 是“找不到”；先区分是权限还是路径。`alias` 末尾斜杠很容易错。

