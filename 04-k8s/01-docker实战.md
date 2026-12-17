> Docker 实战：镜像与容器命令、Dockerfile 编写、Compose、资源限制、容器排障
> 重点是「能跑起来 + 出问题能查」，含 6 个容器故障剧本

------

### docker管理命令

```bash
# 容器管理
docker ps -a/l/q                     # 查看运行的容器[包括已停止/最近创建/只显示容器ID]
docker port grafana                  # 查看容器端口映射
docker stop grafana                  # 停止容器
docker start/restart grafana         # 开启/重启容器
docker kill grafana                  # 强制停止容器
docker rm grafana                    # 删除容器
docker logs [-f] grafana             # 查看日志[实时]
docker stats grafana                 # 查看容器资源占用
docker stop $(docker ps -q)          # 停止所有运行中的容器
docker container prune -f            # 删除所有已停止的容器
docker cp [容器/主机] [主机/容器]       # 复制文件到主机
docker top web                       # 查看容器内进程
docker exec -it grafana bash         # 在容器中执行命令

# 镜像管理
docker images               # 查看本地镜像
docker inspect web          # 查看镜像详情[--format '{{字段}}']
docker search nginx         # 搜索镜像
docker pull/push <镜像名>    # 拉取/推送镜像到dockerhub
docker rmi <镜像名>          # 删除镜像
docker build -t <镜像名> .   # 构建镜像，. 表示当前目录
docker system prune -a      # 清理所有停止的容器、未使用的网络和镜像


# 用镜像创建并启动容器
docker run -d \         # 后台运行
  --name myapp \        # 起容器名
  -p 8080:80 \          # 端口映射：宿主机:容器
  -v /data/app:/app \   # 目录挂载
  -e ENV=prod \         # 环境变量
  --restart=always \    # 自动重启
  --network mynet \     # 指定网络
  --rm                  # 退出自动删除
  --cpus="1.5"                # 最多用 1.5 个核
  --cpu-shares=512            # 相对权重（默认 1024），只在抢 CPU 时生效
  --cpuset-cpus="0,1"         # 只允许跑在 0、1 号核
  --memory="512m"             # 内存硬限制，超了被 OOMKill
  --memory-swap="1g"          # 内存 + swap 总量，必须 >= memory
  --memory-reservation="256m" # 软限制，宿主机内存紧张时才收紧
  --pids-limit=200            # 限制进程数，防 fork 炸弹
  --blkio-weight=500          # 磁盘 IO 相对权重
  --ulimit nofile=65535:65535 # 文件句柄（默认常是 1024，容易踩）
  myapp:v1              # 镜像名

# 容器运行中时调整
docker update --cpus="2" --memory="1g" web
docker update --restart=always web


# 数据持久化
docker volume create my-data                # 创建卷
docker run -v my-data:/container/path 镜像名 # 使用卷
docker volume ls                            # 查看所有卷
docker volume rm my-data                    # 删除卷
docker volume prune                         # 删除所有未使用的卷

# 网络
docker network ls                    # 查看网络
docker network inspect my-network    # 查看网络详情
docker network create my-network     # 创建 bridge 类型的自定义网络
docker network rm 网络名              # 删除网络
docker network connect my-network 容器名  # 将已运行的容器连接到网络
docker exec app2 ping <app1:IP>      # 从 app2 访问 app1
```

### Docker Compose （多容器应用）


```bash
docker compose ps              # 查看运行状态
docker compose up -d [--build] # 启动所有服务[代码修改后]
docker compose start           # 启动已停止的服务
docker compose exec web sh     # 进入某个服务的容器
docker compose config          # 查看生成的配置
docker compose logs [-f web]   # 查看日志
docker compose top             # 查看资源占用
docker compose stop            # 停止服务（保留容器）
docker compose down [-v]       # 停止并删除所有容器、网络、[卷]
```

**基础字段**

```yaml
# docker-compose.yml
services:       # 定义服务
  web:
    ...
  db:
    ...
networks:       # 定义自定义网络
  my-network:     
volumes:        # 定义命名卷
  db-data:            
configs:        # 可选，配置片段（Swarm 场景常用）
  ...
secrets:        # 可选，敏感信息（Swarm 场景常用）
  ...
```

```yaml
services:
  app:
    image: nginx:1.25            # 现成镜像（和build二选一）
    build: .                     # 源码构建（dockerfile、context、args等字字段）
    container_name: mynginx      # 指定固定容器名
    restart: unless-stopped      # 重启策略：除非手动停止，否则总是重启（生产最常用）
             always                      # 总是重启
             on-failure                  # 仅非零退出时重启
             "no"                 # 不重启（默认）
    port:                        # 端口映射
      - "8080:80"                 # 宿主机端口:容器端口
      - "127.0.0.1:8080:80"       # 限定宿主机 IP
      - "8080:80/udp"             # 指定协议
      - "8000-8010:8000-8010"     # 端口范围
    volumes:                     # 绑定挂载
      - ./html:/usr/share/nginx/html     # 绑定挂载：宿主目录:容器目录
      - db-data:/var/lib/postgresql/data # 命名卷：卷名:容器目录
      - /tmp:/tmp:ro                     # 只读挂载
    env_file:                    # 环境变量
      - .env.db
    environment:
      POSTGRES_USER: app
    depends_on:                  # 启动顺序依赖
      app2:                              # 等app2的服务已启动/healthcheck通过才启动
        condition: service_started/service_healthy
    healthcheck:                 # 健康检查
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]   # 检查命令
      interval: 5s                       # 检查间隔，默认 30s
      timeout: 3s                        # 单次检查超时，默认 30s
      retries: 10                        # 连续失败多少次判定为不健康，默认 3
      start_period: 10s                  # 容器启动后的宽限期，期间失败不计入
    networks:                    # 服务加入网络
    command:                     # 覆盖启动命令
    deploy:                      # 资源限制
      ...
```

