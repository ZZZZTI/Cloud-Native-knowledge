> Git 实战：三个最常被问到的现场问题 —— 密钥泄露、线上回滚、合并冲突。
> 覆盖：历史重写、密钥轮换、revert 与 reset 的取舍、merge/rebase 冲突处理。

------

### 场景 1：误把密钥提交上去了

#### 现象

```text
git log 一看，3 个提交前把 .env 提上去了，里面有数据库密码和云厂商 AK/SK。
更糟的是已经 push 到远端了，同事都拉过。
```

#### 第一步不是删文件

```text
⚠️ git rm --cached .env && git commit 只能让「新提交里没有它」
   历史里那个提交还完整保留着，任何人 git show <sha> 都能看到密码原文。
   而且只要有人 clone 过，本地就有一份副本，你清不干净别人的机器。
```

```text
正确的第一反应：立刻轮换密钥
    1. 数据库密码改掉
    2. AK/SK 禁用旧的、发新的
    3. 检查审计日志：这段时间有没有异常调用

理由
    你不知道在这几分钟/几小时里，有没有人已经拉走了代码。
    先假设「已泄露」，把损失控制住，再去清历史。
    顺序反了的话，清完历史密码还是那个密码，等于白干。
```

#### 第二步：判断要走哪条处理路径

```text
情况 A  还没 push，只在自己本地
    → 最简单的路：改写本地历史就行，不用惊动任何人

情况 B  刚 push，团队小，大家都知道这件事
    → git filter-repo 清历史 + force push + 通知所有人重新拉

情况 C  已经 push 很久，很多人 clone 过
    → 清历史意义有限（别人的副本清不掉）
    → 重点转为：轮换密钥 + 加检测 + 以后不再犯
    → 历史可以清，但不要指望「清了就安全了」
```

**情况 A：还没 push**

```Shell
# 如果就是要删掉最后 1 个提交（里面含密钥）
git reset --soft HEAD~1
git restore --staged .env          # 从暂存区拿掉
git commit -m "feat: xxx"          # 重新提交（不含 .env）

# 如果是 3 个提交前提交的，用交互式 rebase 改历史
git rebase -i HEAD~4
# 把那一条从 pick 改成 edit，然后：
git rm --cached .env
git commit --amend --no-edit
git rebase --continue
```

**情况 B：已经 push，用 filter-repo 清历史**

```Shell
# 安装（filter-repo 不在 git 自带里）
pip install git-filter-repo

# 建议先备份一份，改历史是不可逆的
git clone --mirror <repo-url> repo-backup.git

# 从所有历史里彻底删除这个文件
git filter-repo --path .env --invert-paths

# 删掉所有超过 100MB 的 blob（大文件同理）
git filter-repo --strip-blobs-bigger-than 100M

# 删除某个目录
git filter-repo --path secrets/ --invert-paths
```

```text
⚠️ filter-repo 会自动移除 remote
    它怕你误推到远端。清完之后要重新加：
    git remote add origin <repo-url>

⚠️ 所有 commit 的 sha 都变了
    相当于整个仓库重写了一遍，所有人的本地副本都对不上。
```

```Shell
# 重新加远端并强制推送
git remote add origin <repo-url>
git push --force --all
git push --force --tags

# 通知所有人：不要 pull，直接重新 clone
# 或者他们本地执行：
git fetch origin
git reset --hard origin/main
```

**替代方案：BFG（更简单，但功能少）**

```Shell
# 只适合「删文件 / 删大文件」这类简单场景
java -jar bfg.jar --delete-files .env repo.git
java -jar bfg.jar --strip-blobs-bigger-than 100M repo.git
cd repo.git && git reflog expire --expire=now --all && git gc --prune=now --aggressive
```

#### 第三步：防止再犯

```Shell
# 1. 加 .gitignore（必须放在仓库根目录，且本身要提交）
echo ".env" >> .gitignore
echo "*.pem" >> .gitignore
echo "*.key" >> .gitignore

# 2. pre-commit 钩子扫描
pip install pre-commit
```

