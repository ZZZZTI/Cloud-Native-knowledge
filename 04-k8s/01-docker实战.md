> Docker 实战：镜像与容器命令、Dockerfile 编写、Compose、资源限制、容器排障
> 重点是「能跑起来 + 出问题能查」，含 6 个容器故障剧本

------

### 容器和镜像管理命令

```bash
docker ps -a/l/q                     # 查看运行的容器[已停止/最近创建/只显示容器ID]
docker stop <容器ID>                  # 停止容器
docker start/restart <容器ID>         # 开启/重启容器
docker kill <容器ID>                  # 强制停止容器
docker rm <容器ID>                    # 删除容器
docker logs [-f] <容器名或ID>          # 查看日志
docker stats <容器ID>                  # 查看容器资源占用
docker stop $(docker ps -q)           # 停止所有运行中的容器
docker container prune -f             # 删除所有已停止的容器
docker exec -it <容器名或ID> bash      # 在容器中执行命令
docker cp [容器] [主机]/[主机] [容器]   # 复制文件到主机


docker images               # 查看本地镜像
docker pull/push <镜像名>    # 拉取/推送镜像到dockerhub
docker rmi <镜像名>          # 删除镜像
docker build -t <镜像名> .   # 构建镜像，. 表示当前目录


docker run [选项] <镜像名>    # 用镜像创建并启动容器
-d   # 后台运行
--rm  # 退出自动删除
-p <主机端口>:<容器端口>
--name <容器起名>
--network host/none/container:web # 通过网络来运行
-v <主机路径>:<容器路径>
-e <变量名>=<值>
docker system prune -a      # 清理所有停止的容器、未使用的网络和镜像
```

### Docker Compose

```yaml
docker-compose up -d [--build] # 启动所有服务[代码修改后]
docker-compose start           # 启动已停止的服务
docker-compose exec web sh     # 进入某个服务的容器
docker-compose config          # 查看生成的配置
docker-compose ps              # 查看运行状态
docker-compose logs [-f web]   # 查看日志
docker-compose top             # 查看资源占用
docker-compose stop            # 停止服务（保留容器）
docker-compose down            # 停止并删除所有容器、网络（保留卷）
docker-compose down -v         # 停止并删除容器、网络、卷

# docker-compose.yml
version: '3.8'  # Compose 文件版本
services:       # 定义服务
    web:        # 容器一（网络服务）
        image: nginx:alpine    # 镜像来源：image现成镜像/build从Dockerfile构建
        ports:
            - "8080:80"        # "宿主机:容器"
       #depends_on:            # 依赖关系
        volumes:
            - ./html:/usr/share/nginx/html
        networks:
            - my-network
    db:         # 容器二（数据库）
        image: mysql:8.0
        environment:           # 环境变量
            MYSQL_ROOT_PASSWORD: 123456
        #healthcheck:          # 健康检查
            test:.../interval: 10s/timeout: 3/sretries: 5/start_period: 30s
        volumes:
            - db-data:/var/lib/mysql
        networks:
            - my-network
networks:       # 定义自定义网络
  my-network:     
volumes:        # 定义命名卷
  db-data:            
```

### Dockerfile （创建镜像）

```dockerfile
vim Dockerfile

FROM python:3.11-slim                 # 使用源镜像来创建镜像
LABEL maintainer="you@example.com"    # 维护者信息
ENV APP_HOME=/app                     # 设置环境变量
WORKDIR /app                          # 设置工作目录
COPY app.py .                         # 把当前目录下的 app.py 复制到镜像的 /app 下
EXPOSE 3000                           # 声明监听端口
CMD ["python", "app.py"]              # 容器启动时运行
```

**完整实战：Python 服务（多阶段 + 非 root + HEALTHCHECK）**

```dockerfile
# ============================================================
# 阶段一：builder —— 只负责装依赖，最终镜像里不带编译工具
# ============================================================
FROM python:3.11-slim AS builder

WORKDIR /build

# 编译型依赖（psycopg2、cryptography 等）需要 gcc，只在构建阶段装
RUN apt-get update \
    && apt-get install -y --no-install-recommends gcc libpq-dev \
    && rm -rf /var/lib/apt/lists/*          # 同一条 RUN 里删缓存，否则缓存留在层里白占体积

# 先只拷依赖清单：代码改动时这一层仍能命中缓存
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ============================================================
# 阶段二：运行时 —— 只留运行需要的东西
# ============================================================
FROM python:3.11-slim

# 不缓冲 stdout（容器日志实时可见）、不生成 .pyc、时区
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    TZ=Asia/Shanghai

RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 建非 root 用户（-r 系统用户，不给登录 shell）
RUN groupadd -r app && useradd -r -g app -d /app -s /sbin/nologin app

WORKDIR /app

# 只从 builder 搬「装好的依赖」，不搬 gcc
COPY --from=builder /install /usr/local

# --chown 让非 root 用户也能读代码
COPY --chown=app:app . .

USER app
EXPOSE 8080

# 健康检查：用 exec 形式，不依赖容器里有没有 curl
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request;urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

# ENTRYPOINT 固定入口，CMD 给默认参数
ENTRYPOINT ["python", "-u"]
CMD ["app.py"]
```

