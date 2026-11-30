> Git 原理与协作：讲清 Git 的内部模型（几个区、HEAD、merge 与 rebase），以及团队协作规范。
> 覆盖：四个区与文件状态、HEAD 与 detached HEAD、merge 的三种情况、rebase 详解、
> SSH 多账号、凭据安全、提交规范、CI 场景的 Git 技巧。

------

### 一、Git 原理

#### 1.1 四个区与文件状态

```text
四个区
    工作区 working tree     你正在编辑的文件（磁盘上能看到的）
    暂存区 index / stage    git add 之后放在这里，等待提交
    本地仓库 repository     git commit 之后的提交历史（.git 目录里的对象）
    远程仓库 remote         git push 之后在服务器上的

一条命令动的是哪一步
    git add       工作区 → 暂存区
    git commit    暂存区 → 本地仓库
    git push      本地仓库 → 远程仓库
    git fetch     远程仓库 → 本地仓库（不动工作区）
    git pull      fetch + merge（或 --rebase）
    git checkout  本地仓库 → 工作区
```

```text
文件的四种状态
    状态          含义                      怎么进入
    untracked     新文件，Git 没管过        新建文件
    modified      已跟踪的文件被改了         编辑文件
    staged        改动已放进暂存区           git add
    committed     已提交到本地仓库           git commit

流转关系
    untracked ──add──> staged ──commit──> committed
        ↑                │                    │
        │                │   再次编辑          │
        │                └────> modified <─────┘
        └── rm --cached ─┘

查看当前状态      git status
```

```text
为什么必须有这个模型
    因为所有「撤销」命令的差别，本质是「回退到哪个区」：

    命令                          回退什么
    git restore <file>            工作区 ← 暂存区（丢弃未 add 的改动）
    git restore --staged <file>   暂存区 ← 本地仓库（取消 add）
    git reset --soft              本地仓库指针后移，暂存区不变
    git reset --mixed             本地仓库 + 暂存区都退，工作区不变
    git reset --hard              三个区全退（改动消失）
```

#### 1.2 HEAD 与 detached HEAD

```text
HEAD 是什么
    指向「你当前在哪儿」的指针，通常指向某个分支的最新提交。

常见写法
    HEAD          当前提交
    HEAD~1        往前 1 个提交（第 1 父提交）
    HEAD~3        往前 3 个
    HEAD^         等同于 HEAD~1
    HEAD^2        合并提交的第 2 个父（只有 merge 出来的提交才有）
    HEAD@{2}      reflog 里往前第 2 次移动
```

```text
detached HEAD（分离头指针）
    直接 checkout 到一个 commit 而不是分支：
        git checkout a1b2c3d
    此时 HEAD 指向具体提交，不属于任何分支。
    在这个状态下的提交不属于任何分支，切走之后就找不到了（只能靠 reflog）。

什么时候会进入
    git checkout <commit-sha>
    git checkout v1.2.0          # checkout 标签也是
    git rebase 过程中
```

```text
⚠️ 只想「看看旧版本」用 git show，不要 checkout
    git show v1.2.0:path/to/file

⚠️ 真的需要基于旧版本改，先建分支
    git switch -c hotfix/from-v1.2 v1.2.0

⚠️ 已经在 detached HEAD 提交了，想保住
    git switch -c rescue-branch      # 把当前提交挂到新分支上
```

#### 1.3 merge 的三种情况

```text
① 快进合并 fast-forward
    目标分支自分叉后没有新提交，Git 直接把指针前移，不产生合并节点。

        A---B---C        main
             \
              D---E      feature/xxx
    之后：A---B---C---D---E   main（历史是一条直线）

② 三方合并 3-way merge
    两边都有新提交，Git 生成一个新的 merge commit（有两个父）。

        A---B---C        main
             \
              D---E      feature/xxx
    之后：A---B---C---M    main
                  \   /
                   D-E

③ 强制非快进 --no-ff
    即使能快进也生成合并节点，保留「这里合并了一个功能」的边界。
```

```Shell
git merge feature/xxx              # 默认：能快进就快进
git merge --no-ff feature/xxx      # 强制生成合并节点
git merge --ff-only feature/xxx    # 只允许快进，否则报错（保护主干用）
git merge --squash feature/xxx     # 把分支所有提交压成一个，不产生合并节点
```

```text
为什么很多团队要求 --no-ff
    快进合并后历史变成直线，看不出「哪些提交属于同一个功能」。
    出问题想整体回滚时找不到边界，只能逐个 commit revert。
    有合并节点就能一次 revert -m 1 <merge-sha> 回滚整个功能。

⚠️ --squash 的代价
    压缩后功能分支上的提交历史在主干上消失，
    blame 只能看到一个大提交，追溯困难。
```