```yaml
# .pre-commit-config.yaml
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

```Shell
# 3. 仓库层面开启 secret scanning（GitHub / GitLab 都支持）
# GitHub: Settings → Code security → Secret scanning
# GitLab: Settings → Security & Compliance → Secret Detection

# 4. 提交前自己先看一眼改了什么
git diff --staged
```

#### 验证

```Shell
# 确认历史里真的没有了
git log --all --oneline -S "AKIDxxxxx"        # 搜密码原文，应该没有输出
git log --all -- .env                          # 应该没有输出
git rev-list --all --objects | grep .env       # 应该没有输出

# 确认文件还在本地（只是不在版本控制里）
ls -l .env
git status                                     # 应该显示 untracked
```

#### 坑

```text
⚠️ 先删文件、后想轮换密钥
    中间那段时间密码一直是有效的。顺序必须是「先止血，再清理」。

⚠️ 只清了 main 分支
    feature 分支、tag、其他远程分支里可能还有。用 --all 检查。

⚠️ force push 之后同事直接 pull
    会产生一堆重复提交和冲突。正确做法是让所有人重新 clone。

⚠️ fork 出去的仓库还有副本
    开源项目的 fork 无法清理，这也是「必须轮换密钥」的另一个理由。

⚠️ 以为清了历史就万事大吉
    如果密钥已经被人拿到，清历史只是「让后来的人看不到」，
    不代表没泄露过。审计日志要看。
```

------

### 场景 2：线上出问题，回滚到上一个版本

#### 现象

```text
v1.3.0 刚发布 20 分钟，错误率从 0.1% 涨到 8%。
需要尽快回到 v1.2.0。
```

#### 先想清楚：回滚到哪一层

```text
层级            手段                         耗时      适用
────────────────────────────────────────────────────────────────
流量层          切回旧版本的 Deployment/Pod    秒级      最常见
镜像层          把镜像 tag 改回上一个          分钟级    需要重新部署
代码层          revert 提交后走正常发布流程    分钟级    需要修复代码本身
强制回退        reset + force push            分钟级    ✗ 不要用
```

```text
⚠️ 优先级：先止损，再治本
    第一步永远是「让用户能用」——切流量或改镜像 tag。
    revert 代码可以慢慢来，不要在上线故障时先折腾 git。
```

#### 方式一：应用层回滚（最快）

```Shell
# Kubernetes
kubectl rollout undo deploy/app -n prod
kubectl rollout undo deploy/app -n prod --to-revision=3
kubectl rollout history deploy/app -n prod        # 先看有哪些版本

# ArgoCD
argocd app history <app-name>
argocd app rollback <app-name> <history-id>

# 或者 GitOps 思路：git revert 那个改镜像的提交，让 ArgoCD 自动同步
git revert <更新镜像tag的commit>
git push
```

#### 方式二：revert 代码提交（最规范）

```Shell
# 撤销一个普通提交（生成一个反向的新提交）
git revert <sha>

# 撤销最近 3 个提交（-n 表示不自动提交，可以合并成一个 revert）
git revert -n HEAD~3..HEAD
git commit -m "revert: 回滚 v1.3.0"

# 推送
git push
```

```text
为什么用 revert 不用 reset
    reset 是「把提交抹掉」，远端已经有的提交抹不掉，
    只能 force push，而 force push 会破坏别人的历史。
    revert 是「生成一个相反操作的新提交」，历史完整、可追溯，能正常 push。
```

#### 撤销一个 merge commit（容易踩坑）

```text
如果 v1.3.0 是「把 feature 分支合并进 main」产生的 merge commit，
revert 时必须用 -m 指定保留哪一边：

    git revert -m 1 <merge-sha>

-m 1  保留第 1 个父提交（合并进去的那个分支，通常是 main）
-m 2  保留第 2 个父提交（被合并进来的 feature 分支）

