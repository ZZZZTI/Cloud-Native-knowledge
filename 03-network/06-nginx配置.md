> Nginx 配置：常用命令、配置目录结构、nginx.conf 全貌、HTTPS 站点
> 常见问题排查与 keepalived + VIP 高可用
------

### 常用命令

```Shell
nginx -t                   # 检查配置文件语法
nginx -s reload            # 重载
nginx -s stop/quit         # 停止服务
nginx -c conf/nginx.conf   # 启动配置文件
nginx -V/v                 # 查看编译参数和版本
nginx -T                   # 测试并打印全部配置
nginx -T | grep server_name
nginx -s reopen            # 重新打开日志文件
ps -ef | grep nginx        # 看 master/worker 进程数，验证 worker_processes

# 启用新站点(创建软连接)
sudo ln -s /etc/nginx/sites-available/newsite  /etc/nginx/sites-enabled/
```

### 配置文件路径

```
文件/目录 (常见路径)                   作用说明
/etc/nginx/nginx.conf               服务器全局配置
/etc/nginx/sites-available/         存放所有站点的配置
/etc/nginx/sites-available/default  站点模版
/etc/nginx/sites-enabled/           存放生效站点的软链接
/var/www/mysite/index.html          站点根目录/首页文件
/var/log/nginx/access.log           访问日志
/var/log/nginx/error.log            错误日志
```

### nginx.conf（总配置文件结构）

```conf
# 全局配置
user www-data;                         # 运行进程的用户
worker_processes auto;                 # 工作进程数
pid /run/nginx.pid;                    # 进程pid
error_log /var/log/nginx/error.log;    # 错误日志
include /path;                         # 引入其他配置文件

# 事件模型
events {
    worker_connections 1024;           # 每个进程最大连接数
    use epoll;                         # 事件驱动模型
    multi_accept on;                   # 一次事件循环尽量多接受新连接
}

# 网站协议配置
http {
    include /etc/nginx/conf.d/*.conf;  # 引入其他站点配置文件
    sendfile on;                       # 启用高效文件传输
    keepalive_timeout 65;              # 长连接超时时间
    access_log/error_log path;         # HTTP 层面的访问日志和错误日志
    gzip on;                           # 压缩 
    charset utf-8;                     # 字符

    # 安全与基础限制
    server_tokens off;                 # 隐藏响应头 Nginx 版本号
    autoindex off;                     # 禁止目录列表
    client_max_body_size 10m;          # 限制请求体大小，直接解决 413

    # 日志自定义格式
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" '
                '"$http_user_agent" "$http_x_forwarded_for"';

    # 访问日志缓冲，减少磁盘 IO；静态资源 location 可 access_log off;
    access_log /var/log/nginx/access.log main buffer=16k;

    # 限流配置：登录、短信、搜索等接口的第一道防线
    limit_req_zone $binary_remote_addr zone=per_ip:10m rate=5r/s;
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;
    # rate=5r/s   稳态速率，Nginx 按毫秒级精度平滑放行
    # burst=10    允许瞬时突发的排队数
    # nodelay     突发请求也立即处理，但受速率限制约束
    # limit_conn  限制单 IP 并发连接数，抵御连接耗尽型攻击

    # 负载均衡算法（默认轮询）
    upstream backend_servers {
        ip_hash/least_conn;             # 用户粘性算法/最少连接算法
        server localhost:3001 weight=2 max_fails=3 fail_timeout=30s; # 加权算法
        server localhost:3002 weight=3 max_fails=3 fail_timeout=30s;
        server localhost:3003 backup;   # 备用服务器
        keepalive 32;                   # 与后端保持的空闲长连接数
    }

    # 一个 server 块代表一个虚拟主机 (网站)
    server {
        listen 80 default_server;       # 监听IPv4的80端口，并设为默认服务器
        listen [::]:80 default_server;  # 监听IPv6的80端口
        root/alias /var/www/mysite;     # 网站根目录[拼接/不拼接路径]
        server_name nbbro666.com;       # 网站域名
        index index.html;               # 默认首页文件
        error_page 404 /404.html;       # 自定义错误页面

        # 安全响应头，低成本高收益
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;	

        # 反向代理，请求发到后端
        location /api/ {
            try_files $uri $uri/ =404;  # 按顺序尝试文件/目录
            proxy_pass http://backend_servers;
            proxy_http_version 1.1;     # keepalive 必须用 HTTP/1.1
            proxy_set_header Connection "";  # 清除默认 close，启用长连接
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            # 缓存配置:超时要分维度，不要全局盲目调大
            proxy_connect_timeout 5s;   # 与后端建立 TCP 连接超时
            proxy_send_timeout 30s;     # 向后端发送请求超时
            proxy_read_timeout 30s;     # 等待后端响应超时，504 常见调整点

            # 缓存配置：proxy_cache_path 放 http 上下文
            # proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m inactive=60m;
            # proxy_cache api_cache;
            # proxy_cache_valid 200 302 10m;
        }

        # 登录接口限流(location优先级：  = /path     ^~ /prefix/      ~ / ~* )
        location = /api/login { 
            limit_req zone=per_ip burst=10 nodelay;
            limit_req_status 429;
            limit_conn conn_per_ip 20;
            proxy_pass http://backend_servers;
        }
        
        # 动静分离
        location ~* \.(jpg|jpeg|png|gif|ico|svg|webp)$ {
            expires 30d;                          # 浏览器缓存 30 天
            add_header Cache-Control "public, immutable";
            access_log off;                       # 不记录日志，减少 IO
        }
        # SPA 单页应用：刷新二级路由不 404，必须有 /index.html 回落
        location / {
            try_files $uri $uri/ /index.html;
        }
    
    }
    
    server {
    ...........
    }
}
```

