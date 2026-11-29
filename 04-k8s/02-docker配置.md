> Docker 配置与原理：数据持久化、网络模型、日志驱动与磁盘占用、镜像仓库
> 附架构原理问答（分层/UnionFS/Namespace/Cgroup）与调试迁移命令

-----

### 数据持久化

```Shell
docker volume create my-data                # 创建卷
docker run -v my-data:/container/path 镜像名 # 使用卷
docker volume ls                            # 查看所有卷
docker volume inspect my-data               # 查看卷路径（宿主机上的实际存储位置）
docker volume rm my-data                    # 删除卷（需先停止并删除使用该卷的容器）
docker volume prune                         # 删除所有未使用的卷
```

### 网络

```Shell
docker network ls                    # 查看网络
docker network inspect my-network    # 查看网络详情（可查看容器IP、网关等）
docker exec app2 ping <app1:IP>      # 从 app2 访问 app1（默认 bridge 网络，需用 IP）
docker network create my-network     # 创建 bridge 类型的自定义网络
docker network rm 网络名              # 删除网络
docker network prune                 # 删除未使用的网络
docker network connect/disconnect my-network 容器名  # 将已运行的容器连接/断开到网络
```

### 架构

```Shell
基础概念
Docker 是什么：容器化平台，把应用及依赖打包成镜像，在任何环境以容器运行。解决环境一致性问题。
容器 vs 虚拟机：容器共享宿主机内核，进程级隔离，秒级启动，MB 级；虚拟机独立内核，硬件级隔离，分钟级启动，GB 级。
镜像 vs 容器：镜像是只读模板，多层叠加；容器是镜像的运行实例，顶部加可写层。关系如类与对象。
架构：Client 通过 REST API 调 Docker Daemon，Daemon 管理镜像、容器、网络、卷，底层用 containerd 和 runc。


镜像原理
分层机制：镜像由多个只读层叠加，每条指令生成一层，相同层可被多镜像共享。容器启动时顶部加可写层，修改文件时写时复制。
UnionFS：联合文件系统，把多层合并成统一视图。Docker 默认用 overlay2。
分层好处：复用、缓存加速构建、分发只传差异层、节省空间。
构建缓存：指令和上下文未变则复用缓存。变化少的指令放前面，先 COPY 依赖清单再 COPY 源码。


Dockerfile
RUN vs CMD vs ENTRYPOINT：RUN 构建时执行生成新层；CMD 容器启动默认命令，可被覆盖；ENTRYPOINT 固定入口，不可覆盖，CMD 作其默认参数。
COPY vs ADD：COPY 只复制本地文件；ADD 还能自动解压 tar、下载远程 URL。优先用 COPY。
ENV vs ARG：ENV 构建和运行时都在；ARG 仅构建时，用 --build-arg 传参。
Shell vs Exec 形式：Exec 形式（JSON 数组）进程为 PID 1，能接收信号，推荐使用；Shell 形式通过 sh -c 执行，可能不转发信号。
多阶段构建：多个 FROM，用 COPY --from 只复制产物到最终镜像，不含编译工具链，体积大幅减小。
减小镜像体积：多阶段构建、alpine 或 distroless 基础镜像、合并 RUN 清理缓存、.dockerignore、只装运行时依赖。


容器原理
Namespace 隔离：PID、NET、MNT、UTS、IPC、USER、CGROUP，让容器看不到其他容器资源。
Cgroup 限制：限制 CPU、内存、磁盘 IO、网络带宽。Namespace 管看到什么，Cgroup 管能用多少。
启动快原因：共享内核无需启动 OS，无虚拟化层，本质是启动被隔离的进程。
PID 1 问题：容器第一个进程是 PID 1，负责处理信号和回收僵尸进程。若为 shell 可能不转发信号，导致 stop 超时后 kill -9。解决用 exec 形式或 tini。


存储
Volume vs Bind Mount：Volume 由 Docker 管理，在 /var/lib/docker/volumes/，易备份迁移，适合生产；Bind Mount 挂载宿主机任意路径，适合开发代码挂载。
生命周期：卷独立于容器，删容器不删卷，需 docker volume rm 删除。


网络
网络驱动：bridge 默认单机通信；host 共享宿主机网络栈；none 无网络；overlay 跨主机；macvlan 容器有独立 MAC。
默认 bridge vs 自定义 bridge：默认 bridge 不能用容器名解析；自定义 bridge 自带 DNS，可用容器名互访，支持固定 IP。推荐自定义。
容器间通信：同一自定义网络用容器名互访；不同网络需 network connect 加入同一网络。
端口映射：依赖 iptables NAT 规则，实现宿主机端口到容器端口的 DNAT。


Compose
是什么：单机多容器编排工具，用 docker-compose.yml 定义服务、网络、卷。
depends_on 问题：只保证启动顺序，不保证服务就绪，需配合 healthcheck 和 condition service_healthy。
Compose vs K8s：Compose 单机、简单、适合开发测试；K8s 集群、复杂、适合大规模生产。


高级与实战
退出码：0 正常；1 应用错误；125 Docker 命令错误；126 不可执行；127 命令未找到；137 被 SIGKILL，常见 OOM 或 kill -9；143 被 SIGTERM。
stop vs kill：stop 发 SIGTERM，默认等 10 秒后发 SIGKILL；kill 直接发 SIGKILL。
进入容器：exec 开新进程，退出不影响容器，推荐；attach 附加到 PID 1，Ctrl+C 可能停容器。
清理命令：docker system prune -a 清理所有未使用资源；container、image、volume、network prune 分别清理；docker system df 查看磁盘占用。


安全与最佳实践
安全实践：非 root 运行、精简镜像、固定版本、最小权限、扫描漏洞、不硬编码密钥、只读文件系统。
为什么不用 root：容器 root 与宿主机 root 共享内核，逃逸风险大，提权可影响宿主机。
为什么用 alpine：体积小约 5MB，减少攻击面。注意用 musl libc，某些二进制不兼容。
Dockerfile 最佳实践：用 .dockerignore、多阶段构建、合并 RUN 清理缓存、变化少的放前面、exec 形式 CMD、非 root 用户、固定基础镜像版本、一个容器一个进程、加 HEALTHCHECK。
```