⚠️ 写错 -m 的后果
    整个 main 会被覆盖成 feature 分支的内容 —— 灾难。
    执行前先用 git show <merge-sha> 确认两个 parent 分别是什么。
```

```Shell
# 先看清楚这个 merge commit 的两个父
git show --format="%P" -s <merge-sha>
# 输出两个 sha，第一个是 main 侧的，第二个是 feature 侧的

# 确认无误后再 revert
git revert -m 1 <merge-sha>
```

```text
⚠️ revert 一个 merge 之后，这个 feature 分支以后再合并会「合不进来」
    因为 git 认为那次改动已经被处理过了。
    如果之后要把这个功能重新上线，需要先 revert 那个 revert：
        git revert <revert的那个sha>
```

#### 方式三：reset（只在本地、只在没 push 时用）

```Shell
# 本地刚提交但还没 push
git reset --hard HEAD~1

# ⚠️ 已经 push 的千万不要这么干
#    你要 force push 才能推上去，等于把别人的历史也改了
```

#### 回滚之后还要做什么

```text
1. 保留现场
   把出问题的镜像 tag、日志、监控截图存档，别急着删。

2. 开一个 issue / 故障单
   记录：什么时间、什么版本、什么现象、影响了多少用户。

3. 定位根因
   不是「回滚完就完事」，要搞清楚 v1.3.0 到底改坏了什么。

4. 修复后重新发布
   修复提交建议写成 fix: xxx，并在 MR 里关联故障单。

5. 补测试
   这次的 bug 为什么测试没抓到？补一个能复现的用例。
```

#### 验证

```Shell
# 确认线上跑的是旧版本
kubectl get deploy app -n prod -o jsonpath='{.spec.template.spec.containers[0].image}'
# 或者看 ArgoCD 的同步状态和 commit sha

# 确认指标恢复
# 错误率回到 0.1% 附近，延迟回到基线
```

#### 坑

```text
⚠️ 只回滚了代码，没回滚数据
    新版本可能写了新格式的数据，旧版本读不了。
    回滚前要确认：schema 有没有变、有没有脏数据。

⚠️ 数据库迁移不可逆
    如果 v1.3.0 里有个 DROP COLUMN，回滚应用也救不回来。
    这就是为什么要用 expand-contract（先加列、再删列，分三次发布）。

⚠️ 回滚后没通知相关人
    DBA、产品、客服都不知道发生了什么，用户投诉还在继续。

⚠️ 用 reset + force push 回滚
    公共分支上这么干，所有人的本地仓库都对不上，
    而且丢失了「曾经发布过 v1.3.0」这个事实，复盘时说不清。
```

------

### 场景 3：解决合并冲突

#### 现象

```text
feature/user-login 分支开了一周，落后 main 20 个提交。
开 MR 的时候提示冲突，改的是同一个 auth/middleware.go。
```

#### 先选路线：merge 还是 rebase

```text
路线                  命令                        结果                 适合
──────────────────────────────────────────────────────────────────────────
把 main 合进 feature   git merge main              feature 上多一个     多人共用的 feature 分支
                                                    merge commit
把 feature 变基到 main git rebase main            feature 历史线性       自己的分支、还没人基于它工作

⚠️ 判断标准：这个 feature 分支还有别人在推代码吗？
    有 → 用 merge（rebase 会改写别人依赖的提交）
    没有 → 用 rebase（历史干净，MR 里只有你自己的提交）
```

#### 路线 A：merge main 进 feature

```Shell
git switch feature/user-login
git fetch origin
git merge origin/main
```

```text
冲突时 Git 会输出：
    Auto-merging auth/middleware.go
    CONFLICT (content): Merge conflict in auth/middleware.go
    Automatic merge failed; fix conflicts and then commit the result.
