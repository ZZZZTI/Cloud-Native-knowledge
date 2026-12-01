> Git 命令手册：基础操作、分支撤销、冲突处理、查历史和 CI 常用命令。
>
> 目标：初级云运维能独立完成日常提交、分支、合并、回滚和排障。

------

### 一、基础操作

#### 1.1 初始化与配置

```bash
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"

# 初始化本地仓库
git init -b main
git remote add origin git@github.com:user/repo.git

# 首次提交
git add .
git commit -m "Initial commit"
git push -u origin main
```

常用配置：

```bash
git config --global --list
git config --local --list
git config --global core.editor vim
git config --global pull.rebase true       # pull 默认 rebase，避免无意义 merge
```

SSH：

```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```

#### 1.2 状态、日志、差异

```bash
git status                         # 工作区/暂存区状态
git log --oneline --graph --all    # 图形化历史
git log -5 --oneline
git remote -v

git diff                           # 工作区 vs 暂存区
git diff --staged                  # 暂存区 vs 最新提交
git diff HEAD                      # 工作区 vs 最新提交
git diff main..feature             # 两个分支差异
git diff --stat                    # 只看改了哪些文件
```

#### 1.3 提交与远程

```bash
git add file.txt
git add .
git add -p                         # 交互式选择要提交的片段

git commit -m "feat: xxx"
git commit -am "fix: xxx"          # 已跟踪文件，省略 add
git commit --amend                 # 改最后一次提交信息/补文件

git fetch origin                   # 只拉取，不合并
git pull                           # fetch + merge/rebase
git pull --rebase
git push
git push -u origin main
```

#### 1.4 分支与撤销

```bash
git branch                         # 本地分支
git branch -a                      # 本地 + 远程
git switch -c feature/login        # 新建并切换
git switch main
git merge feature/login
git branch -d feature/login
git push origin --delete feature/login

# 撤销工作区修改
git restore file.txt
# 取消暂存
git restore --staged file.txt
# 旧写法
git checkout -- file.txt
git reset HEAD file.txt
```

stash：

```bash
git stash
git stash list
git stash pop
git stash apply
git stash drop stash@{0}
```

#### 1.5 .gitignore

```gitignore
target/
*.class
*.jar
.idea/
.DS_Store
.env
*.key
*.pem
data/
```

规则：

```text
已提交的文件再加 .gitignore 不生效，要先 git rm --cached
.gitignore 本身要提交
```

------

### 二、进阶操作

#### 2.1 冲突解决

```text
<<<<<<< HEAD
当前分支代码
=======
对方分支代码
>>>>>>> feature/xxx
```

处理：

```bash
git status                         # 看 both modified
# 编辑文件，删掉三行标记，保留正确内容
git add <file>
git merge --continue               # merge 冲突
git rebase --continue              # rebase 冲突
```

放弃：

```bash
git merge --abort
git rebase --abort
```

解决完必须：

```bash
# 跑测试、看 diff、检查冲突标记
grep -rn "<<<<<<<\|=======\|>>>>>>>" .
```

#### 2.2 cherry-pick

把一个提交搬到当前分支：

```bash
git switch release/1.2
git cherry-pick <sha>

git cherry-pick <sha1> <sha2>      # 多个
git cherry-pick -n <sha>           # 只改工作区，不提交
git cherry-pick --continue / --abort / --skip
```

注意：cherry-pick 会生成新 commit，sha 变化，以后合并可能重复冲突。

#### 2.3 reflog：误操作后悔药

```bash
git reflog
git reset --hard HEAD~3             # 退多了
git reflog                          # 找之前的 sha
git reset --hard <sha>              # 恢复
```

reflog 只在本地，默认保留 90 天；别人的仓库帮不了你。

#### 2.4 reset 三种模式

```bash
git reset --soft HEAD~1     # 只退 commit，改动在暂存区
git reset --mixed HEAD~1    # 退 commit + 暂存区，改动在工作区（默认）
git reset --hard HEAD~1     # 三个区全退，改动丢失（危险）
```

