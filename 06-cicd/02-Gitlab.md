> GitLab 是构建在 Git 之上的一体化、可自托管的 DevSecOps 平台：仓库、MR、CI/CD、Registry、权限和审计都在一个平台里。

-----

### 概念和架构

```bash
# 主要组件与服务
组件                 作用                                       挂了/异常时常见现象
------------------  ----------------------------------------  ------------------------------------------
Nginx               统一入口，反向代理到 GitLab 应用              无法访问、502 Bad Gateway
Puma                Rails 应用进程，处理 Web/API 请求            502、页面 500、登录异常
Sidekiq             异步任务队列，处理 CI、邮件、导入导出等         页面能开但任务卡住、邮件不发、CI 排队异常
PostgreSQL          主数据库，存项目/用户/权限/MR 等元数据         500 错误、无法登录、数据库连接失败
Redis               缓存、会话、Sidekiq 队列支撑                 会话异常、后台任务异常、部分页面报错
Gitaly              Git 仓库访问服务，负责 clone/push/pull       仓库克隆/推送失败、Web 查看代码异常
GitLab Workhorse    智能代理，处理大文件上传、Git HTTP 等         上传失败、Git HTTP 访问异常

Web 打不开 -> 先看 Nginx / Puma
能打开但 500 -> 看 PostgreSQL / Puma
Git 操作失败 -> 看 Gitaly
后台任务不跑 -> 看 Sidekiq / Redis

Project   一个仓库 + Issue + MR + Pipeline + Registry
Group     项目集合，可嵌套子组，组级权限/变量/Runner
Subgroup  子组，适合团队/业务线分层
User      用户，可加入组或项目
Role      角色，决定能做什么
```

```bash
# 关键目录与文件
/etc/gitlab/gitlab.rb 
# GitLab 主配置文件；绝大多数配置修改都改这里，改完执行 gitlab-ctl reconfigure

/etc/gitlab/gitlab-secrets.json 
# 存放数据库敏感列加密密钥、Runner Token 等关键密钥
# 丢失会导致 CI Variables 无法解密、Runner 认证异常、部分页面 500，必须和备份一起保护

/var/log/gitlab/ 
/var/log/gitlab/gitlab-rails/production.log
/var/log/gitlab/nginx/
/var/log/gitlab/sidekiq/
/var/log/gitlab/gitaly/
/var/opt/gitlab/backups/ 
# 各组件日志目录；排障时按组件进入对应子目录
# 默认备份输出目录，可通过 gitlab.rb 修改

/var/opt/gitlab/ 
# GitLab 数据目录，包含仓库、数据库数据、上传文件等
# 磁盘告警时重点看这里
```

```bash
# 项目与用户管理
1. 项目可见性：Private 仅项目成员可见；Internal 登录用户可见（默认）；Public 所有人可见

2. 用户创建与禁用：
通过 Admin Area 操作：
创建用户；重置密码；
禁用用户（离职人员优先禁用，禁用前确认是否需要转移项目所有权）
删除用户（删除用户可能影响其提交记录和项目归属）

3. 成员角色体系：
Guest 最小权限，通常只读或有限可见
Reporter 可查看代码和 Issue，不能推送
Developer 可推送代码、创建分支和 MR
Maintainer 可管理分支、MR、CI/CD 设置和项目成员
Owner 项目完全控制权，可删除项目

4. 权限继承：
权限层级：实例级 -> 组级 -> 项目级
项目 代码、Issue、MR、CI/CD、Registry 的载体
组   批量管理项目和成员，组级 Runner、变量、权限
子组 多层组织，权限向下继承
```

### 基础命令

```bash
# gitlab-ctl:管进程、管配置、管日志
gitlab-ctl status                    # 查看所有组件状态，排障第一步
gitlab-ctl status puma               # 查看单个组件状态，可替换为 nginx/sidekiq/postgresql/redis/gitaly
gitlab-ctl start                     # 启动全部服务
gitlab-ctl stop                      # 停止全部服务，备份恢复或升级前用
gitlab-ctl restart                   # 重启全部服务，影响面大，非必要不用
gitlab-ctl restart puma              # 只重启 puma，502/500 异常时用
gitlab-ctl restart sidekiq           # 只重启 sidekiq，后台任务卡住时用
gitlab-ctl restart nginx             # 只重启 nginx，入口代理异常时用
gitlab-ctl restart gitaly            # 只重启 gitaly，Git 克隆/推送异常时用
gitlab-ctl reconfigure               # 修改 gitlab.rb 后执行，使配置生效
gitlab-ctl tail                      # 实时查看全部组件日志
gitlab-ctl tail gitlab-rails         # 实时查看 Rails 日志，500 错误优先看
gitlab-ctl tail nginx                # 实时查看 nginx 日志
gitlab-ctl tail sidekiq              # 实时查看 sidekiq 日志
gitlab-ctl tail gitaly               # 实时查看 gitaly 日志
gitlab-ctl tail -n 200 gitlab-rails  # 查看最近 200 行日志，不跟随时用
gitlab-ctl logrotate                 # 手动触发日志轮转，磁盘快满时应急用
```