### https站点配置

```conf
# ============ 443 站点：最小可用 + 生产常用参数 ============
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;                          # 1.25.1+ 的独立指令；旧版写 listen 443 ssl http2;
    server_name example.com;

    # ---- 证书 ----
    ssl_certificate          /etc/nginx/ssl/example.com.fullchain.pem;   # ⚠️ 必须是「全链」
    ssl_certificate_key      /etc/nginx/ssl/example.com.key;
    ssl_trusted_certificate  /etc/nginx/ssl/example.com.chain.pem;       # 只给 OCSP stapling 用

    # ---- 协议与套件 ----
    ssl_protocols       TLSv1.2 TLSv1.3;        # 不要留 TLSv1 / TLSv1.1
    ssl_ciphers         ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;              # TLS1.3 时代交给客户端选，off 更优

    # ---- 会话复用：减少握手开销 ----
    ssl_session_cache    shared:SSL:10m;        # 10MB 约可存 4 万个会话
    ssl_session_timeout  1d;
    ssl_session_tickets  off;                   # 关闭 ticket（前向安全性更好）

    # ---- OCSP stapling：吊销状态由服务器代查 ----
    ssl_stapling         on;
    ssl_stapling_verify  on;
    resolver             8.8.8.8 114.114.114.114 valid=300s;
    resolver_timeout     5s;

    # ---- HSTS：强制浏览器后续只走 HTTPS ----
    # ⚠️ 上线前确认全站（含所有子域）都能用 HTTPS，否则会把用户锁死在打不开的页面
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    root  /var/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# ============ 80 端口只做跳转 ============
server {
    listen      80;
    listen [::]:80;
    server_name example.com;

    # return 比 rewrite 高效，且不会二次匹配 location
    return 301 https://$host$request_uri;
}
```

### 常见问题排查

```text
502 Bad Gateway：后端挂了或超时，检查后端服务、proxy_pass 地址、超时配置。
504 Gateway Timeout：后端响应超时，调大 proxy_read_timeout。
413 Request Entity Too Large：请求体太大，调大 client_max_body_size。
499：客户端主动断开，一般是后端处理太慢。
403 Forbidden：权限问题，检查目录权限、index 文件、autoindex。
404 Not Found：路径不对，检查 root 或 alias、location 匹配。
跨域失败：检查 add_header 配置和 OPTIONS 处理。
```


### 五、高可用 VIP（keepalived）

#### 5.1 VRRP 在做什么

```text
两台机器共享一个虚拟 IP（VIP），只有 master 持有并响应 ARP
master 定时发 VRRP 心跳，backup 收不到就认为 master 挂了，接管 VIP
切换时间 = advert_int × 3（默认 1s × 3 = 3s）

用途：nginx/HAProxy 双机热备、MySQL 主库切换、K8s 控制面 VIP
```

#### 5.2 安装与配置

```Shell
dnf install -y keepalived
vi /etc/keepalived/keepalived.conf
```

```text
vrrp_instance VI_1 {
    state MASTER                  # 另一台写 BACKUP
    interface eth0                # 承载 VIP 的网卡
    virtual_router_id 51          # 同一组必须一致（0-255）
    priority 100                  # MASTER 要高（另一台写 90）
    advert_int 1                  # 心跳间隔秒
    authentication {
        auth_type PASS
        auth_pass K8sHa123        # 同一组必须一致，最多 8 位
    }
    virtual_ipaddress {
        192.168.1.100/24 dev eth0 label eth0:vip
    }
}
```

```Shell
systemctl enable --now keepalived

# 验证：master 上能看到 VIP
ip addr show eth0 | grep 192.168.1.100
# 抓 VRRP 心跳
tcpdump -i eth0 -nn proto 112 -c 5

# 测试切换：在 master 上停掉 keepalived，backup 应在 3 秒内接走 VIP
systemctl stop keepalived
# 观察业务是否中断（配合 arping 让交换机更新 MAC 表）
```

#### 5.3 带健康检查（后端服务挂了才切换）

```text
vrrp_script chk_nginx {
    script "/usr/bin/curl -sf -o /dev/null http://127.0.0.1/healthz"
    interval 2                    # 每 2 秒检查一次
    weight -20                    # 失败时优先级 -20（100 → 80，低于 backup 的 90）
    fall 2                        # 连续失败 2 次才算失败
    rise 2                        # 连续成功 2 次才算恢复
}

vrrp_instance VI_1 {
    ...
    track_script {
        chk_nginx
    }
}
```

#### 5.4 两个常见坑

```text
① 脑裂：两台都认为自己是 master
   原因：多播被交换机/防火墙拦了，心跳互相收不到
   处理：改用单播（unicast_peer）
        unicast_src_ip 192.168.1.10
        unicast_peer { 192.168.1.11 }

② VIP 生效但外部访问不通
   原因：交换机 ARP 表还指向旧 master 的 MAC
   处理：keepalived 会发免费 ARP，若没发或不生效，手动 arping
        arping -I eth0 -c 3 -U 192.168.1.100
```

------
