> Git 命令手册：基础操作、分支撤销、冲突处理、查历史和 CI 常用命令。

-----

## 基础 

### 日常操作 

```bash
# 四个区
工作区 working tree          正在编辑的文件
暂存区 index/stage           git add 之后在这里
本地仓库 repository          git commit 之后的历史
远程仓库 remote              git push 之后的服务器
# 文件状态
untracked                   新文件，Git 没管过
modified                    已跟踪文件被修改
staged                      已 add，等待提交
committed                   已提交
# 执行命令的变化
git add                     工作区 → 暂存区
git commit                  暂存区 → 本地仓库
git push                    本地仓库 → 远程仓库
git fetch                   远程仓库 → 本地仓库（不动工作区）
git pull                    fetch + merge/rebase
git checkout                本地仓库 → 工作区
git restore <file>          工作区 ← 暂存区
git restore --staged <file> 暂存区 ← 本地仓库
git reset --soft            只退本地仓库指针
git reset --mixed           退本地仓库 + 暂存区
git reset --hard            三个区全退
```

```bash
# 日常：状态、暂存、提交、差异
git status                                        # 完整状态
git status -sb                                    # 简短状态 + 分支跟踪信息
git add <file>                                    # 暂存指定文件
git add .                                         # 暂存当前目录全部变更
git add -A                                        # 暂存整个工作区全部变更（含删除）
git add -u                                        # 只暂存已跟踪文件的修改与删除
git add -p                                        # 交互式逐块审查后暂存（推荐）
git commit -m "msg"                               # 提交
git commit -am "msg"                              # 跳过 add，直接提交已跟踪文件
git commit --amend --no-edit                      # 修改最近一次提交但不改消息
git commit --fixup=<commit>                       # 生成 fixup 标记，供 autosquash 归并
git diff                                          # 工作区 vs 暂存区
git diff --staged                                 # 暂存区 vs HEAD
git diff HEAD                                     # 工作区 vs HEAD
git diff main...feature -- src/                   # feature 相对共同祖先改了什么（review 常用）
git diff --stat                                   # 只看增删行数统计
```

```bash
# 远程协作
git remote -v                                     # 查看远程地址
git remote add upstream <url>                     # 添加上游远程
git remote remove origin                          # 删除远程
git fetch --all --prune                           # 拉取所有远程并清理已删除分支的引用
git pull                                          # fetch + merge
git pull --rebase                                 # fetch + rebase
git push                                          # 推送当前分支
git push -u origin <branch>                       # 首次推送并建立跟踪
git push origin --delete <branch>                 # 删除远程分支
git push --force-with-lease                       # 更安全的强制推送（远端有他人新提交时会拒绝）
git push --tags                                   # 推送所有标签
```

```bash
# 撤销、回退与恢复
git restore <file>                                # 丢弃工作区修改（2.23+）
git restore --staged <file>                       # 取消暂存（保留工作区修改）
git restore -s HEAD~1 <file>                      # 从上一个提交恢复文件
git restore -s <commit> <file>                    # 从指定提交恢复文件
git reset HEAD <file>                             # 旧式取消暂存
git reset --soft HEAD~1                           # 撤销最近提交，改动保留在暂存区
git reset --mixed HEAD~1                          # 撤销最近提交，改动保留在工作区（默认）
git reset --hard HEAD~1                           # 撤销提交并丢弃所有改动（慎用）
git revert <commit>                               # 生成反向提交撤销某次提交（安全，不改历史）
git reset --hard HEAD@{2}                         # 回到 reflog 中 2 步之前的状态
git reset --hard <sha>                            # 通过 reflog 找到的提交恢复
git branch recovered <sha>                        # 用 reflog 中丢失分支的最后提交重建分支
```