**多阶段能省多少**

```bash
# 单阶段：带 gcc、libpq-dev、pip 缓存 → 约 900 MB
# 多阶段：只有运行依赖 → 约 180 MB
docker images | grep myapp
```

**ENTRYPOINT 与 CMD 的组合行为**

```bash
# ENTRYPOINT ["python"] + CMD ["app.py"]
docker run img              # → python app.py
docker run img other.py     # → python other.py（CMD 被替换）

# 只有 ENTRYPOINT ["python","app.py"]（无 CMD）
docker run img --debug      # → python app.py --debug（参数追加）

# 只有 CMD ["python","app.py"]
docker run img bash         # → bash（整体被覆盖）

# 结论：ENTRYPOINT 定「是什么」，CMD 定「默认参数」
```

**.dockerignore（放在构建上下文根目录）**

```text
.git
.gitignore
.venv/
__pycache__/
*.pyc
node_modules/
tests/
docs/
*.md
.env
Dockerfile
.dockerignore
```

> 不写它，`docker build .` 会把 `.git`、`node_modules` 全发给 daemon，构建上下文可能几百 MB。

**构建缓存的规则**

```bash
# 1. 每条指令一层，某层变了，它之后的所有层全部失效
# 2. COPY/ADD 会给文件算校验和，文件内容变了这一层就失效
# 3. 所以顺序是：少变的放前面

# ❌ 错误顺序：改一行代码，重新装一遍依赖
COPY . .
RUN pip install -r requirements.txt

# ✅ 正确顺序
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

```bash
docker build -t myapp:v1 .
docker build -t myapp:v1 --no-cache .              # 不用缓存（排查缓存问题）
docker build -t myapp:v1 --build-arg VERSION=1.2 . # 传 ARG
docker build -t myapp:v1 -f Dockerfile.prod .      # 指定 Dockerfile
```

**Dockerfile 常见错误**

```
错误写法                          后果
COPY . . 放最前面                 改一行代码就重装全部依赖
FROM python:latest                不可复现，今天能跑明天就挂
忘了 .dockerignore                 镜像里塞进 .git / node_modules
CMD python app.py（shell 形式）     进程不是 PID 1，收不到 SIGTERM，stop 要等 10 秒
直接用 root                        逃逸风险；容器内 root 与宿主机 root 共享内核
RUN apt-get update 单独一层        下一条 RUN 用到的是旧索引
```

------

### 资源限制与运行时控制

```bash
# 资源限制参数（加在 docker run 后面，与原有选项同级）
--cpus="1.5"                       # 最多用 1.5 个核
--cpu-shares=512                   # 相对权重（默认 1024），只在抢 CPU 时生效
--cpuset-cpus="0,1"                # 只允许跑在 0、1 号核
--memory="512m"                    # 内存硬限制，超了被 OOMKill
--memory-swap="1g"                 # 内存 + swap 总量，必须 >= memory
--memory-reservation="256m"        # 软限制，宿主机内存紧张时才收紧
--pids-limit=200                   # 限制进程数，防 fork 炸弹
--blkio-weight=500                 # 磁盘 IO 相对权重
--ulimit nofile=65535:65535        # 文件句柄（默认常是 1024，容易踩）

# 组合用法（可直接复制执行）
docker run -d --name web \
  --cpus="1.5" --memory="512m" --memory-swap="1g" \
  --pids-limit=200 --ulimit nofile=65535:65535 \
  nginx:1.27
```

```bash
# 运行中调整（不能把 memory 调到低于当前用量）
docker update --cpus="2" --memory="1g" web
docker update --restart=always web