```bash
# glab:管项目、管 MR、管流水线
glab auth login                                      # 登录 GitLab 实例，交互式选择 OAuth 或 Token
glab auth login --hostname gitlab.example.com        # 登录自建实例，指定主机名
glab auth status                                     # 查看当前认证状态与登录账号
glab auth status --show-token                        # 显示当前使用的 Token（排障时确认身份）
glab config set -g host gitlab.example.com           # 设置默认 GitLab 主机，避免每条命令都带 --hostname
glab repo view group/project                         # 查看项目概览信息
glab repo view group/project --web                   # 在浏览器中打开项目页面
glab repo list -m                                    # 列出自己拥有的项目
glab repo clone group/project                        # 克隆项目到本地
glab repo archive group/project --format=tar.gz      # 下载项目源码归档，备份或迁移时用
glab ci list                                         # 列出当前项目的流水线
glab ci list --status=failed                         # 只列出失败的流水线，运维排障高频命令
glab ci status                                       # 查看当前分支流水线状态
glab ci status --live                                # 实时刷新直到流水线结束
glab ci view                                         # 查看流水线详情（交互式）
glab ci trace                                        # 查看当前流水线中作业的日志（跟踪）
glab ci run -b main                                  # 手动触发 main 分支的流水线
glab ci cancel pipeline <id>                         # 取消指定流水线
glab ci retry <job-id>                               # 重试指定作业
glab variable list                                   # 列出项目级 CI/CD 变量（不显示值）
glab variable set API_KEY "s3cret42" --masked --protected   # 设置受保护且掩码的变量
glab variable set KUBECONFIG "$(cat kubeconfig)" --type file  # 从文件内容创建 file 类型变量
glab variable update VARIABLE_KEY --value "newvalue" # 更新已有变量值
glab variable delete VARIABLE_KEY                    # 删除变量
glab token list                                      # 列出当前用户的个人访问令牌
glab runner list                                     # 列出项目可用的 Runner
glab api projects/:id/pipelines                      # 直接调用 REST API，灵活获取流水线数据（可配合 --paginate）
```

### 备份恢复与升级