```bash
# 暂存（把未提交改动临时保存起来，清理工作区）
git stash push -m "说明"                          # 带说明暂存
git stash push -u -m "含未跟踪"                    # 包含未跟踪文件
git stash push -- <file1> <file2>                 # 只暂存指定文件
git stash list                                    # 查看暂存列表
git stash apply                                   # 应用最近暂存，保留在列表中
git stash pop                                     # 应用并删除最近暂存
git stash apply stash@{2}                         # 应用指定暂存
git stash show -p stash@{0}                       # 查看某条暂存的内容
git stash drop stash@{1}                          # 删除指定暂存
git stash clear                                   # 清空所有暂存
```

```bash
# 标签
git tag                                           # 列出标签
git tag v1.0.0                                    # 轻量标签
git tag -a v1.0.0 -m "release"                    # 带注释标签
git tag -d v1.0.0                                 # 删除本地标签
git push origin v1.0.0                            # 推送指定标签
git push origin --delete v1.0.0                   # 删除远程标签
```

### 分支与冲突

```text
# 分支模型
Git Flow
    main/develop/feature/release/hotfix
    适合有明确版本节奏的产品，分支多、合并复杂

Trunk-Based
    只有 main，功能分支活不过两天，未完成用 feature flag
    适合 Web 服务/微服务，要求测试和开关能力

GitHub Flow
    main + feature + PR
    适合小团队、持续部署
```

```text
# ==================== 原理：分支是指针 ====================
提交对象 commit：快照 tree + 父提交 + 作者/信息
分支 ref：.git/refs/heads/<branch> → commit SHA
HEAD 就是“当前检出位置”的指针，正常时指向分支，游离时直接指向提交
HEAD：.git/HEAD → ref: refs/heads/main
git branch <name>   创建 ref，指向某 commit
git switch <branch> 修改 HEAD 指向
分支创建是 O(1)，不复制文件；提交时当前分支 ref 自动前移

# ==================== merge vs rebase ====================
merge：三路合并共同祖先，生成 merge commit，保留真实分叉历史
rebase：把当前分支提交重放到目标分支末端，历史线性，但 SHA 改变
选择：
  公共分支/已推送历史 → merge，不改写历史
  私有分支整理提交 → rebase
  已推送公共历史不要 rebase
共同祖先：git merge-base 确定；两侧对同一区域修改不同则冲突
```

```bash
# 分支：现代命令与旧命令对照
git branch                                        # 列出本地分支
git branch -a                                     # 本地 + 远程分支
git branch -vv                                    # 附带跟踪关系与领先/落后状态
git branch <name>                                 # 创建分支（不切换）
git branch -d <name>                              # 安全删除（未合并会拒绝）
git branch -D <name>                              # 强制删除
git branch -m <new>                               # 重命名当前分支
git switch <branch>                               # 切换分支（2.23+，替代 checkout <branch>）
git switch -c <branch>                            # 创建并切换（替代 checkout -b）
git switch --detach <commit>                      # 游离 HEAD 到指定提交
git checkout <branch>                             # 旧式切换（仍可用）
git checkout -b <branch>                          # 旧式创建并切换

# checkout / switch / restore 的映射关系：
# checkout <branch>          → switch <branch>
# checkout -b <branch>       → switch -c <branch>
# checkout -- <file>         → restore <file>
# checkout HEAD -- <file>    → restore -s HEAD <file>
# 新代码建议用 switch/restore，意图更清晰，避免 checkout 的多义性。
```

```bash
# 合并与变基
git merge <branch>                                # 合并指定分支到当前分支
git merge --no-ff <branch>                        # 禁用快进，保留合并记录
git merge --ff-only <branch>                      # 只允许快进，失败则拒绝
git merge --abort                                 # 中止合并，回到合并前状态
git rebase <branch>                               # 将当前分支变基到目标分支
git rebase -i HEAD~5                              # 交互式整理最近 5 次提交
git rebase -i main                                # 整理自分叉以来所有提交
git rebase --continue                             # 解决冲突后继续
git rebase --skip                                 # 跳过当前提交
git rebase --abort                                # 中止变基，恢复原状
git rebase --autosquash main                      # 自动归并 fixup/squash 标记提交

# 交互式 rebase 编辑器中可用的指令：
# pick   保留提交
# reword 保留提交，修改提交信息
# edit   停在此提交，可 amend 或拆分
# squash 合并到前一个提交，保留两条信息
# fixup  合并到前一个提交，丢弃本条信息
# drop   删除该提交

# merge 保留真实历史，适合公共分支；rebase 产生线性历史，适合整理私有分支。
# 已经推送到公共仓库的历史不要 rebase，否则会破坏他人依赖。
```