#### 1.4 rebase 详解

```text
做什么
    把你分支上的提交逐个「重放」到目标分支的最新提交之后。
    结果历史是线性的，但所有 commit 的 sha 都变了（是副本，不是原件）。

    rebase 前：
        A---B---C          main
             \
              D---E        feature

    git switch feature && git rebase main

    rebase 后：
        A---B---C---D'---E'   feature
                 （D/E 的副本，sha 变了）
```

```text
merge vs rebase（面试高频）
    维度           merge                    rebase
    ──────────────────────────────────────────────────────────
    历史形状        分叉，有合并节点           线性，一条直线
    commit sha     不变                       全部改变
    可追溯性        保留「什么时候合进来的」    看起来像一直在主干上开发
    冲突处理        一次解决所有冲突           每个被重放的提交都可能冲突
    是否改写历史     否                        是
    能否用于公共分支  能                        不能
    适用            功能分支合入主干            本地分支同步上游
```

```text
什么时候用哪个
    同步上游到本地分支        rebase（历史干净，没有一堆无意义的 merge）
    功能分支合进主干          merge --no-ff（保留功能边界）
    已经 push 的公共分支      绝对不要 rebase
    自己的分支、还没人基于它工作  可以随便 rebase + force push
```

```text
⚠️ 黄金法则
    不要 rebase 公共分支。
    别人基于你的分支工作时，你 rebase 后他们的提交全部对不上。
```

```Shell
# 交互式 rebase：整理最近 3 个提交
git rebase -i HEAD~3

# 编辑器里每个提交前有命令，改命令即可
#   pick     保留
#   reword   保留但改提交信息
#   edit     停下来修改这个提交的内容
#   squash   合并到上一个提交（保留提交信息）
#   fixup    合并到上一个提交（丢弃提交信息）
#   drop     删除这个提交

# 把功能分支「搬」到另一个基点上（常用于把一个分支从老主干挪到新主干）
git rebase --onto new-base old-base feature

# 中途放弃
git rebase --abort
```

```text
⚠️ rebase 冲突要逐个提交解决
    重放每个提交都可能冲突，解决后 git add <file> + git rebase --continue。
    和 merge 一次性解决不同，不要慌。

⚠️ rebase 后 push 必须 -f
    sha 变了，远端历史对不上。
    只在「自己的分支」上这么做。
```

------

### 二、协作与安全

#### 2.1 SSH 多账号配置

```text
场景
    同一台机器上，既要访问个人 GitHub，又要访问公司的 GitHub / GitLab。

~/.ssh/config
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

```Shell
# 生成两对密钥（-f 指定文件名，避免覆盖默认的 id_ed25519）
ssh-keygen -t ed25519 -C "personal@mail.com" -f ~/.ssh/id_ed25519_personal
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work

# 分别把公钥传到对应的平台
cat ~/.ssh/id_ed25519_personal.pub
cat ~/.ssh/id_ed25519_work.pub

# 测试（注意用的是 Host 别名）
ssh -T git@github.com          # 走 personal
ssh -T git@github-work         # 走 work

# 克隆 / 设置 remote 时用别名
git clone git@github-work:company/repo.git
git remote set-url origin git@github-work:company/repo.git
```

```text
⚠️ 没有 config 别名时会怎样
    两个账号都写 github.com，Git 只会用第一把能匹配的钥匙，
    另一个必然报 403 / Permission denied。
```

#### 2.2 凭据存储的安全问题

```Shell
# ⚠️ 这个配置是明文存储
git config --global credential.helper store
# 凭据会写进 ~/.git-credentials（明文），多用户机器或容器镜像里等于泄露
```

```Shell
# 按平台选更安全的方式
git config --global credential.helper osxkeychain                # macOS 钥匙串
git config --global credential.helper manager                    # Windows 凭据管理器
git config --global credential.helper 'cache --timeout=3600'     # 内存缓存 1 小时

# 查看当前用的什么
git config --global --get credential.helper
```

```text
⚠️ 三件不该做的事
    1. 把 token 写进 remote URL
       https://<token>@github.com/u/r.git  → 会进 .git/config 和 shell 历史
    2. 把 ~/.git-credentials 提交进仓库
    3. 个人账号和公司账号共用同一个 token

现在推荐
    SSH 密钥（首选）> 平台凭据管理器 > 内存缓存 > 明文 store
```

#### 2.3 提交信息规范

```text
Conventional Commits 格式
    <type>(<scope>): <subject>