**典型示例：Web + MYSQL + Redis**

```yaml
services:
  web:
    image: nginx:1.25-alpine
    container_name: my-web
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - TZ=Asia/Shanghai
      - APP_ENV=production
    env_file:
      - .env.prod
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - web_data:/var/www/html
      - /var/log/nginx:/var/log/nginx
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    networks:
      - app_net
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          memory: 256M

  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: appdb
      MYSQL_USER: app
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - app_net

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    networks:
      - app_net
```

### Dockerfile （构建镜像）

```bash
docker build -t myapp:v1 .                                    # 构建并打标签
docker build -f Dockerfile.prod -t myapp:prod .               # 指定 Dockerfile
docker build --build-arg NODE_VERSION=18 -t myapp:v1 .        # 传构建参数
docker build --no-cache -t myapp:v1 .                         # 不使用缓存
docker build --target builder -t myapp:builder .              # 指定目标阶段（多阶段构建只构建到某阶段）
docker history myapp:v1                                       # 查看镜像层历史，排查体积来源
docker run --rm myapp:v1 --help                               # 运行并覆盖 CMD
```

**基础语法**

```dockerfile
#vim Dockerfile

FROM python:3.11-slim [AS basic]      # 使用具体版本的源镜像（scratch：空镜像）（AS：命名）
LABEL maintainer="you@example.com"    # 维护者信息
WORKDIR /app                          # 设置工作目录
COPY app.py .                         # 把当前目录下的 app.py 复制到镜像的 /app 下
RUN apt-get update && apt-get install -y curl   # 构建时执行命令
ENV APP_HOME=/app                     # 设置环境变量
EXPOSE 3000                           # 声明监听端口
CMD ["python", "app.py"]              # 容器启动时运行

#.dockerignore（放在构建上下文根目录）
```

**完整实战：Python 服务（多阶段构建 + 非 root + HEALTHCHECK）**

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

------

### Docker Daemon 配置

**daemon.json** 管 daemon 默认行为（日志驱动/轮转、live-restore）；
**--restart / compose restart** 管单个容器重启策略，daemon.json **没有**全局默认 restart 字段。

```bash
cat /etc/docker/daemon.json                  # 查看配置
docker info --format '{{.LoggingDriver}}'    # 查看当前日志驱动
sudo systemctl restart docker                # 改完重启生效
journalctl -u docker --no-pager -n 50        # daemon 起不来先看日志
```

**最小推荐配置**

```json
# /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "20m",
    "max-file": "3",
    "compress": "true"
  },
  "live-restore": true
}

# json-file 默认不限大小，话痨容器能把 /var/lib/docker 写满
# max-size + max-file → 单容器日志上限，compress 再压一层
# live-restore → daemon 重启/升级不杀运行中的容器
# 注意：live-restore 不是“容器崩溃自动重启”，别和 restart 策略混了
```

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
    应用只监听 127.0.0.1        → 容器内必须监听 0.0.0.0
    -p 8080:80 写反了          → 是 宿主:容器
    应用是 UDP                 → 要写 -p 8080:8080/udp
    防火墙/安全组               → firewalld、云安全组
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

#根治
daemon.json 里设 log-opts max-size，并给业务日志配 logrotate。
```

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
dmesg -T | grep -i "killed process"         # 宿主机内核日志
```

```bash
# 处置
docker update --memory="1g" --memory-swap="2g" web   # 先调大限制止血
# 然后按类型根治：
#   JVM  → 加 -Xmx，且要小于 --memory（留出堆外内存）
#   Python/Go → 查内存泄漏，加 pprof/py-spy
#   缓存型 → 设上限，别无限增长
```

下面这段可以直接粘到原 md 的「Dockerfile」之后、「容器排障实战」之前，风格保持你原来的命令+注释+剧本式。

---

#### 剧本 7：日志把 /var/lib/docker 写满

```bash
df -h /var/lib/docker
docker system df -v
du -sh /var/lib/docker/containers/*/*-json.log | sort -rh | head
docker inspect web --format '{{.HostConfig.LogConfig.Type}} {{.HostConfig.LogConfig.Config}}'
```

```bash
# 临时止血：清空单个正在写的日志文件，不要 rm
truncate -s 0 /var/lib/docker/containers/<容器ID>/*-json.log

# 根治：
# 1. daemon.json 配 log-opts，作为新容器默认值
# 2. 存量容器重建，或 compose 里给每个服务配 logging
# 3. 业务日志再配 logrotate，不要只依赖 Docker
```

#### 剧本 8：重启策略没生效 / 容器反复重启

```bash
docker inspect web --format '{{.HostConfig.RestartPolicy.Name}} {{.RestartCount}} {{.State.OOMKilled}} {{.State.ExitCode}}'
docker logs --tail 100 web
docker events --filter container=web --since 10m
docker ps -a --format '{{.Names}}\t{{.Status}}'
```

```
常见根因
    没写 --restart / compose restart → 默认就是 no，daemon.json 不会帮你兜底
    用了 --rm 又配 restart       → 选项冲突，容器退出即删，谈不上重启
    on-failure 但退出码是 0       → 正常退出不触发重启
    手动 docker stop 后           → unless-stopped 本来就不会再拉起
    137 + OOMKilled              → 内存超 limit 被 kill，先调 memory 或修应用
    daemon 重启后容器全没         → 先看 live-restore 是否开启，再看 restart 策略
```