```bash
# 冲突解决
# 冲突标记中：<<<<<<< HEAD 是本分支，======= 是分隔，>>>>>>> 是传入分支
git checkout --ours <file>                        # 冲突时取当前分支版本
git checkout --theirs <file>                      # 冲突时取传入分支版本
git add <file>                                    # 解决后标记为已解决
git mergetool                                     # 用图形工具解决冲突
git rerere                                        # 查看/管理 rerere 记录
git rerere forget <file>                          # 忘记某文件的记录解法
# rebase 冲突：解决 → git add → git rebase --continue
# merge 冲突：解决 → git add → git commit
```

### 其他操作

```bash
# 首次推送全流程
cd /path/to/project              # 进入目录
git init                         # 初始化仓库
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git add .                        # 添加所有文件
git commit -m "Initial commit"   # 首次提交
git branch -M main               # 重命名分支为 main
git remote add origin https://github.com/<用户>/<仓库>.git   # 关联远程
git push -u origin main          # 推送
```

```bash
# 配置
git --version                                     # 版本
git config --global user.name "名字"               # 全局用户名
git config --global user.email "邮箱"              # 全局邮箱
git config --global init.defaultBranch main       # 新仓库默认分支（2.28+）
git config --global core.editor "vim"             # 默认编辑器
git config --global pull.rebase false             # pull 默认用 merge；true 为 rebase
git config --global rerere.enabled true           # 记住冲突解法，下次自动复用
git config --list --show-origin                   # 查看所有配置及来源文件
git config --unset user.name                      # 删除某项配置
git config --global alias.lg "log --oneline --graph --decorate --all"  # 设置别名
git -c user.name="临时名" commit -m "msg"          # 仅本次命令生效的临时配置
```

```bash
# 初始化与克隆
git init                                          # 当前目录初始化仓库
git init -b main                                  # 指定初始分支名（2.28+）
git init --bare /srv/git/repo.git                 # 创建裸仓库（中央仓库，无工作区）
git clone <url>                                   # 完整克隆
git clone -b develop --single-branch <url>        # 只克隆指定分支
git clone --depth 1 <url>                         # 浅克隆：只取最近 1 次提交（CI 常用）
git clone --recurse-submodules <url>              # 连同子模块一起克隆
git clone --filter=blob:none <url>                # 部分克隆：历史元数据全要，文件按需下载
git clone --sparse <url>                          # 初始只检出根目录，配合 sparse-checkout
git clone --mirror <url>                          # 镜像克隆：裸仓库 + 映射所有引用
```

```bash
# 查看历史与追溯
git log --oneline --graph --all                   # 图形化查看所有分支
git log -n 5 --stat                               # 最近 5 条提交及文件统计
git log -p <file>                                 # 某文件的历次修改内容
git log -S "functionName" --oneline               # 搜索某段代码何时被添加/删除
git log -G "TODO.*hack" --oneline                 # 用正则搜索改动
git log --follow --oneline -- <file>              # 跟踪文件经过重命名后的历史
git show <commit>                                 # 查看某次提交详情
git blame <file>                                  # 逐行显示最后修改者
git blame -L 50,70 <file>                         # 只查看指定行范围
git blame -w <file>                               # 忽略空白变化
git shortlog -sn                                  # 按提交数统计贡献者
```