------

### 日志驱动与磁盘占用

**给所有容器设日志上限（必做）**

```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  }
}
```

```bash
systemctl restart docker      # 改完重启才生效，且只对「新建」的容器有效
docker info | grep -A3 "Logging Driver"
```

不加这条，一个刷日志的服务能把 `/var/lib/docker` 写到几个 T。

**单个容器覆盖**

```bash
docker run -d --log-driver=json-file \
  --log-opt max-size=10m --log-opt max-file=3 nginx

docker run -d --log-driver=none nginx        # 不存（应用自己写文件时用）
docker run -d --log-driver=journald nginx    # 交给 systemd-journald
docker run -d --log-driver=local nginx       # 压缩格式，比 json-file 省空间
```

**日志文件在哪**

```bash
docker inspect web --format '{{.LogPath}}'
ls -lh /var/lib/docker/containers/<容器ID>/<容器ID>-json.log
```

**磁盘占用排查**

```bash
docker system df              # 总览
docker system df -v           # 明细（每个镜像/容器/卷各占多少）
du -sh /var/lib/docker/*      # 宿主机视角

docker container prune        # 删所有已停止容器
docker image prune            # 删 dangling 镜像（<none>）
docker image prune -a         # 删所有没被容器使用的镜像
docker volume prune           # 删未使用的卷（⚠️ 数据会丢）
docker builder prune          # 删构建缓存
docker system prune -a --volumes    # ⚠️ 全清，慎用
```

**/var/lib/docker 膨胀的五个原因**

```
① 日志没设 max-size                     → 一个容器几十 G
② dangling 镜像（<none>）堆积            → image prune
③ 停止的容器没删                        → container prune
④ 未使用的 volume                       → volume prune（注意数据）
⑤ 构建缓存                              → builder prune
```

------

### 镜像仓库

**tag 命名规范**