type
    feat      新功能
    fix       bug 修复
    docs      文档
    style     格式（不影响逻辑）
    refactor  重构（不是新功能也不是修 bug）
    perf      性能优化
    test      测试
    chore     构建 / 工具 / 依赖
    ci        CI 配置

示例
    feat(auth): 支持微信扫码登录
    fix(api): 修复分页参数越界导致 500
    refactor(db): 把连接池配置抽到独立模块
    docs(readme): 补充本地开发步骤
```

```text
好处
    1. 一眼看出改动性质，review 有重点
    2. 能自动生成 CHANGELOG（semantic-release / standard-version）
    3. 能自动决定版本号：
       feat → minor（1.2.0 → 1.3.0）
       fix  → patch（1.2.0 → 1.2.1）
       BREAKING CHANGE → major（1.2.0 → 2.0.0）

⚠️ 破坏性变更必须显式标注
    feat(api)!: 移除 v1 接口
    或正文写 BREAKING CHANGE: 移除了 /api/v1/users
```

------

### 三、CI 场景的 Git 技巧

#### 3.1 浅克隆：CI 里别拉全部历史

```Shell
git clone --depth 1 https://github.com/user/repo.git          # 只要最新一个提交
git clone --depth 1 --branch v1.2.0 https://...               # 只拉某个 tag
git fetch --depth 1 origin main
```

```text
省什么
    大仓库的完整历史可能有几个 GB，CI 每次都拉一遍是纯浪费。
    只要构建的话，--depth 1 通常快几秒到几十秒。

⚠️ 浅克隆的副作用
    git describe / git log / git blame 都受限（历史不全）。
    需要版本号时用 --depth 50 或 fetch --unshallow。
```

#### 3.2 生成版本号和镜像 tag

```Shell
# 基于最近的 tag 生成版本号
git describe --tags --always               # v1.2.3-5-gabc1234（5 个提交之后，sha abc1234）
git describe --tags --always --dirty       # 工作区有改动时后缀 -dirty
git describe --tags --abbrev=0             # 只拿最近的 tag 名

# 拿短 sha 打镜像 tag
git rev-parse --short HEAD                 # abc1234
git rev-parse --short=8 HEAD               # abc12345
git rev-parse HEAD                         # 完整 sha

# 当前分支名
git rev-parse --abbrev-ref HEAD
```

```Shell
# 判断某个 commit 是否已在当前分支（决定要不要部署）
git merge-base --is-ancestor <sha> HEAD && echo "已包含"

# 只看某个目录/服务的改动（monorepo 里判断要不要构建这个服务）
git diff --name-only HEAD~1 HEAD -- services/user

# 导出某个版本的代码（不带 .git，可直接分发）
git archive --format=tar.gz --prefix=app-1.2.0/ v1.2.0 > app-1.2.0.tar.gz
```

#### 3.3 其他实用命令

```Shell
# worktree：同一个仓库检出多个分支到不同目录（不用 stash 来回切）
git worktree add ../hotfix hotfix/urgent
git worktree list
git worktree remove ../hotfix

# 子模块
git submodule add <url> libs/xxx
git clone --recurse-submodules <url>
git submodule update --init --recursive

# 清理未跟踪文件（⚠️ 不可恢复，先 dry-run）
git clean -nd              # 看会删什么
git clean -fd              # 真的删
git clean -fdx             # 连 .gitignore 里的也删（慎用）

# stash 的进阶用法
git stash -p               # 交互式挑选要 stash 的改动
git stash list
git stash apply stash@{1}  # 恢复指定的那条
git stash branch fix-br    # 从 stash 建一个新分支（解决冲突更方便）
```

```text
⚠️ git clean -fdx 是最危险的命令之一
    它会删掉所有未跟踪文件，包括 .gitignore 忽略的本地配置、
    编译产物、甚至你的 .env。执行前一定先 -n 看一眼。
```

------


```text
□ 能画出工作区 / 暂存区 / 本地仓库 / 远程仓库，说清每条命令动的是哪一步
□ 能用这个模型解释 reset --soft / --mixed / --hard 的差别
□ 知道 detached HEAD 怎么进去、提交会丢、怎么救
□ 能说清快进合并、三方合并、--no-ff 的区别，以及团队为什么要 --no-ff
□ 能说清 merge 和 rebase 的七个区别，知道 rebase 的黄金法则
□ 会用 rebase -i 压缩 / 改写 / 删除提交
□ 配得对 SSH 多账号，知道不加 Host 别名会 403
□ 知道 credential.helper store 是明文，能说出更安全的替代
□ 提交信息遵守 Conventional Commits，知道它怎么联动版本号
□ CI 里会用 --depth 1 和 git describe 生成版本号
```