```bash
# CI 和脚本常用
git status --porcelain                            # 简洁固定格式（XY 路径），判断工作区是否干净
git diff --exit-code                              # 有未暂存差异返回 1，否则 0，可用于 CI 门禁
git clone --depth 1 <url>                         # 浅克隆：只要最新代码
git clone --depth 1 --branch v1.2.0 <url>         # 浅克隆指定 tag/分支
git fetch --depth 1 origin main                   # 浅拉取 main
git describe --tags --always                      # 生成版本号
git describe --tags --always --dirty              # 带 dirty 标记版本号
git rev-parse --short HEAD                        # 短 commit sha
git rev-parse HEAD                                # 完整 commit sha
git rev-parse --abbrev-ref HEAD                   # 当前分支名
git merge-base --is-ancestor <sha> HEAD && echo "已包含"   # 判断 commit 是否已包含
git diff --name-only HEAD~1 HEAD -- services/user         # monorepo：只看指定目录改动
git fetch origin "refs/merge-requests/<id>/head:mr/<id>"  # CI 拉 GitLab MR 代码
git fetch origin "refs/pull/<id>/head:pr/<id>"            # CI 拉 GitHub PR 代码
```

```bash
# 文件操作与清理
git rm <file>                                     # 删除并暂存删除
git rm --cached <file>                            # 取消跟踪但保留本地文件
git mv <old> <new>                                # 移动/重命名并暂存（比 mv+add+rm 更可靠）
git clean -n                                      # 预览将被删除的未跟踪文件（先跑这个）
git clean -fd                                     # 删除未跟踪文件和目录（慎用）
git clean -fdx                                    # 连同 .gitignore 忽略的文件一起删除（极慎用）
```

```bash
# 其他实用命令
git cherry-pick <commit>                          # 将某次提交应用到当前分支
git reflog                                        # 查看 HEAD 操作历史（找回丢失提交）
git bisect start                                  # 开始二分查找问题提交
git shortlog -sn                                  # 按提交数统计贡献者
git archive --format=zip HEAD > code.zip          # 导出当前版本压缩包
```

### .gitignore

```bash
# ==================== 已跟踪文件为什么还能提交？ ====================
# .gitignore 不追溯已跟踪文件；曾 git add 并提交过的文件仍会被跟踪

# 停止跟踪的正确步骤：
git rm --cached path/to/file        # 从索引移除，保留本地文件
echo "path/to/file" >> .gitignore   # 加入忽略
git commit -m "stop tracking ..."   # 提交移除

git add -f path/to/file             # 临时强制添加被忽略文件（非常规）

# ==================== 调试 ====================
git check-ignore -v -- path/to/file            # 定位命中的规则及行号
git check-ignore -v --no-index -- path/to/file # 忽略索引状态，仅检查规则
git status --ignored                           # 查看被忽略的文件
```

```.gitignore
# ==================== 模式语法 ====================
*.log            # 任意层级下的 .log 文件
build/           # 只匹配目录 build/（不匹配同名文件）
/build/          # 只匹配仓库根目录下的 build/
doc/*.txt        # * 不匹配 /，只匹配该层
**/foo           # ** 匹配任意层级，等价于 foo
abc/**           # abc/ 下任意深度
a/**/b           # a 与 b 之间任意层
!important.log   # 否定规则：重新纳入之前被忽略的文件
temp-*           # 匹配任意以 temp- 开头的文件或目录
[0-9].txt        # 字符范围

# ==================== 常见模板（精简） ====================
# --- 通用 ---
.DS_Store
Thumbs.db
*.swp
*.swo
*~
.idea/
.vscode/

# --- Node.js ---
node_modules/
npm-debug.log*
.env
.env.local
dist/
coverage/

# --- Python ---
__pycache__/
*.py[cod]
*.so
venv/
*.egg-info/
dist/
build/

# --- Java / Maven / Gradle ---
*.class
*.jar
target/
build/
.gradle/
*.iml
```


### 协作与安全

