> GitLab 是构建在 Git 之上的一体化、可自托管的 DevSecOps 平台：仓库、MR、CI/CD、Registry、权限和审计都在一个平台里。
>
> 本文件：GitLab 平台使用与管理 + glab CLI。流水线语法见 gitlab-CI.md。

------

### 一、核心概念

```text
Project   一个仓库 + Issue + MR + Pipeline + Registry
Group     项目集合，可嵌套子组，组级权限/变量/Runner
Subgroup  子组，适合团队/业务线分层
User      用户，可加入组或项目
Role      角色，决定能做什么
```

可见性：

```text
Private   仅成员可见
Internal  登录用户可见（自建实例常用）
Public    所有人可见
```

### 二、项目与组

```text
项目  代码、Issue、MR、CI/CD、Registry 的载体
组    批量管理项目和成员；组级 Runner、变量、权限
子组  多层组织，权限向下继承
```

实践：

```text
· 按团队/业务线建组，项目放组下，不要都堆在个人 namespace
· 组级变量和 Runner 统一管理，减少项目重复配置
· 项目转移/归档前确认 Pipeline、Registry、Webhook
```

### 三、Merge Request

标准流程：

```text
建分支 → 提交 → push → 创建 MR → CI 通过 → 代码评审 → 合并 → 删除源分支
```

关键点：

```text
· main 分支保护，禁止直接 push，只能走 MR
· MR 必须 Pipeline 通过 + 至少 1 个 approve
· 合并方式：merge commit / squash / fast-forward，按团队规范
· 合并后删源分支，避免分支堆积
· 大变更拆小 MR，评审和回滚都更容易
```

### 四、权限与保护分支

角色：

```text
Guest       看 Issue，不能看代码
Reporter    看代码、提 Issue、评论
Developer   push 分支、创建 MR、跑 Pipeline
Maintainer  管理分支、Runner、变量、合并 MR
Owner       删除项目、管理成员（组/项目最高权限）
```

保护分支/标签：

```text
Settings → Repository → Protected branches
· main：No one 可直接 push，Maintainer 可 merge
· 开启 “Pipeline must succeed”
· 开启 “All threads must be resolved”
· 生产 tag 设为 protected，只有 Maintainer 能创建
```

原则：按角色给最小权限，生产分支和变量只给必要的人。

### 五、Runner

```text
类型      Shared（实例级）/ Group / Project
Executor  shell / docker / kubernetes
Tag       Job 的 tags 决定由哪个 Runner 接
Protected 只跑保护分支的 Job
并发      concurrent 控制同时跑多少 Job
```

注册示例：

```bash
gitlab-runner register   --url https://gitlab.example.com   --token <glrt-xxx>   --executor docker   --docker-image alpine:3.20
```

```bash
gitlab-runner list
gitlab-runner verify
cat /etc/gitlab-runner/config.toml
```

Job 一直 pending 的常见原因：

```text
· 没有在线 Runner
· Job tags 和 Runner tags 不匹配
· Runner 是 protected，但分支不是 protected
· Runner 被 paused / locked
· 并发数已满
```

### 六、CI/CD Variables

```text
级别    项目 / 组 / 实例
类型    Variable / File
保护    Protected：只在保护分支/Tag 的 Pipeline 可用
掩码    Masked：日志里显示为 [MASKED]
作用域  Environment scope，可区分 staging/prod
```

常用预定义变量：

```text
$CI_COMMIT_SHA       当前提交
$CI_COMMIT_BRANCH    当前分支
$CI_PIPELINE_SOURCE  触发来源（push/MR/schedule/web）
$CI_REGISTRY         镜像仓库地址
$CI_REGISTRY_IMAGE   当前项目镜像地址
$CI_PROJECT_DIR      项目工作目录
```

原则：密钥放 Variables/Secret，不写进 `.gitlab-ci.yml`；Masked 不能完全防泄露，敏感值仍要限制权限。

### 七、Registry 与 Package Registry

```text
Container Registry  存 Docker 镜像
Package Registry    存 npm、Maven、PyPI、Generic 包
```