# 查看实际用量
docker stats --no-stream web
docker stats --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}'
```

**判断是否被 OOMKill**

```bash
docker inspect web --format '{{.State.OOMKilled}} {{.State.ExitCode}}'   # true 137
docker inspect web --format '{{.HostConfig.Memory}}'                     # 看限制值
docker exec web cat /sys/fs/cgroup/memory.max                            # cgroup v2
dmesg -T | grep -i "killed process"                                      # 宿主机侧证据
```

**注意**

```
· --memory 设得比宿主机物理内存还大：容器本身不报错，宿主机先被拖垮
· 只设 --memory 不设 --memory-swap：swap 默认 = memory，即总可用 2×memory
· 容器内 free 看到的是宿主机内存，不是 limit —— 要看 /sys/fs/cgroup/
· --cpu-shares 只在争抢时体现，想硬限用 --cpus 或 --cpuset-cpus
```

------

### 容器排障实战

#### 剧本 1：容器启动即退出

```bash
docker ps -a                          # 看 STATUS：Exited (1) / (137) / (127)
docker inspect web --format '{{.State.ExitCode}}'
docker logs --tail 100 web            # 先看日志，不要先猜
docker logs web 2>&1 | head -30       # 启动报错通常在头几行
```

```
退出码对照
    0     正常退出
    1     应用自身异常（最常见）
    125   docker 命令本身写错
    126   命令没有执行权限
    127   命令不存在（CMD 写错、路径不对）
    137   被 SIGKILL：OOMKilled 或 docker kill -9
    143   被 SIGTERM（正常 stop）
```

```
常见根因
    127 → 基础镜像里没有这个命令，或 CMD 用了 exec 形式但路径是相对的
    126 → 脚本没 chmod +x，或 sh 版本不对
    1   → 应用缺配置/连不上数据库/端口被占
    137 → 内存超 limit 被 OOMKill
```

#### 剧本 2：容器在跑，但端口访问不通

```bash
docker port web                                  # ① 映射关系对不对
docker ps --format '{{.Names}}\t{{.Ports}}'
docker exec web ss -tlnp                         # ② 容器内进程真的在监听吗
docker exec web ss -tlnp | grep 8080
curl -v http://127.0.0.1:8080                    # ③ 宿主机侧能不能通
iptables -t nat -L DOCKER -n | grep 8080         # ④ NAT 规则有没有
docker logs web | tail -20                       # ⑤ 应用是否报监听失败
```

```
常见根因
    应用只监听 127.0.0.1       → 容器内必须监听 0.0.0.0
    -p 8080:80 写反了          → 是 宿主:容器
    应用是 UDP                  → 要写 -p 8080:8080/udp
    防火墙/安全组                → firewalld、云安全组
    容器在自定义网络里           → 用 docker network inspect 看网关
```

#### 剧本 3：容器内 DNS 解析失败

```bash
docker exec web cat /etc/resolv.conf                    # 看 nameserver
docker exec web nslookup www.baidu.com                  # 容器内解析
docker run --rm --network host busybox nslookup www.baidu.com   # 对比宿主机
docker exec web ping -c1 8.8.8.8                        # 网络本身通不通
```

```
常见根因
    宿主机 /etc/resolv.conf 被覆盖或为空
    自定义网络用了 --internal，无外网出口
    容器内没装 nslookup（换 busybox 或 getent hosts）
    公司 DNS 只允许内网 IP 查询
```

#### 剧本 4：磁盘被 /var/lib/docker 撑满

```bash
df -h /var/lib/docker
docker system df -v                       # 谁占的
du -sh /var/lib/docker/* | sort -rh | head
docker ps -a --size | sort -k7 -h | tail  # 哪个容器写得最多
```

```bash
# 标准处置顺序
docker container prune -f
docker image prune -f
docker builder prune -f
docker volume prune -f            # ⚠️ 确认没有数据卷再执行
```
> 根治：daemon.json 里设 `log-opts max-size`，并给业务日志配 logrotate。

#### 剧本 5：容器时间 / 时区不对

```bash
docker exec web date
docker exec web cat /etc/timezone 2>/dev/null
docker exec web ls -l /etc/localtime
date                              # 宿主机时间对不对
```

```bash
# 临时：启动时传环境变量
docker run -e TZ=Asia/Shanghai nginx

# 根治：镜像里写死
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 只想同步时间不改时区：挂载宿主机的
docker run -v /etc/localtime:/etc/localtime:ro nginx
```

#### 剧本 6：容器反复重启 / 疑似 OOM

```bash
docker ps -a --format '{{.Names}}\t{{.Status}}'    # 看 Restarting / Up X seconds
docker inspect web --format '{{.RestartCount}}'
docker inspect web --format '{{.State.OOMKilled}} {{.State.ExitCode}}'
docker stats --no-stream web
docker exec web cat /sys/fs/cgroup/memory.max      # 限制值
docker exec web cat /sys/fs/cgroup/memory.current  # 当前用量
dmesg -T | grep -i "killed process"                # 宿主机内核日志
```

```bash
# 处置
docker update --memory="1g" --memory-swap="2g" web   # 先调大限制止血
# 然后按类型根治：
#   JVM  → 加 -Xmx，且要小于 --memory（留出堆外内存）
#   Python/Go → 查内存泄漏，加 pprof/py-spy
#   缓存型 → 设上限，别无限增长
```