```bash
# 提交信息规范
<type>(<scope>): <subject>

feat      新功能
fix       bug 修复
docs      文档
style     格式
refactor  重构
perf      性能
test      测试
chore     构建/工具/依赖
ci        CI 配置

示例：
feat(auth): 支持微信扫码登录
fix(api): 修复分页参数越界导致 500
feat(api)!: 移除 v1 接口
```

```conf
# SSH多账号
# ~/.ssh/config
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work

Host gitlab-work
    HostName gitlab.company.com
    Port 2222
    User git
    IdentityFile ~/.ssh/id_ed25519_work
```

```bash
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work
ssh -T git@github-work
git clone git@github-work:company/repo.git
```

```bash
# 凭据安全
git config --global credential.helper store      # 明文，不推荐
git config --global credential.helper osxkeychain
git config --global credential.helper manager
git config --global credential.helper 'cache --timeout=3600'
```


------


---

## 实战

### 日常工作流

```bash
1. 新功能分支开发并推送

git switch main  # 切到主干分支
git pull --ff-only  # 仅快进方式拉取最新主干
git switch -c feature/login  # 新建并切到功能分支
git add -A  # 修改代码后暂存所有变更
git commit -m "feat: 登录功能"  # 提交功能改动
git push -u origin feature/login  # 推送功能分支并建立上游
```

```bash
2. 功能分支同步最新主干

git switch feature/login  # 切到功能分支
git fetch origin  # 拉取远程最新引用
git rebase origin/main  # 将功能分支变基到最新主干
git add path/to/conflicted-file  # 冲突解决后标记该文件已解决
git rebase --continue  # 继续完成变基
git push --force-with-lease  # 安全强推更新后的功能分支
```

```bash
3. 临时保存修改后切换分支

git stash push -m "wip: 登录页"  # 临时保存当前修改
git switch main  # 切到主干处理其他事情
git pull --ff-only  # 更新主干代码
git switch -  # 切回上一个分支
git stash pop  # 恢复最近一次暂存并删除该暂存
```

```bash
4. 撤销修改或修正最近提交

git restore path/to/file  # 丢弃工作区中单个文件的修改
git restore --staged path/to/file  # 取消暂存但保留文件修改
git reset --soft HEAD~1  # 撤销最近一次提交但保留改动在暂存区
git commit -m "fix: 重新提交"  # 重新提交整理后的改动
```

```bash
5. 热修复并 cherry-pick 到发布分支

git switch main  # 切到主干分支
git pull --ff-only  # 拉取最新主干
git switch -c hotfix/urgent  # 新建热修复分支
git add -A  # 暂存紧急修复改动
git commit -m "fix: 紧急修复"  # 提交热修复
git push -u origin hotfix/urgent  # 推送热修复分支
git switch release  # 切到发布分支
git cherry-pick COMMIT_HASH  # 摘取热修复提交到发布分支
git push  # 推送发布分支
```

```bash
6. 合并主干并解决冲突

git switch feature/login  # 切到功能分支
git merge origin/main  # 将最新主干合入当前分支
git status  # 查看冲突文件和处理状态
git add path/to/conflicted-file  # 冲突解决后标记文件已解决
git commit  # 完成合并提交
git push  # 推送合并结果
```

### 排障场景

```bash
场景 1：提交错了，但还没 push——软撤回重新提交

git reset --soft HEAD~1  # 撤销最近一次提交，所有改动保留在暂存区
# 修改文件或调整暂存内容
git commit -m "fix: 修正后的提交"  # 重新提交，历史中只保留这一次提交
```

```bash
场景 2：提交已经 push——用 revert 安全撤销

git log --oneline -5  # 找到要撤销的提交哈希
git revert <commit-hash>  # 生成一个反向提交，抵消目标提交的改动，不改写历史
# 如有冲突，解决后 git add <冲突文件>
git revert --continue  # 冲突解决后继续完成 revert
git push  # 推送反向提交，协作分支上不要用 force push
```