```bash
docker login registry.example.com -u <user> -p <token>
docker tag app:latest registry.example.com/group/app:v1.2.3
docker push registry.example.com/group/app:v1.2.3
```

实践：

```text
· 镜像 tag 用 git sha 或语义化版本，生产不要用 latest
· 项目/组级清理策略，避免磁盘被旧镜像占满
· 私有镜像拉取用 Deploy Token / Robot Account
```

### 八、备份、恢复与升级

```bash
# 备份（在 GitLab 容器/主机内执行）
gitlab-backup create

# 单独备份配置和密钥
cp /etc/gitlab/gitlab.rb /backup/
cp /etc/gitlab/gitlab-secrets.json /backup/

# 健康检查
curl -s -o /dev/null -w '%{http_code}\n' https://gitlab.example.com/health
gitlab-ctl status
gitlab-ctl tail
```

恢复要点：

```text
· 恢复前确认 GitLab 版本一致
· 先恢复 gitlab-secrets.json，再恢复备份
· 恢复期间停 puma/sidekiq，避免写入
· 恢复后 gitlab-ctl reconfigure，再验证登录/仓库/流水线
```

升级：

```text
· 先备份，再按 minor 逐级升级，不要跨大版本
· 升级前看 Release Notes 和废弃 API
· 升级后检查 /health、Runner、Pipeline、Registry
```

------

### 九、glab 常用命令速查表