```bash
# 1. 备份
gitlab-backup create
# 默认目录：/var/opt/gitlab/backups/
# 文件名示例：1700000000_2024_01_01_16.0.0_gitlab_backup.tar

# 备份包含：数据库、仓库、上传文件等应用数据
# 不包含：/etc/gitlab/gitlab-secrets.json、/etc/gitlab/gitlab.rb，必须单独备份

# Crontab
0 2 * * * /opt/gitlab/bin/gitlab-backup create CRON=1
# CRON=1：抑制交互输出，避免 Cron 发无关邮件

# 保留策略：/etc/gitlab/gitlab.rb
gitlab_rails['backup_keep_time'] = 604800   # 7 天
# 修改后：gitlab-ctl reconfigure

# 修改备份路径：/etc/gitlab/gitlab.rb
gitlab_rails['backup_path'] = '/data/gitlab-backups'
# 修改后：gitlab-ctl reconfigure；确认磁盘空间和权限，并手动备份验证

# 必须保护密钥文件：/etc/gitlab/gitlab-secrets.json
# 存放数据库敏感列加密密钥、Runner Token 等
# 丢失后果：CI/CD Variables 无法解密、Runner 认证异常、部分页面 500、Job 卡住/认证失败
# 要求：备份 tar 与 gitlab-secrets.json 同时保存，建议分开存放；恢复时必须配套使用

# 2. 恢复
# 恢复前确认：备份完整、gitlab-secrets.json 存在、版本匹配或符合升级路径；恢复为破坏性操作
gitlab-ctl stop puma
gitlab-ctl stop sidekiq

gitlab-backup restore BACKUP=<备份文件名前缀>
# 示例：备份 1700000000_2024_01_01_16.0.0_gitlab_backup.tar
# 恢复：gitlab-backup restore BACKUP=1700000000_2024_01_01_16.0.0
# 注意：BACKUP 不带 _gitlab_backup.tar 后缀

# 放回 /etc/gitlab/gitlab-secrets.json
gitlab-ctl restart

# 验证：gitlab-ctl status、Web 登录、克隆仓库、Runner 在线、触发流水线、CI/CD Variables 正常

# 3. 升级与维护
# 升级前准备：
# 1) 必须备份：gitlab-backup create、/etc/gitlab/gitlab-secrets.json、/etc/gitlab/gitlab.rb
#    三者缺一不可，建议单独备份 /etc/gitlab/
# 2) 确认版本：
cat /opt/gitlab/version-manifest.txt
# 或
gitlab-rake gitlab:env:info
# 3) 查官方 Upgrade Path：不能跨大版本跳跃，按路径逐版本升级
# 4) 选择业务低峰窗口，提前通知用户，确认 CI/CD 和代码推送影响

# 升级流程：
gitlab-backup create
# 备份 /etc/gitlab/gitlab-secrets.json 和 /etc/gitlab/gitlab.rb
# 按 Upgrade Path 安装目标版本（Omnibus/Docker/源码按官方文档）
# 不要跳过必需中间版本，不要随意中断
gitlab-ctl reconfigure
gitlab-ctl restart
gitlab-ctl status

# 升级后验证：
# - gitlab-ctl status
# - Web 登录正常，无 500/502
# - 克隆仓库、推送测试分支
# - Runner 在线，触发流水线
# - CI/CD Variables 可用，Job 能解密变量
# - 备份目录和备份命令正常

# 不要只看“服务起来了”；登录、仓库、Runner、流水线、Variables 都要验证
# 异常优先看：gitlab-ctl status 和 production.log

# 4. 配置备份独立性
# /etc/gitlab/gitlab.rb、/etc/gitlab/gitlab-secrets.json 应与数据备份分开保存
# 原因：数据备份 tar 不含这两个文件；恢复/升级时配置和密钥必须配套
# 只恢复数据不恢复密钥会导致 Variables 无法解密、Runner 认证异常
```

### 排障

```bash
500 错误

现象：页面返回 500 Internal Server Error。
优先排查/var/log/gitlab/gitlab-rails/production.log
常见原因：数据库连接异常；磁盘满；内存不足；权限问题；迁移后残留令牌；gitlab-secrets.json 丢失或异常
gitlab-ctl tail gitlab-rails
tail -f /var/log/gitlab/gitlab-rails/production.log
gitlab-ctl status
df -h
注意：500 优先看 production.log，不要只看 Nginx 日志。
```

```bash
502 Bad Gateway

现象：Nginx 返回 502。
含义：Nginx 正常，但上游 Puma/Unicorn 无响应或异常。
常见原因：Puma 进程反复重启；内存不足；端口冲突；Puma 启动失败；配置变更后未正确 reconfigure
gitlab-ctl status
gitlab-ctl tail puma
free -m
gitlab-ctl restart puma
注意：先确认 Puma 状态和日志，不要直接全量重启。
```

```bash
runsv not running / 服务启动失败

现象：gitlab-ctl status 报 runsv not running，或服务启动失败。
常见原因：gitlab-runsvdir 服务异常；systemd 有阻塞任务；系统资源不足；配置错误导致服务起不来
systemctl restart gitlab-runsvdir
gitlab-ctl status
gitlab-ctl tail
注意：重启 gitlab-runsvdir 后仍异常，再看具体组件日志和系统日志。
```

```bash
Runner 不接 Job

现象：Pipeline 一直 pending，或 Job 没有 Runner 承接。
排查顺序：
1. 看 Pipeline 状态是否 pending；
2. 看项目 Settings -> CI/CD -> Runners 确认 Runner 是否在线、确认是否有可用 Runner、确认标签是否匹配、确认 Run untagged 是否开启
3. 看 Runner 主机 gitlab-runner status、gitlab-runner list、journalctl -u gitlab-runner -f
4. 看 Job 日志 是否有拉取代码失败、认证失败、镜像拉取失败
5. 看 .gitlab-ci.yml tags 是否写错、script 是否明显异常
常见原因：Runner 服务未运行；Runner 离线；标签不匹配；Token 失效；Runner 主机磁盘满；Docker 服务异常；gitlab-secrets.json 丢失导致认证异常
```