```bash
场景 3：git reset --hard 后代码“消失”——用 reflog 找回

git reflog  # 查看 HEAD 的移动历史，找到 reset 之前的那条提交记录
git reset --hard <目标commit哈希>  # 将当前分支强制指回丢失的提交，代码恢复
# 若不想覆盖当前分支，先建救援分支：
git checkout -b rescue/lost-work <目标commit哈希>  # 基于丢失的提交创建新分支
```

```bash
场景 4：误删了分支——用 reflog 重建

git reflog  # 查找被删分支在删除前的最后一个提交哈希
git checkout -b <分支名> <commit哈希>  # 用该提交重新创建分支，分支即恢复
```

```bash
场景 5：游离 HEAD 下做了提交，切回分支后“不见了”

git reflog  # 找到游离状态下的 commit 记录，记下哈希
git checkout <原分支名>  # 先回到你想保留这些改动的分支
git cherry-pick <游离提交哈希>  # 将游离提交的内容摘取到当前分支，最安全
# 也可先给游离提交建临时分支：
# git checkout <游离提交哈希>
# git branch temp-recover
# git checkout <原分支名>
# git merge temp-recover
```

```bash
场景 6：合并冲突搞乱了，想放弃这次合并

git merge --abort  # 中止合并，工作区和索引恢复到合并前状态
# 如果合并已经提交，但想整体丢掉这次合并：
git reset --hard ORIG_HEAD  # ORIG_HEAD 是危险操作前 Git 自动保存的备份指针
```

```bash
场景 7：误执行 git push --force 覆盖了远程历史

git reflog  # 找到强制推送前本地分支的最新提交哈希
git reset --hard <旧提交哈希>  # 将本地分支恢复到被覆盖前的状态
git push --force-with-lease origin <分支名>  # 重新推送恢复远程，--force-with-lease 比 --force 更安全
```

### 常见报错

```bash
# detected dubious ownership：仓库目录属主与当前用户不一致（容器/CI/sudo 常见）
git config --global --add safe.directory /path/to/repo  # 精确信任该目录，不要直接写 '*'

# index.lock: File exists：上次 git 操作被中断，锁文件残留
ps aux | grep git                       # 先确认没有 git 进程在跑
rm -f .git/index.lock                   # 确认无进程后再删锁文件

# ! [rejected] ... non-fast-forward / fetch first：远程有你没有的提交
git fetch origin                        # 先取远程最新
git rebase origin/main                  # 本地提交变基到远程之上（冲突时 git add + git rebase --continue）
git push                                # 再推送

# fatal: refusing to merge unrelated histories：两个仓库没有共同祖先
git pull origin main --allow-unrelated-histories  # 显式允许合并无关历史

# hint: Divergent branches / Need to specify how to reconcile
git pull --rebase                       # 本次用变基拉取
git config pull.rebase true             # 之后默认变基（合并则 false）

# Permission denied (publickey)：SSH 认证失败
ls -ld ~/.ssh ~/.ssh/id_*               # 权限要求：.ssh 700、私钥 600
ssh-add -l                              # 查看已加载的密钥
ssh -vT git@github.com                  # -v 打印握手过程，定位在哪步被拒

# SSL certificate problem：内网自签证书或代理拦截
git config --global http.sslCAInfo /path/ca.crt   # 推荐信任 CA；-c http.sslVerify=false 只用于临时排障

# fatal: The current branch X has no upstream branch
git push -u origin <分支名>             # -u 绑定上游，之后可直接 git push

# error: src refspec main does not match any：仓库里还没有该分支/提交
git status                              # 确认当前分支与提交是否存在（注意是 main 还是 master）

# fatal: cannot lock ref / unable to update local ref：ref 文件损坏或并发写
git show-ref                            # 检查 ref
rm -f .git/refs/remotes/origin/<分支名>  # 备份后删损坏的远程 ref，下次 fetch 重建
git fetch --prune                       # 重新拉取并清理

# fatal: not a git repository：执行目录不对
pwd && git rev-parse --is-inside-work-tree  # 确认是否在仓库内
```