```Shell
# 语法结构：glab <command> <subcommand> [flags]

# ------------------------------------------------------------
# 认证管理（首次使用必须先登录）
# ------------------------------------------------------------
glab auth login                          # 交互式登录（默认 GitLab.com）
glab auth login --hostname gitlab.example.com   # 登录自建 GitLab 实例
glab auth login --stdin < token.txt      # 从文件读取 Personal Access Token 登录
glab auth status                         # 查看当前认证状态和登录用户
glab auth logout                         # 退出当前认证

# ------------------------------------------------------------
# 仓库操作（repo / project）
# ------------------------------------------------------------
glab repo clone group/project            # 克隆仓库到本地
glab repo create my-project --private    # 创建私有仓库（--public 为公开）
glab repo fork group/project             # Fork 仓库到自己的账户下
glab repo view                           # 查看当前仓库信息
glab repo view group/project             # 查看指定仓库信息
glab repo view --web                     # 在浏览器中打开仓库页面
glab repo list                           # 列出你有权限访问的仓库
glab repo search "keyword"               # 搜索仓库
glab repo archive group/project          # 下载仓库归档文件

# ------------------------------------------------------------
# 合并请求（MR）——最常用的模块
# ------------------------------------------------------------
glab mr create                           # 交互式创建 MR
glab mr create --fill                    # 根据当前分支和提交信息自动填充 MR 内容
glab mr create --title "feat: xxx" --description "描述" \
  --target-branch develop                # 指定标题、描述和目标分支
glab mr create --draft --title "WIP: xxx"  # 创建草稿 MR（Draft）
glab mr create --push                    # 推送当前分支并同时创建 MR
glab mr list                             # 列出当前仓库的 MR
glab mr list --assignee=@me              # 列出分配给你的 MR
glab mr list --reviewer=@me              # 列出需要你审查的 MR
glab mr list --state merged              # 列出已合并的 MR（opened/closed 同理）
glab mr view 123                         # 查看 MR #123 详情
glab mr view 123 --web                   # 在浏览器中打开 MR #123
glab mr diff 123                         # 查看 MR #123 的代码变更
glab mr checkout 123                     # 检出 MR #123 的分支到本地
glab mr approve 123                      # 批准 MR #123
glab mr merge 123                        # 合并 MR #123
glab mr merge 123 --squash --remove-source-branch  # 压缩合并并删除源分支
glab mr note 123 -m "评论内容"            # 为 MR #123 添加评论
glab mr close 123                        # 关闭 MR #123
glab mr reopen 123                       # 重新打开 MR #123
glab mr update 123 --title "新标题"       # 修改 MR 标题
glab mr update 123 --add-label bug       # 为 MR 添加标签
glab mr update 123 --ready               # 将草稿 MR 标记为就绪

# ------------------------------------------------------------
# 议题（Issue）
# ------------------------------------------------------------
glab issue create                        # 交互式创建 Issue
glab issue create --title "Bug: xxx" --label bug   # 带标题和标签创建
glab issue create --title "xxx" --assignee @me     # 创建并分配给自己
glab issue list                          # 列出当前仓库的 Issue
glab issue list --assignee @me           # 列出分配给你的 Issue
glab issue list --label "bug"            # 按标签筛选
glab issue list --search "关键词"         # 按关键词搜索
glab issue view 123                      # 查看 Issue #123 详情
glab issue view 123 --web                # 在浏览器中打开 Issue #123
glab issue note 123 -m "评论内容"         # 为 Issue #123 添加评论
glab issue close 123                     # 关闭 Issue #123
glab issue reopen 123                    # 重新打开 Issue #123
glab issue update 123 --title "新标题"    # 修改 Issue 标题
glab issue update 123 --add-label "in-progress"  # 为 Issue 添加标签

# ------------------------------------------------------------
# CI/CD 流水线与作业
# ------------------------------------------------------------
glab ci status                           # 查看当前分支流水线状态
glab ci list                             # 列出最近的流水线
glab ci list --status=failed             # 只列出失败的流水线
glab ci view                             # 交互式查看流水线（可执行操作）
glab ci view main                        # 查看指定分支的流水线
glab ci trace                            # 交互式选择作业并实时流式输出日志
glab ci trace build                      # 流式输出指定作业的日志
glab ci retry <job-name或id>             # 重试失败的作业
glab ci cancel pipeline                  # 取消正在运行的流水线
glab ci run                              # 手动触发一条新的流水线
glab ci run --variables-file /tmp/vars.json  # 触发流水线并传入变量文件

# ------------------------------------------------------------
# 全局常用标志（适用于大多数命令）
# ------------------------------------------------------------
-R, --repo OWNER/REPO    # 指定操作仓库（默认当前目录关联的仓库）
--help                   # 查看命令帮助
--web, -w                # 在浏览器中打开结果（view/list 等命令常用）

# ------------------------------------------------------------
# 实用技巧
# ------------------------------------------------------------
glab alias set mr glab mr                # 设置命令别名，简化输入
glab api projects/123                    # 直接调用任意 GitLab API 端点
glab config set host gitlab.example.org --global  # 全局设置默认 GitLab 主机
export GITLAB_TOKEN="your-token"         # 通过环境变量注入 Token，避免交互登录
```



### 十、面试速答

```text
Q：Project 和 Group 的区别？
A：Project 是一个仓库及其 Issue/MR/Pipeline/Registry；Group 是项目集合，可嵌套子组，统一管理成员、变量和 Runner。

Q：GitLab 角色怎么分？
A：Guest 看 Issue，Reporter 看代码/评论，Developer 推送和建 MR，Maintainer 管分支/Runner/变量/合并，Owner 管项目和成员。

Q：保护分支的作用？
A：禁止直接 push，强制走 MR、CI 通过和代码评审，降低误操作风险。

Q：MR Pipeline 和 Branch Pipeline 区别？
A：MR Pipeline 针对合并请求，Branch Pipeline 针对分支提交；用 workflow 规则避免同一次提交跑两条。

Q：Runner 一直 pending 怎么查？
A：Runner 在线、tags 匹配、protected 限制、并发是否已满。

Q：protected variable 是什么？
A：只在保护分支/Tag 的流水线可用，防止生产密钥被普通分支读取。

Q：GitLab 备份要备什么？
A：gitlab-backup 生成的备份 + /etc/gitlab/gitlab.rb + gitlab-secrets.json。

Q：Registry 怎么登录？
A：docker login registry.example.com，用 Deploy Token 或 Robot Account，不要把密码写进流水线。

Q：glab 怎么登录自建实例？
A：glab auth login --hostname gitlab.example.com。
```
