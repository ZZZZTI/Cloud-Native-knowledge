> Git 原理与实战：四个区、HEAD、merge/rebase、协作安全，以及密钥泄露、线上回滚、合并冲突三个现场问题。
>
> 目标：不仅会敲命令，还能解释“为什么”，面试时讲得清。

------

### 一、四个区与文件状态

```text
工作区 working tree     你正在编辑的文件
暂存区 index/stage      git add 之后在这里
本地仓库 repository     git commit 之后的历史
远程仓库 remote         git push 之后的服务器
```

命令动的是哪一步：

```text
git add       工作区 → 暂存区
git commit    暂存区 → 本地仓库
git push      本地仓库 → 远程仓库
git fetch     远程仓库 → 本地仓库（不动工作区）
git pull      fetch + merge/rebase
git checkout  本地仓库 → 工作区
```

文件状态：

```text
untracked   新文件，Git 没管过
modified    已跟踪文件被修改
staged      已 add，等待提交
committed   已提交
```

所有“撤销”的本质，是回退到哪个区：

```text
git restore <file>             工作区 ← 暂存区
git restore --staged <file>    暂存区 ← 本地仓库
git reset --soft               只退本地仓库指针
git reset --mixed              退本地仓库 + 暂存区
git reset --hard               三个区全退
```

------

### 二、HEAD 与 detached HEAD

```text
HEAD       当前所在位置，通常指向分支最新提交
HEAD~1     往前 1 个提交
HEAD~3     往前 3 个
HEAD^      等同 HEAD~1
HEAD^2     merge commit 的第 2 个父
HEAD@{2}   reflog 里往前第 2 次移动
```

detached HEAD：

```bash
git checkout <commit-sha>       # 进入分离头指针
git checkout v1.2.0             # checkout tag 也会
```

此时提交不属于任何分支，切走可能“丢失”（可 reflog 救）。

```text
只想看旧版本      git show v1.2.0:path/to/file
要基于旧版本改     git switch -c hotfix/from-v1.2 v1.2.0
已经提交了         git switch -c rescue-branch
```

------

### 三、merge 的三种情况

#### 3.1 快进合并

目标分支自分叉后没有新提交，直接移动指针，不产生合并节点：

```text
A---B---C        main
     \
      D---E      feature
之后：A---B---C---D---E   main
```

#### 3.2 三方合并

两边都有新提交，生成一个有两个父的 merge commit：

```text
A---B---C------M   main
     \        /
      D------E     feature
```

#### 3.3 强制非快进

```bash
git merge feature            # 能快进就快进
git merge --no-ff feature    # 强制生成合并节点
git merge --ff-only feature  # 只允许快进，否则报错
git merge --squash feature   # 压成一个提交，不产生合并节点
```

为什么用 `--no-ff`：

```text
保留“这里合并了一个功能”的边界
出问题可以一次 revert -m 1 <merge-sha> 回滚整个功能
快进合并后历史是直线，看不出功能边界
```

`squash` 的代价：功能分支历史消失，blame 只能看到一个大提交。

------

### 四、rebase

把当前分支的提交逐个重放到目标分支最新提交之后：

```text
rebase 前：
A---B---C          main
     \
      D---E        feature

git switch feature
git rebase main

rebase 后：
A---B---C---D'---E'   feature
```

merge vs rebase：

```text
维度           merge                    rebase
历史形状        分叉，有合并节点           线性
commit sha     不变                       全部改变
冲突处理        一次解决                   每个提交都可能冲突
是否改写历史     否                        是
公共分支        能用                      不能用
适用            功能分支合入主干            本地分支同步上游
```

规则：

```text
同步上游到本地分支        rebase
功能分支合进主干          merge --no-ff
已经 push 的公共分支      不要 rebase
自己的分支、没人基于它    可以 rebase + force push
```

交互式 rebase：

```bash
git rebase -i HEAD~3
# pick/reword/edit/squash/fixup/drop
git rebase --continue
git rebase --abort
```

rebase 冲突会逐个提交重放，解决后 `git add` + `git rebase --continue`；push 需要 `-f`，仅限自己的分支。