```

```Shell
git status                      # 看哪些文件冲突（both modified）
```

```text
打开 auth/middleware.go，会看到：

    <<<<<<< HEAD
    // 你分支上的代码
    token := c.GetHeader("Authorization")
    =======
    // main 上的代码
    token := c.Request.Header.Get("Authorization")
    >>>>>>> origin/main

要做的是：
    1. 删掉 <<<<<<< / ======= / >>>>>>> 三行标记
    2. 保留正确的代码（可能只留一边，也可能两边都要合并）
    3. 保存文件
```

```Shell
# 逐个标记为已解决
git add auth/middleware.go

# 全部解决完，提交（Git 会预填一个 merge 信息）
git commit
```

```Shell
# 想放弃这次合并，回到合并前
git merge --abort
```

#### 路线 B：rebase feature 到 main

```Shell
git switch feature/user-login
git fetch origin
git rebase origin/main
```

```text
冲突时 Git 会输出：
    CONFLICT (content): Merge conflict in auth/middleware.go
    error: could not apply 3f2a1b9... feat: 增加 token 校验
    Resolving manually...

注意最后那行：它告诉你正在重放哪个提交。
```

```Shell
# 解决冲突（和 merge 一样，删标记、留正确代码）
git add auth/middleware.go
git rebase --continue

# 可能下一个提交又冲突，重复上面的步骤
# rebase 是「逐个提交重放」，同一个冲突可能出现多次
```

```Shell
# 中途放弃，回到 rebase 之前
git rebase --abort

# 跳过这个提交（确定它的改动不要了）
git rebase --skip

# 查看 rebase 前 feature 的样子（万一搞砸了）
git reflog
git reset --hard feature/user-login@{1}
```

#### 让 Git 记住你的解决方式

```Shell
# 开启 rerere（reuse recorded resolution）
git config --global rerere.enabled true
```

```text
作用
    Git 会记录「这个冲突我是怎么解决的」，
    下次遇到一模一样的冲突自动套用。

特别适合
    · rebase 时同一个冲突反复出现
    · 长期分支反复合并
    · 反复 rebase 一个分支（比如 MR 改了好几轮）
```

#### 冲突解决完必须做的事

```Shell
# 1. 跑测试（最重要）
go test ./...
# 手工合并最容易出「语法没错但逻辑错了」的问题

# 2. 看看最终 diff 是否符合预期
git diff origin/main...HEAD -- auth/middleware.go

# 3. 确认没有残留的冲突标记
grep -rn "<<<<<<<\|=======\|>>>>>>>" --include="*.go" .
```

```text
⚠️ 冲突标记残留是最常见的低级错误
    代码能编译过（因为在注释里或者恰好合法），但逻辑是坏的。
    提交前 grep 一遍，或者装 pre-commit 钩子自动检查。
```

#### 验证

```Shell
# merge 路线：确认功能分支和 main 的差异只剩你自己的改动
git log --oneline origin/main..HEAD

# rebase 路线：确认历史是线性的，且基于最新 main
git log --oneline --graph -10

# 确认没有漏掉 main 上的改动
git diff origin/main --stat
```

#### 坑

```text
⚠️ 图省事直接用「我的版本」覆盖
    git checkout --ours <file> 全接受自己的，等于把 main 上的改动静默丢掉。
    别人修了 bug，你合并时把它删了，上线就复现。

⚠️ 解决完不跑测试
    手工合并后的代码「能跑」不等于「对」。
    尤其是有多处冲突时，很容易把两边的逻辑混在一起。

⚠️ rebase 后没检查就 force push
    rebase 会改写 sha，force push 前先 git log 确认历史没问题。

⚠️ 在公共 feature 分支上 rebase
    别人基于这个分支工作时，rebase 会让他们的提交全部对不上。
    公共分支只能用 merge。

⚠️ 冲突时删掉了别人的整个文件
    文件级冲突（delete/modify）时选了「删除」，
    实际上对方刚加的重要代码就没了。看清楚再决定。
```

------
