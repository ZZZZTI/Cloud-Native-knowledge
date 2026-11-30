> Git 是一个分布式版本控制系统，用于跟踪代码变更、支持多人协作开发以及管理项目的完整历史记录。
>

------

### 一、基础操作

#### 1.1 init 仓库

```bash

git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"

# ---------- 在 GitHub 网页上创建空仓库 ----------
# 1. 点击右上角 "+" -> "New repository"
# 2. 填写 Repository name，选择 Public 或 Private
# 3. 不要勾选 README、.gitignore、license，创建完全空仓库
# 4. 复制仓库 URL，https://github.com/your-username/your-repo.git

# ---------- 进入本地项目目录并初始化 ----------
cd /path/to/your-project
git init [-b main]
git remote add origin https://github.com/your-username/your-repo.git

# 创建首次提交
git add .
git commit -m "Initial commit"
git push -u origin main

# 后续日常更新流程
git add .
git commit -m "描述你的更改"
git push
```

#### 1.2 配置和查看

```shell
# ===== 本地仓库配置 =====
git config --global user.name "ZZZZTI"                # 配置用户名
git config --global user.email "19375928071@163.com"  # 配置邮箱
git config --global credential.helper store           # 配置凭证存储（记住密码，避免每次输入）
git config --global --list                            # 查看全局配置
git config --local --list                             # 查看当前仓库配置

# ===== GitHub 远程仓库配置（SSH 密钥） =====
ssh-keygen -t ed25519 -C "19375928071@163.com"        # 生成 SSH 密钥对（推荐 ed25519）
cat ~/.ssh/id_rsa.pub                                 # 查看 RSA 公钥
cat ~/.ssh/id_ed25519.pub                             # 查看 ed25519 公钥
ssh -T git@github.com                                 # 测试 SSH 连接
# 仓库地址示例：git@github.com:ZZZZTI/learn.git
git remote add origin git@github.com:ZZZZTI/learn.git # 添加远程仓库

# ===== 查看 =====
git status                        # 查看文件状态（工作区/暂存区）
git log                           # 查看提交日志
git log --oneline                 # 查看简洁日志（单行显示）
git log --oneline --graph --all   # 查看图形化日志（含所有分支）
git remote -v                     # 查看远程仓库
git diff                          # 查看差异（工作区 vs 暂存区）
git diff --staged                 # 查看差异（暂存区 vs 最新提交）
git diff --cached                 # 查看差异（暂存区 vs 最新提交）
git diff HEAD                     # 查看差异（工作区 vs 最新提交）
git diff main..xxx                # 查看差异（当前分支 vs main 分支）
git branch                        # 查看本地分支
git branch -r                     # 查看远程分支
git branch -a                     # 查看所有分支（本地+远程）
git branch -v                     # 查看分支详情（含最后一次提交）
git stash                         # 临时保存当前修改（用于切换分支）
git stash list                    # 查看 stash 列表
git stash pop                     # 恢复最近的 stash 并删除记录
git stash apply                   # 恢复最近的 stash 但保留记录
git stash drop stash@{0}          # 删除指定 stash
```

#### 1.3 仓库操作