```text
<registry>/<namespace>/<name>:<tag>

docker.io/library/nginx:1.27.3                      # 官方镜像
registry.example.com/prod/web:20261127-abc1234      # 自建仓库 + 日期 + commit
registry.example.com/prod/web:1.0.0                 # 语义版本
```

> **永远不要只用 latest**：`latest` 会漂移，无法回滚，也无法知道线上跑的是哪个版本。

**起一个私有 registry（5 分钟）**

```bash
docker run -d -p 5000:5000 --restart=always \
  -v /data/registry:/var/lib/registry \
  --name registry registry:2
```

**推送与拉取**

```bash
docker tag web:latest 10.0.0.1:5000/prod/web:1.0.0
docker login 10.0.0.1:5000 -u admin -p '******'
docker push 10.0.0.1:5000/prod/web:1.0.0
docker pull 10.0.0.1:5000/prod/web:1.0.0
docker logout 10.0.0.1:5000

# 查看仓库里有哪些 tag
curl -s http://10.0.0.1:5000/v2/prod/web/tags/list
```

**HTTP（非 TLS）仓库要显式放行**

```json
// /etc/docker/daemon.json
{
  "insecure-registries": ["10.0.0.1:5000"]
}
```

```bash
systemctl restart docker
```

**harbor**

```
企业级 registry：Web UI、RBAC、镜像扫描（Trivy）、复制（多机房同步）、
镜像保留策略、审计日志。生产一般用 harbor，不直接用 registry:2。
```

**清理 registry 的垃圾**

```bash
# 删 tag 后磁盘不会自动释放，要跑 GC
docker exec registry registry garbage-collect /etc/docker/registry/config.yml
```

------

### 调试与迁移命令

**inspect：拿任意字段**

```bash
docker inspect web                                        # 完整 JSON
docker inspect web --format '{{.State.Status}}'           # running / exited
docker inspect web --format '{{.State.ExitCode}}'         # 退出码
docker inspect web --format '{{.State.StartedAt}}'
docker inspect web --format '{{.RestartCount}}'
docker inspect web --format '{{json .Config.Env}}'        # 环境变量
docker inspect web --format '{{.Config.Image}}'
docker inspect web --format '{{json .Mounts}}'            # 挂载
docker inspect web --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
docker inspect web --format '{{.LogPath}}'                # 日志文件在哪
docker inspect web --format '{{json .State.Health}}'      # 健康检查历史
```

**diff：容器相对镜像改了什么**

```bash
docker diff web
# A /app/log        新增
# C /etc/nginx.conf 修改
# D /tmp/x          删除
```

**commit：把容器存成镜像（仅救急，不要进生产）**

```bash
docker commit web myapp:debug-20261127
docker commit --change 'CMD ["nginx","-g","daemon off;"]' web myapp:snap
```

> commit 会把临时文件、日志、缓存全打进镜像，体积大且不可复现。生产必须用 Dockerfile。

**save / load 与 export / import 的区别**

```bash
# 镜像级：保留所有层和历史，用于离线搬运镜像
docker save -o app-v1.tar myapp:v1
docker load -i app-v1.tar
docker save myapp:v1 | ssh host 'docker load'          # 管道直接传

# 容器级：把容器文件系统压平成一层的 tar，用于抢救文件
docker export web -o web-rootfs.tar
docker import web-rootfs.tar myapp:flat
```

```
对比          save/load                export/import
对象          镜像                     容器
层            保留全部层               压平为单层
历史/元数据    保留                     丢失（ENV、CMD 都没了）
体积          较大（含各层）           较小
用途          镜像离线分发             提取容器内文件、做基础镜像
```

**其他常用**

```bash
docker port web                       # 看端口映射
docker top web                        # 容器内进程（宿主机视角）
docker events --since 10m --filter container=web
docker cp web:/app/log /tmp/          # 容器 → 宿主
docker cp /tmp/x web:/app/            # 宿主 → 容器
docker start -ai web                  # 启动并附到前台
docker wait web                       # 阻塞直到退出，回显退出码
docker rename web web2
docker update --restart=always web
```

------
