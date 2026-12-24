> GitLab CI 是 GitLab 内置的持续集成/交付能力：用 `.gitlab-ci.yml` 描述流水线，由 Runner 执行 Job。
>
> 本文件：Pipeline/Stage/Job、常用关键字、rules、needs、缓存、制品、部署和排障。

------


```bash
第四部分简要展开：CI/CD 运维基础

核心目标：
让 Runner 能正常接活；
流水线卡住时知道去哪里看；
敏感信息不写死在 .gitlab-ci.yml 里。

一、核心组件与层级关系

.gitlab-ci.yml
  流水线定义文件，放在项目根目录。
  定义 stages、jobs、variables、tags、script 等。

Pipeline
  一次流水线运行实例。
  由 .gitlab-ci.yml 触发，包含多个 Stage。

Stage
  阶段，例如 build、test、deploy。
  同一 Stage 内的 Job 默认并行，Stage 之间按顺序执行。

Job
  最小执行单元，由 Runner 实际执行。
  每个 Job 对应一段 script。

Runner
  作业执行器，负责领取并执行 Job。
  没有可用 Runner，Pipeline 会一直 pending。

运维关注：
- 页面能打开不代表 CI 正常
- Pipeline pending 优先查 Runner 是否在线、标签是否匹配
- Job 失败优先看 Job 日志，不要只看流水线状态

二、Runner 执行器选择

shell 执行器
  特点：
  - 直接在 Runner 主机上执行命令
  - 配置简单，依赖主机环境
  - 隔离性差，容易污染主机

  适用：
  - 简单脚本
  - 内部测试环境
  - 对隔离要求不高的场景

docker 执行器
  特点：
  - 每个 Job 在容器中执行
  - 环境隔离好，一致性高
  - 需要 Runner 主机有 Docker 环境

  适用：
  - 需要稳定构建环境
  - 多项目共用 Runner
  - 希望减少主机环境污染

运维关注：
- shell 执行器要控制 Runner 主机权限
- docker 执行器要关注镜像拉取、磁盘占用和 Docker 服务状态

三、Runner 注册流程

1. 获取注册信息
   项目 Settings -> CI/CD -> Runners
   获取：
   - GitLab URL
   - Registration Token

2. 在 Runner 主机执行注册
   gitlab-runner register

   按提示填写：
   - GitLab URL
   - Registration Token
   - Runner 描述
   - Runner 标签 tags
   - 执行器类型 shell 或 docker

3. 注册后确认
   gitlab-runner status
   gitlab-runner list
   在项目 Runners 页面确认 Runner 在线且为绿色可用

运维关注：
- Token 不要泄露
- 标签要和 .gitlab-ci.yml 中的 tags 对应
- 注册后确认 Runner 状态，不要只看注册命令成功

四、Runner 日常管理

查看状态：
  gitlab-runner status

启停服务：
  gitlab-runner start
  gitlab-runner stop
  gitlab-runner restart

查看 Runner 列表：
  gitlab-runner list

查看日志：
  journalctl -u gitlab-runner -f
  或查看 Runner 日志文件，具体路径以安装方式为准

运维关注：
- Runner 服务是否运行
- Runner 是否在线
- Runner 标签是否匹配 Job
- Runner 主机磁盘、内存、Docker 是否正常

五、标签 Tags 的作用

作用：
  通过标签把特定 Job 路由到具备相应能力的 Runner。

示例：
  .gitlab-ci.yml 中 Job 写：
  tags:
    - docker
    - build

  则只有带 docker 和 build 标签的 Runner 能接这个 Job。

运维关注：
- Job 的 tags 必须和 Runner 标签匹配
- 无标签 Job 需要允许 Run untagged 的 Runner 承接
- Pipeline pending 时，先查标签匹配

六、CI/CD Variables

作用：
  把敏感信息注入流水线，避免写死在 .gitlab-ci.yml。

常见变量：
  SSH 私钥
  Registry 密码
  Registry 地址
  服务器 IP
  部署 Token

配置位置：
  项目 Settings -> CI/CD -> Variables
  或组级、实例级 Variables

运维关注：
- 敏感信息不要提交到仓库
- 变量注意 Protected 和 Masked 设置
- 变量丢失或无法解密时，Job 可能卡住或认证失败
- gitlab-secrets.json 丢失会影响 Variables 解密

七、Runner 不接 Job 的排查顺序

1. 看 Pipeline 状态
   是否 pending

2. 看项目 Runners 页面
   Runner 是否在线
   是否有可用 Runner
   标签是否匹配
   Run untagged 是否开启

3. 看 Runner 主机
   gitlab-runner status
   gitlab-runner list
   journalctl -u gitlab-runner -f

4. 看 Job 日志
   是否有拉取代码失败、认证失败、镜像拉取失败

5. 看 .gitlab-ci.yml
   tags 是否写错
   script 是否明显异常

一句话总结：
CI/CD 运维基础就是：
懂 Pipeline/Stage/Job 层级，
会选 shell 或 docker 执行器，
会注册和管理 Runner，
会看标签和 Variables，
Runner 不接活时按“在线状态 -> 标签 -> 服务 -> 日志”排查。
```