```Shell
# ===== 增删文件 =====
git add file.txt                  # 添加单个文件到暂存区
git add .                         # 添加所有修改和新文件
git add *.java                    # 添加指定类型文件
git rm file.txt                   # 删除文件并加入暂存区
git rm --cached file.txt          # 只从 Git 移除，保留本地文件

# ===== 仓库操作 =====
git remote add <仓库别名> <仓库地址>                    # 添加远程仓库
git remote add origin git@github.com:                # 示例：添加 origin 远程仓库
git remote set-url origin git@github.com:            # 修改远程仓库地址
git remote remove origin                             # 删除远程仓库关联
git clone <仓库地址>                                  # 克隆远程仓库到本地
git clone -b 分支名 <仓库地址>                         # 克隆指定分支
git tag v1.0.0                                       # 为 commit 打标签
git tag -a v1.0.0 -m "版本1.0.0发布"                  # 打带注释的标签
git tag                                              # 查看所有标签
git push origin v1.0.0                               # 推送标签到远程
git push origin --tags                               # 推送所有标签
git tag -d v1.0.0                                    # 删除本地标签
git push origin :refs/tags/v1.0.0                    # 删除远程标签

# ===== 提交 =====
git commit                        # 提交到本地仓库（会打开编辑器输入提交信息）
git commit -m "提交说明"           # 提交并直接写提交信息
git commit -am "提交说明"          # 添加所有已跟踪文件并提交
git commit --amend                # 修改最后一次提交（提交信息或补充文件）

# ===== 远程同步 =====
git fetch                         # 获取远程仓库更新（不自动合并）
git fetch origin                  # 获取指定远程仓库的更新
git fetch --all                   # 获取所有远程仓库的更新
git fetch origin main             # 获取指定分支更新
git pull                          # 拉取远程仓库并自动合并到当前分支
git pull origin main              # 拉取指定远程分支并合并
git pull --rebase                 # 拉取时使用 rebase（保持线性历史）
git push                          # 本地仓库推送到远程仓库
git push -u origin main           # 首次推送并关联远程分支（-u 设置上游分支）
git push origin feat1             # 推送指定分支
git push --all                    # 推送所有分支
git push -f                       # 强制推送（危险，会覆盖远程历史）

# ===== 分支管理 =====
git branch feat1                  # 创建分支
git checkout -b feat1             # 创建并切换到新分支
git switch -c feat1               # 创建并切换到新分支（新语法）
git checkout main                 # 切换分支
git switch main                   # 切换分支（新语法）
git merge feat1                   # 合并分支到当前分支
git branch -d feat1               # 删除本地分支
git branch -D feat1               # 强制删除本地分支
git push origin --delete feat1    # 删除远程分支
git checkout -b feat1 origin/feat1# 拉取远程分支到本地

# ===== 撤销与回退 =====
git checkout -- file.txt          # 撤销工作区修改（未 add）
git restore file.txt              # 撤销工作区修改（新语法）
git reset HEAD file.txt           # 撤销暂存区修改（已 add，未 commit）
git restore --staged file.txt     # 撤销暂存区修改（新语法）
git reset --soft HEAD~1           # 回退到上一个提交（保留修改）
git reset --mixed HEAD~1          # 回退到上一个提交（保留工作区，取消暂存）
git reset --hard HEAD~1           # 回退到上一个提交（丢弃所有修改，危险）
git reset --hard <commit-id>      # 回退到指定 commit
git revert <commit-id>            # 反做某次提交（生成新提交，安全）
```

#### 1.4 忽略文件（.gitignore）

```Shell
# 示例 .gitignore 内容：

# 编译输出
target/
*.class
*.jar

# IDE 配置
.idea/
*.iml

# 系统文件
.DS_Store

# 数据文件（重要）
data/
*.csv
*.parquet

# 配置文件（敏感）
application-prod.properties
*.key
*.pem

# 忽略当前目录这一层级下所有文件
# 保留.gitignore文件
/*
!.gitignore    
```

------

### 二、进阶操作

#### 2.1 冲突解决

```text
什么时候冲突
    两个分支改了同一文件的同一区域，合并时 Git 不知道留哪个。

冲突标记长什么样
    <<<<<<< HEAD
    当前分支的内容
    =======
    要合并进来的内容
    >>>>>>> feature/xxx

处理步骤
    1. git status                看哪些文件冲突（both modified）
    2. 打开文件，删掉标记，保留正确内容（可能是两边都要）
    3. git add <file>            标记已解决
    4. git merge --continue      或 git rebase --continue
```

```Shell
# 想放弃这次合并，回到合并前
git merge --abort
git rebase --abort

# 让 Git 记住你上次怎么解决的，下次自动套用（减少重复劳动）
git config --global rerere.enabled true

# 看某个文件在两个分支上的差异
git diff main...feature -- path/to/file
```