```text
soft   只动 HEAD
mixed  动 HEAD + 暂存区
hard   动 HEAD + 暂存区 + 工作区
```

#### 2.5 revert

```bash
git revert <sha>            # 生成一个反向提交，安全
git revert -n HEAD~3..HEAD  # 撤销最近 3 个，不自动提交
git commit -m "revert: 回滚 v1.3.0"

git revert -m 1 <merge-sha> # 撤销 merge，保留第 1 个父（通常是 main）
```

已经 push 的提交用 `revert`，不要用 `reset + force push`。

#### 2.6 tag

```bash
git tag -a v1.2.0 -m "release 1.2.0"
git tag -l 'v1.*'
git show v1.2.0
git push origin v1.2.0
git push origin --tags

git tag -d v1.2.0
git push origin :refs/tags/v1.2.0
```

tag 固定指向某个 commit；branch 会移动。不要用 tag 表示“最新版”。

------

### 三、查历史与排障

#### 3.1 git log 查询

```bash
# 搜代码内容：谁在哪个提交引入了这段代码
git log -S "func Login" --oneline
git log -G "timeout=[0-9]+" --oneline

# 搜提交信息
git log --grep="fix" --oneline
git log --grep="JIRA-123" --all

# 按人/时间
git log --author="zhangsan"
git log --since="2 weeks ago" --oneline

# 文件历史
git log -p -- path/to/file
git log --follow -- path/new.txt    # 跨重命名
git log --stat
```

看历史版本文件：

```bash
git show v1.0.0:path/to/file
git show <sha>:path/to/file
```

#### 3.2 git blame

```bash
git blame file.txt
git blame -L 10,20 file.txt
git blame -w file.txt               # 忽略空白改动
```

blame 只告诉你“谁改的”，要知道“为什么”还得看 `git show <sha>` 和关联 issue。

------

### 四、CI 常用 Git 命令

```bash
# 浅克隆：CI 只要最新代码
git clone --depth 1 <url>
git clone --depth 1 --branch v1.2.0 <url>
git fetch --depth 1 origin main

# 版本号 / 镜像 tag
git describe --tags --always
git describe --tags --always --dirty
git rev-parse --short HEAD
git rev-parse HEAD
git rev-parse --abbrev-ref HEAD

# 判断 commit 是否已在当前分支
git merge-base --is-ancestor <sha> HEAD && echo "已包含"

# monorepo：只看某个目录的改动
git diff --name-only HEAD~1 HEAD -- services/user
```

浅克隆会让 `git describe`、`git log`、`git blame` 历史不全；需要版本号时用 `--depth 50` 或 `fetch --unshallow`。

------

### 五、日常工作流

#### 5.1 新功能开发

```bash
git switch main
git pull --rebase
git switch -c feature/login

# 开发、提交
git add .
git commit -m "feat(login): 支持扫码登录"
git push -u origin feature/login
```

然后在平台上开 MR/PR，等评审和流水线通过后合并。

#### 5.2 同步主干

```bash
git fetch origin

# 自己的分支：rebase，历史干净
git rebase origin/main

# 多人共用的分支：merge，不改写别人的提交
git merge origin/main
```

#### 5.3 发布

```bash
git switch main
git pull --rebase
git tag -a v1.2.0 -m "release 1.2.0"
git push origin v1.2.0
```

#### 5.4 撤销决策表

| 场景 | 用什么 |
|---|---|
| 工作区改错了，没 add | `git restore <file>` |
| 已 add，没 commit | `git restore --staged <file>` |
| 刚 commit，没 push | `git reset --soft HEAD~1` 或 `--mixed` |
| 已经 push | `git revert <sha>` |
| 合并到一半想放弃 | `git merge --abort` / `git rebase --abort` |
| reset --hard 丢改动 | `git reflog` 找 sha，再 reset 回去 |
| 公共分支被 force push | 保护分支 + reflog/备份恢复 |