### 一、Pipeline / Stage / Job

```text
Pipeline  一次完整流水线（一次 push/MR/定时/手动触发）
Stage     阶段，默认 build → test → deploy
Job       阶段里的具体任务，由 Runner 执行
Runner    真正跑 Job 的进程/容器
```

常见 Pipeline 类型：

```text
branch pipeline         分支提交触发
merge request pipeline  MR 触发
scheduled pipeline      定时触发
manual pipeline         手动触发
parent-child            父流水线触发子流水线
multi-project           跨项目触发
```

### 二、最小可用 .gitlab-ci.yml

```yaml
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  image: alpine:3.20
  script:
    - echo "build"
    - mkdir -p dist && echo "artifact" > dist/out.txt
  artifacts:
    paths:
      - dist/

test-job:
  stage: test
  image: alpine:3.20
  needs: [build-job]
  script:
    - test -f dist/out.txt
    - echo "test"

deploy-job:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "deploy"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

### 三、常用关键字

```text
stages        定义阶段顺序
image         Job 运行镜像
services      额外服务容器，如 docker:dind、mysql
before_script 所有 Job 前执行
script        必填，Job 主命令
after_script  无论成功失败都执行
tags          选择 Runner
needs         DAG 依赖，跳过 stage 顺序
rules         条件执行
artifacts     产物，传给下游/供下载
cache         缓存，加速构建
variables     变量
extends       继承模板
include       引入其他 YAML/官方模板
parallel      并行
environment   环境记录
when          on_success/on_failure/always/manual/never
allow_failure 允许失败
retry         失败重试
timeout       超时
resource_group 串行化部署
```

### 四、rules 与 workflow

```yaml
# 只在 MR 或 main 分支跑
test:
  script: echo test
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "main"'
```

```yaml
# 手动触发，允许失败
lint:
  script: echo lint
  rules:
    - when: manual
      allow_failure: true
```

避免 MR 和分支重复跑两条流水线：

```yaml
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS'
      when: never
    - if: '$CI_COMMIT_BRANCH'
```

`rules` 从上到下匹配，命中即停；全部不命中，Job 不加入流水线。

### 五、needs：DAG 加速

```yaml
stages: [build, test, deploy]

build:
  stage: build
  script: echo build

test:
  stage: test
  needs: [build]
  script: echo test

deploy:
  stage: deploy
  needs: [test]
  script: echo deploy
```

```text
needs: []      立即开始，不等前面 stage
needs: [job]   只等指定 Job，形成 DAG
needs:project  跨项目依赖
```

### 六、artifacts 与 cache

```text
artifacts  构建产物：jar、dist、wheel、测试报告；可传给下游/下载
cache      依赖缓存：~/.m2、.npm、.cache/pip；加速，不保证存在
```

```yaml
build:
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 week
    reports:
      junit: reports/junit.xml
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - .npm
    policy: pull-push
```

`cache:key:files` 让 lock 文件变化时自动换缓存；`policy: pull` 只拉不推，适合下游 Job。

### 七、variables / extends / include

```yaml
variables:
  APP_ENV: staging

.default:
  image: alpine:3.20
  before_script:
    - echo "start"

build:
  extends: .default
  script:
    - echo "$APP_ENV"
```

```yaml
include:
  - local: ci/build.yml
  - template: Security/SAST.gitlab-ci.yml
```

```text
extends   继承一个模板 Job，适合复用 image/script/rules
include   引入外部 YAML，适合拆分流水线
!reference 引用其他位置的数组/变量，适合复用 script 片段
```

### 八、parallel 与 matrix

```yaml
test:
  parallel:
    matrix:
      - PYTHON: ["3.11", "3.12"]
        DJANGO: ["4.2", "5.0"]
  image: python:$PYTHON
  script:
    - pip install -r requirements.txt
    - pytest