```text
⚠️ rebase 时冲突和 merge 时不一样
    rebase 会逐个 commit 重放，可能同一个冲突出现多次。
    解决完一个继续，不要慌。

⚠️ 冲突解决完要跑测试
    手工合并很容易引入逻辑错误，语法没错但语义错了。
```

#### 2.2 cherry-pick：把某个提交搬到另一个分支

```Shell
# 场景：热修复提交在 main 上，需要同步到 release 分支
git checkout release/1.2
git cherry-pick <commit-sha>

# 一次搬多个
git cherry-pick <sha1> <sha2> <sha3>

# 只搬不提交（先看看改动）
git cherry-pick -n <sha>

# 冲突时
git cherry-pick --continue / --abort / --skip
```

```text
⚠️ cherry-pick 会产生新 commit（sha 变了）
    同一个改动在两个分支上是两个不同的提交，
    以后合并回来可能再次冲突。能用 merge 就别用 cherry-pick。
```

#### 2.3 reflog：误操作的后悔药

```Shell
# 显示 HEAD 的移动历史（包括 reset、rebase、checkout 丢掉的那些）
git reflog

# 典型救火：hard reset 错了
git reset --hard HEAD~3        # 哎呀，退多了
git reflog                     # 找到 reset 之前的 sha
git reset --hard <那个sha>     # 恢复
```

```text
⚠️ reflog 只保留 90 天（默认），且只在本地
    别人帮你找不回来，只能自己找。
```

#### 2.4 reset 三种模式（面试高频）

```Shell
git reset --soft HEAD~1     # 只移动 HEAD，改动留在暂存区
                            # 用途：commit 信息写错，想重新提交
git reset --mixed HEAD~1    # 默认。移动 HEAD，改动退到工作区
                            # 用途：想重新组织要提交的文件
git reset --hard HEAD~1     # 移动 HEAD，丢弃所有改动（危险）
                            # 用途：彻底不要这次提交了
```

```text
记忆方法
    soft   什么都不动，只退 commit
    mixed  退 commit + 退暂存
    hard   退 commit + 退暂存 + 退工作区（改动没了）

⚠️ --hard 之后只能靠 reflog 救（90 天内）
⚠️ 已经 push 的提交不要用 reset 改，用 revert
```

#### 2.5 revert vs reset

```text
reset     改写历史，把 commit 抹掉
revert    生成一个新 commit，内容是「反向操作」

已经推到远端的提交，必须用 revert：
    git revert <sha>          # 生成一个抵消该提交的新提交
    git revert -m 1 <merge>   # 撤销一次 merge（-m 指定保留哪边）

⚠️ 在共享分支上 reset + force push = 把别人的提交搞丢
```

#### 2.6 tag 与 release

```Shell
git tag -a v1.2.0 -m "release 1.2.0"     # 附注标签（推荐，带说明和签名）
git tag -l 'v1.*'                         # 列出
git show v1.2.0                           # 看标签详情
git push origin v1.2.0                    # 推单个
git push origin --tags                    # 推全部

# 打错了
git tag -d v1.2.0                         # 删本地
git push origin :refs/tags/v1.2.0         # 删远端
```

```text
tag 和 branch 的区别
    branch  会移动的指针
    tag     固定指向某个 commit，永远不动

⚠️ 不要用 tag 做「最新版」这种会变的东西
```

#### 2.7 分支模型怎么选

```text
Git Flow（老牌，重）
    main / develop / feature/* / release/* / hotfix/*
    适合：有明确版本发布节奏的产品（如客户端、SDK）
    缺点：分支多，合并路径复杂，和 CI/CD 的快节奏不合

Trunk-Based（现代主流）
    只有 main，功能分支活不过两天，没合并的用 feature flag 藏起来
    适合：Web 服务、微服务
    优点：合并冲突少、发布快
    缺点：要求测试覆盖和 feature flag 能力

GitHub Flow（最简单）
    main + feature 分支 + PR
    适合：小团队、持续部署
```