------

### 五、协作与安全

#### 5.1 SSH 多账号

`~/.ssh/config`：

```text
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

没有 Host 别名时，两个账号都写 `github.com`，Git 只会用第一把能匹配的钥匙，另一个 403。

#### 5.2 凭据安全

```bash
git config --global credential.helper store      # 明文，不推荐
git config --global credential.helper osxkeychain
git config --global credential.helper manager
git config --global credential.helper 'cache --timeout=3600'
```

不要做：

```text
把 token 写进 remote URL
把 ~/.git-credentials 提交进仓库
个人账号和公司账号共用一个 token
```

优先级：SSH 密钥 > 平台凭据管理器 > 内存缓存 > 明文 store。

#### 5.3 提交信息规范

```text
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
```

示例：

```text
feat(auth): 支持微信扫码登录
fix(api): 修复分页参数越界导致 500
feat(api)!: 移除 v1 接口
```

好处：review 有重点、自动生成 CHANGELOG、自动决定版本号（feat→minor，fix→patch，BREAKING→major）。

------

### 六、分支模型怎么选

```text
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

面试答法：

```text
我们用 trunk-based 简化版：main 是保护分支，功能走 feature 分支 + MR，
合并需要 1 个 approve 和流水线通过；发布打 tag，出问题用 revert 回滚，
不依赖长期存在的 develop/release 分支。
```

------

### 七、实战：误把密钥提交上去

#### 7.1 第一反应：轮换密钥

```text
不要先删文件。git rm --cached 只让新提交没有它，历史里还在。
先假设已泄露：
1. 改数据库密码
2. 禁用旧 AK/SK，发新的
3. 查审计日志有没有异常调用
```

#### 7.2 判断路径

```text
还没 push          改写本地历史即可
刚 push、团队小     filter-repo 清历史 + force push + 通知重新 clone
push 很久、很多人拉过  清历史意义有限，重点轮换密钥 + 加检测
```

#### 7.3 清历史

```bash
pip install git-filter-repo
git clone --mirror <repo-url> repo-backup.git    # 先备份

git filter-repo --path .env --invert-paths
git filter-repo --strip-blobs-bigger-than 100M

git remote add origin <repo-url>
git push --force --all
git push --force --tags
```

通知所有人：不要 `pull`，直接重新 clone；或本地 `git fetch origin && git reset --hard origin/main`。

#### 7.4 防再犯

```bash
echo ".env" >> .gitignore
echo "*.pem" >> .gitignore
pip install pre-commit
```

`.pre-commit-config.yaml`：

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: check-added-large-files
        args: ['--maxkb=500']
```

开启平台 secret scanning，提交前 `git diff --staged` 看一眼。

#### 7.5 验证

```bash
git log --all --oneline -S "AKIDxxxxx"     # 应该没有输出
git log --all -- .env                       # 应该没有输出
git rev-list --all --objects | grep .env    # 应该没有输出
```

坑：只清 main 不清 feature/tag；force push 后同事直接 pull；fork 仓库还有副本；以为清历史就等于没泄露。

------

### 八、实战：线上回滚

#### 8.1 先选回滚层级

```text
流量层    切回旧 Deployment/Pod        秒级
镜像层    镜像 tag 改回上一版           分钟级
代码层    revert 后走正常发布           分钟级
reset+force push  不要用
```

原则：先止损，再治本；先让用户能用，再慢慢 revert。

#### 8.2 应用层回滚

```bash
kubectl rollout undo deploy/app -n prod
kubectl rollout undo deploy/app -n prod --to-revision=3
kubectl rollout history deploy/app -n prod