------

### 六、常见操作速查

```bash
# 改最后一次提交
git commit --amend

# 撤销本地未 push 的提交，保留改动
git reset --soft HEAD~1

# 撤销已 push 的提交
git revert <sha>

# 丢弃工作区修改
git restore <file>

# 取消暂存
git restore --staged <file>

# 恢复误删的分支
git reflog
git switch -c recovered <sha>

# 重命名分支
git branch -m old-name new-name

# 删除远程分支
git push origin --delete feature/xxx

# 同步 fork 的上游
git remote add upstream <upstream-url>
git fetch upstream
git rebase upstream/main

# 看某个文件的历史
git log -p -- path/to/file

# 看某行是谁写的
git blame -L 10,20 file.txt

# 找包含某字符串的提交
git log -S "keyword" --oneline

# 只提交部分改动
git add -p

# 临时保存当前改动
git stash

# 清理未跟踪文件，先看再删
git clean -nd
git clean -fd

# 查看远程地址
git remote -v
```

------

### 七、常用配置与别名

```bash
# 配置级别
git config --system --list
git config --global --list
git config --local --list

# 常用
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global fetch.prune true
git config --global core.editor vim
git config --global color.ui auto

# 换行符：Linux/macOS 用 input，Windows 用 true
git config --global core.autocrlf input

# 长路径（Windows）
git config --global core.longpaths true
```

常用别名：

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --all"
```

CI 里常见 `dubious ownership`：

```bash
git config --global --add safe.directory /workspace/repo
```

URL 替换（把 ssh 换成 https 或反之）：

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

------

### 八、常见错误与处理

```text
fatal: not a git repository
    ？不在仓库目录，或 .git 被删；cd 到仓库根目录

Permission denied (publickey)
    SSH key 没配、没加到平台、Host 别名不对；ssh -T 测试

failed to push some refs / non-fast-forward
    远端有新提交；先 git pull --rebase，再 push

divergent branches
    pull 策略不明确；git config pull.rebase true 或 pull.ff only

detected dubious ownership
    CI 容器里 UID 不一致；git config --global --add safe.directory <path>

refusing to merge unrelated histories
    两个仓库历史无关；确认后 git merge --allow-unrelated-histories

Your local changes would be overwritten
    先 commit 或 stash，再 merge/pull

index.lock exists
    另一个 git 进程在跑，或异常退出；确认后删 .git/index.lock
```

------

### 九、常见事故速查

```text
提交了密钥          先轮换密钥，再 filter-repo 清历史，通知重新 clone
force push 覆盖     保护分支禁止 force push；已覆盖用 reflog 找
reset --hard 丢改动   git reflog 找 sha，再 reset --hard 回去
合并冲突解决错       跑测试、grep 冲突标记、看最终 diff
rebase 后推不上去    自己的分支才能 force push；公共分支不要 rebase
```

------

### 十、面试速答

```text
Q：reset --soft/--mixed/--hard 区别？
A：soft 只退 commit；mixed 再退暂存区；hard 连工作区一起退。

Q：revert 和 reset 区别？
A：reset 改写历史，适合本地未 push；revert 生成反向提交，适合已 push。

Q：merge 和 rebase 区别？
A：merge 保留分叉和合并节点；rebase 线性历史但改写 commit sha，不能用于公共分支。

Q：cherry-pick 的坑？
A：生成新 commit，sha 变化，以后合并可能再次冲突。

Q：git pull 和 fetch 区别？
A：fetch 只更新本地远程跟踪分支；pull = fetch + merge/rebase。

Q：怎么找回 reset --hard 丢的提交？
A：git reflog 找 sha，再 git reset --hard <sha>。

Q：CI 里为什么用浅克隆？
A：省时间和带宽；需要历史时再加深或 unshallow。
```

------

> 备注：日常 90% 的操作集中在 add/commit/branch/merge/rebase/reset/revert/push；先把这些练熟，再看 log 查询和事故处理。