```

`parallel: 3` 是同一 Job 跑 3 份；`parallel:matrix` 是按变量组合展开。

### 九、environment / manual / retry / timeout

```yaml
deploy:
  stage: deploy
  script:
    - ./deploy.sh
  environment:
    name: production
    url: https://app.example.com
  when: manual
  allow_failure: false
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
  timeout: 1h
  resource_group: production
```

`resource_group` 保证同一环境同时只有一个部署 Job，避免并发发布。

### 十、Runner 与执行环境

```text
executor   shell / docker / kubernetes
tags       Job 的 tags 决定由哪个 Runner 接
protected  只跑保护分支/Tag 的 Job
concurrent Runner 同时跑多少 Job
```

Job 一直 pending：

```text
没有在线 Runner
tags 不匹配
Runner 是 protected，分支不是 protected
Runner paused/locked
并发数已满
```

```bash
glab ci status
glab ci list --status=failed
glab ci trace build
glab ci retry build
```

### 十一、Docker build/push

```yaml
docker-build:
  stage: build
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

生产建议：

```text
tag 用 git sha 或语义化版本，不用 latest
构建一次，多环境部署同一镜像
推送前做镜像扫描
```

### 十二、部署与回滚

```yaml
deploy:
  stage: deploy
  image: bitnami/kubectl:1.30
  script:
    - kubectl set image deployment/app app="$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" -n prod
    - kubectl rollout status deployment/app -n prod
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

`KUBECONFIG` 用 File 类型 CI Variable 注入，不要把 kubeconfig 提交到仓库。

回滚：

```bash
kubectl rollout undo deployment/app -n prod
# 或 git revert 更新镜像 tag 的提交，让 ArgoCD 同步回旧版本
```

### 十三、CI Lint 与排障

```text
Build → Pipeline editor → Validate  校验 .gitlab-ci.yml
```

常见问题：

| 现象 | 先查 |
|---|---|
| YAML 报错 | CI Lint、缩进、冒号 |
| Job 不出现 | rules 是否全部不命中、workflow 是否过滤 |
| Job pending | Runner 在线、tags、protected、并发 |
| 镜像拉取失败 | 镜像名、Registry 认证、网络 |
| script 失败 | Job 日志、退出码、环境变量 |
| artifacts 缺失 | paths、expire_in、needs |
| cache 不命中 | key/files、paths、policy |
| 变量为空 | protected/masked、environment scope、变量级别 |
| 部署失败 | KUBECONFIG、RBAC、镜像、资源 |

排查顺序：

```text
1. CI Lint 看语法
2. 看 Pipeline 图，确认 Job 是否被 rules 过滤
3. 看 Job 日志和退出码
4. 看 Runner 状态和 tags
5. 看变量、Registry、K8s 权限
```

### 十四、面试速答

```text
Q：Pipeline、Stage、Job 的关系？
A：Pipeline 是一次流水线，Stage 是阶段，Job 是阶段里的任务，由 Runner 执行。

Q：rules 和 only/except 的区别？
A：rules 是现在的主流，支持 if/changes/exists/when，可组合；only/except 是旧写法。

Q：needs 有什么用？
A：做 DAG，Job 只等指定依赖，不必等整个 stage，能加速流水线。

Q：artifacts 和 cache 的区别？
A：artifacts 是产物，传给下游/下载；cache 是依赖缓存，加速但不保证存在。

Q：extends 和 include 的区别？
A：extends 继承模板 Job；include 引入外部 YAML 文件/官方模板。

Q：Job 一直 pending 怎么查？
A：Runner 是否在线、tags 是否匹配、是否 protected、并发是否已满。

Q：protected variable 是什么？
A：只在保护分支/Tag 的流水线里可用，防止生产密钥被普通分支拿到。

Q：Docker build/push 怎么写？
A：docker:dind 服务 + docker login + build + push，tag 用 commit sha。

Q：部署失败怎么回滚？
A：kubectl rollout undo，或 git revert 镜像 tag 提交让 ArgoCD 回滚。
```

------

> 备注：先写对 stages/script/rules，再谈 cache/needs/parallel；排障从 CI Lint 和 Job 日志开始。