argocd app history <app>
argocd app rollback <app> <history-id>
```

#### 8.3 revert 代码

```bash
git revert <sha>
git revert -n HEAD~3..HEAD
git commit -m "revert: 回滚 v1.3.0"
git push
```

撤 merge：

```bash
git show --format="%P" -s <merge-sha>   # 看两个父
git revert -m 1 <merge-sha>            # 保留第 1 个父（通常是 main）
```

revert 一个 merge 后，feature 再合入会被认为“已处理”，需要先 revert 那个 revert。

#### 8.4 reset 只用于本地未 push

```bash
git reset --hard HEAD~1
# 已 push 的不要 reset + force push
```

#### 8.5 回滚后

```text
保留现场：镜像 tag、日志、监控截图
开故障单：时间、版本、现象、影响
定位根因，修复后重新发布
补测试，防止回归
```

坑：只回滚代码没回滚数据；数据库迁移不可逆；回滚后没通知相关人；用 reset+force push 回滚公共分支。

------

### 九、实战：合并冲突

#### 9.1 选 merge 还是 rebase

```text
把 main 合进 feature   git merge main    多人共用的 feature 分支
把 feature 变基到 main git rebase main   自己的分支、没人基于它
```

判断：这个 feature 分支还有别人在推代码吗？有 → merge；没有 → rebase。

#### 9.2 merge 路线

```bash
git switch feature/user-login
git fetch origin
git merge origin/main
```

冲突标记：

```text
<<<<<<< HEAD
你的代码
=======
main 的代码
>>>>>>> origin/main
```

处理：

```bash
git status
# 编辑文件，删标记，保留正确内容
git add auth/middleware.go
git commit
git merge --abort        # 放弃
```

#### 9.3 rebase 路线

```bash
git switch feature/user-login
git fetch origin
git rebase origin/main

# 冲突解决后
git add auth/middleware.go
git rebase --continue

git rebase --abort       # 放弃
git rebase --skip        # 跳过当前提交
```

rebase 会逐个提交重放，同一个冲突可能出现多次。

#### 9.4 解决完必须做

```bash
go test ./...                                  # 跑测试
git diff origin/main...HEAD -- auth/middleware.go
grep -rn "<<<<<<<\|=======\|>>>>>>>" .        # 检查残留标记
```

坑：直接用“我的版本”覆盖，静默丢掉 main 的改动；解决完不跑测试；rebase 后不检查就 force push；在公共 feature 分支上 rebase。

------

### 十、Git 对象模型

Git 本质是一个内容寻址的键值数据库：key 是内容的哈希，value 是对象。

```text
blob    文件内容（不包含文件名）
tree    目录结构：文件名、权限、指向 blob/tree 的哈希
commit  指向一棵 tree，记录父提交、作者、提交信息
tag     附注标签对象，指向某个 commit，带说明/签名
```

```text
一次提交的关系：
commit → tree → blob
              → subtree → blob
commit → parent commit → ...
```

常用命令：

```bash
git cat-file -t <sha>          # 看对象类型：blob/tree/commit/tag
git cat-file -p <sha>          # 看对象内容
git ls-tree HEAD               # 看当前提交的树
git rev-parse HEAD             # 把引用解析成 sha
git count-objects -v           # 看对象数量和占用
```

引用：

```text
分支     .git/refs/heads/main，本质是一个指向 commit 的文件
标签     .git/refs/tags/v1.0.0
HEAD     指向当前分支，或直接指向某个 commit（detached）
packed-refs  引用多了以后打包存储
```

为什么 commit 不可变：

```text
commit 的 sha 由内容计算出来
改提交信息、改父提交、rebase 都会生成新对象、新 sha
所以“改写历史”不是修改原对象，而是创建一串新对象，再移动引用
```

为什么 Git 快：

```text
内容寻址，查对象是哈希查找
相同内容只存一份，多个 commit 可以共享同一个 blob
packfile 压缩 + delta 存储，减少磁盘和传输
日常操作大部分在本地，不需要网络
```

面试追问：

```text
Q：commit 里存了什么？
A：tree 哈希、父 commit、作者/提交者、时间、提交信息，不直接存文件内容。

Q：为什么 Git 适合分支？
A：分支只是一个指向 commit 的指针，创建/切换成本极低。

Q：Git 和 SVN 的区别？
A：Git 分布式、本地有完整历史、内容寻址、分支轻量；SVN 集中式、依赖服务器。
```

------