```text
面试怎么答
    「我们用的是 trunk-based 简化版：main 保护分支，功能走 feature 分支 + MR，
      合并需要 1 个 approve 和流水线通过；发布打 tag，出问题用 revert 回滚，
      不靠长期存在的 develop 和 release 分支。」
```

#### 2.8 常见事故

```text
⚠️ force push 覆盖别人的提交
    保护分支开起来（main 禁止 force push），这是唯一有效的手段。

⚠️ 提交了大文件/密钥
    一旦提交就进了历史，删掉文件也没用（还在历史里）。
    处理：git filter-repo 重写历史 + 立刻轮换密钥。
    预防：pre-commit 钩子 + .gitignore + secret 扫描。

⚠️ 直接在自己分支 rebase main，然后 force push
    只影响自己的分支没问题，但如果分支有人在协作，要提前说。

⚠️ 提交信息写 "fix" "update"
    三个月后没人知道这个提交干了什么。
    规范：<type>(<scope>): <subject>，如 fix(auth): 修复 token 过期未刷新
```

------

------

### 三、查历史与排障

#### 3.1 git log 进阶查询

```Shell
# ---- 搜「代码内容」的变更：谁在哪个提交引入了这段代码 ----
git log -S "func Login"            # 该字符串出现次数变化的提交
git log -G "regex"                 # 用正则匹配 diff 内容
git log -S "timeout=30" -- path/to/file

# ---- 搜提交信息 ----
git log --grep="fix" --oneline
git log --grep="JIRA-123" --all

# ---- 按人、按时间 ----
git log --author="zhangsan"
git log --since="2 weeks ago" --until="yesterday"
git log --since="2026-11-01" --oneline

# ---- 看文件历史 ----
git log -p -- path/to/file         # 每次改动的完整 diff
git log --follow -- path/new.txt   # 跨重命名追踪历史
git log --stat                     # 每个提交改了哪些文件、多少行

# ---- 看某个历史版本的文件 ----
git show v1.0.0:path/to/file
git show <sha>:path/to/file

# ---- 追踪某个函数的演变 ----
git log -L :funcName:file.go
git log -L 10,20:file.go
```

```text
最实用的三个
    git log -S "xxx"        查「这行代码是谁、什么时候加的、为什么加」
    git log --grep          查「有没有人处理过这个问题」
    git log --follow -p     查一个文件改名之前的完整历史
```

#### 3.2 git blame：这行是谁写的

```Shell
git blame file.txt           # 每行：commit / 作者 / 时间 / 内容
git blame -L 10,20 file.txt  # 只看 10-20 行
git blame -w file.txt        # 忽略空白改动（避免格式化提交干扰）
git blame -C -C file.txt     # 检测跨文件复制的代码来源
```

```text
典型用法
    「这段诡异的判断是谁写的、为什么这么写？」
    1. git blame 找到那个提交
    2. git show <sha> 看当时的完整改动 + 提交信息
    3. 顺着提交信息找 issue / MR，看当时的讨论

⚠️ blame 只能告诉你「谁改的」，不能告诉你「为什么」
    要看提交信息和关联的 issue。
⚠️ 格式化提交会污染 blame
    「全量格式化」这种提交会让所有行的 blame 都变成它。用 -w 或 blame.ignoreRevsFile。
```

#### 3.3 git bisect：二分定位引入 bug 的提交

```Shell
git bisect start
git bisect bad                  # 当前版本是坏的
git bisect good v1.0.0          # 这个 tag 是好的

# Git 自动 checkout 到中间的提交，你验证一下，然后：
git bisect good                 # 这个没问题
git bisect bad                  # 这个有问题
# 重复 log2(N) 次：100 个提交约 7 次，1000 个约 10 次

git bisect reset                # 结束，回到原来的分支
```

```Shell
# 自动化：写脚本，返回 0 表示 good，1 表示 bad，125 表示跳过
git bisect run ./check.sh
```

```text
⚠️ bisect 要求每一步都能稳定复现
    bug 是偶发的话，bisect 会给出错误答案。

⚠️ bisect 期间不要改代码
    工作区有未提交改动时，checkout 会失败或被拒绝。
```

------

------
