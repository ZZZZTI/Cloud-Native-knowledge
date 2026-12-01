> Jenkins 是一个开源的持续集成与持续交付（CI/CD）自动化服务器，通过插件和流水线（Pipeline）实现代码构建、测试和部署的自动化。
>

------

### 配置文件

```
.jenkins/   JENKINS_HOME 目录
jobs/       所有 Job 的配置与构建记录
workspace/  构建工作目录
plugins/    已安装插件
secrets/    初始密码等敏感信息
logs/       日志
config.xml  全局配置
```

### item

```Shell
# 简单任务
Freestyle Project（自由风格项目）
这是最经典、最常用的类型，适合大多数简单到中等复杂度的构建任务。
特点是通过 Web UI 配置，几乎不用写代码。
可配置的内容包括：源码管理（Git、SVN 等）、构建触发器（定时、SCM 变更、Webhook 等）、构建步骤（执行 Shell、Windows 批处理、调用 Maven 或 Gradle 等）、构建后操作（归档产物、发邮件、触发下游任务）。
适用场景是常规编译、打包、部署、定时任务。

# 需要版本化、复杂流程
Pipeline（流水线）
用代码（Groovy DSL）定义整个构建流程，是现代 Jenkins 的主流推荐方式。
分为两种写法。Declarative Pipeline 是结构化语法，用 pipeline { } 包裹，易读易维护，推荐新手使用。Scripted Pipeline 是更灵活的 Groovy 脚本，用 node { } 包裹，适合复杂逻辑。
特点是流程即代码，可以纳入版本控制，也就是 Jenkinsfile。
优势是支持阶段（stage）、并行、条件判断、错误处理、共享库。
适用场景是 CI/CD 全流程、多阶段构建、复杂编排。

# 多分支开发
Multibranch Pipeline（多分支流水线）
自动为代码仓库中的每个分支或 PR 创建一条流水线。
特点是扫描仓库，发现含 Jenkinsfile 的分支就自动建 Job。
优势是分支增删自动同步，适合 Git Flow 或 PR 流程。
适用场景是多分支并行开发、Pull Request 构建。

# 整个组织统一管理
Organization Folder（组织文件夹）
这是多分支流水线的升级版，扫描整个 GitHub、GitLab 组织或 Bitbucket 团队。
特点是自动发现组织下所有仓库，为每个仓库再创建多分支流水线。
适用场景是统一管理一个团队或组织的所有项目。

# 大量 Job 需要分类
Folder（文件夹）
它不是构建任务，而是用来组织归类其他 Item 的容器。
特点是支持嵌套，可以做权限隔离
适用场景是按团队、项目、环境分组管理大量 Job。
```

### Pipeline：groovy语法

```groovy
pipeline {
    // 指定流水线运行的代理节点，可以是 any、none 或具体标签
    agent any
    // 环境变量，可在所有阶段中使用
    environment {
        APP_NAME = 'my-app'
        BUILD_TOOL = 'maven'
    }
    // 构建参数，运行时由用户输入
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: '要构建的分支')
        choice(name: 'ENV', choices: ['dev', 'test', 'prod'], description: '部署环境')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: '是否运行测试')
    }
    // 流水线触发器，例如定时或轮询
    triggers {
        cron('H 2 * * *') // 每天凌晨2点触发
    }
    // 全局选项
    options {
        timestamps()           // 日志添加时间戳
        buildDiscarder(logRotator(numToKeepStr: '10')) // 保留最近10次构建
        timeout(time: 1, unit: 'HOURS') // 超时时间
        disableConcurrentBuilds() // 禁止并发构建
    }
    // 工具自动安装，比如 Maven、JDK
    tools {
        maven 'M3'
        jdk 'JDK11'
    }
    stages {
        // 阶段1：拉取代码
        stage('Checkout') {
            steps {
                script {
                    echo "正在拉取分支: ${params.BRANCH}"
                }
                git branch: "${params.BRANCH}", url: 'https://github.com/example/repo.git'
            }
        }
        // 阶段2：构建
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
            post {
                success {
                    echo '构建成功'
                }
                failure {
                    echo '构建失败'
                }
            }
        }
        // 阶段3：测试（根据参数决定是否运行）
        stage('Test') {
            when {
                expression { params.RUN_TESTS == true }
            }
            steps {
                sh 'mvn test'
            }
        }
        // 阶段4：并行部署到不同环境
        stage('Deploy') {
            parallel {
                stage('Deploy to Dev') {
                    when {
                        expression { params.ENV == 'dev' }
                    }
                    steps {
                        echo '部署到开发环境'
                        sh './deploy.sh dev'
                    }
                }
                stage('Deploy to Test') {
                    when {
                        expression { params.ENV == 'test' }
                    }
                    steps {
                        echo '部署到测试环境'
                        sh './deploy.sh test'
                    }
                }
                stage('Deploy to Prod') {
                    when {
                        expression { params.ENV == 'prod' }
                    }
                    steps {
                        // 生产环境需要手动确认
                        input message: '确认部署到生产环境？', ok: '确认'
                        echo '部署到生产环境'
                        sh './deploy.sh prod'
                    }
                }
            }
        }
    }
    // 后置处理，无论成功失败都会执行
    post {
        always {
            echo '流水线执行完毕'
            junit 'target/surefire-reports/*.xml' // 收集测试报告
            archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
        }
        success {
            echo '流水线成功完成'
            // 可发送通知，如邮件、Slack等
        }
        failure {
            echo '流水线失败'
        }
        unstable {
            echo '流水线不稳定'
        }
        cleanup {
            echo '工作空间已清理'
        }
    }
}
```

### 声明式 vs 脚本式

```text
两种写法
    声明式 Declarative     pipeline { agent / stages { stage { steps } } }
    脚本式 Scripted        node { stage('x') { ... } }（纯 Groovy）

维度            声明式                      脚本式
──────────────────────────────────────────────────────────
结构            固定骨架，必须按块写         自由，任意 Groovy
表达力          受限，但能嵌 script {}       完全自由
上手            简单，语法有校验             要懂 Groovy
错误处理        post + catchError            直接 try-catch-finally
适用            95% 的场景                   动态生成 stage、复杂循环
```

```groovy
// 声明式：结构固定，不能随便写 for 循环生成 stage（要放 script 块里）
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                script {
                    // 这里可以写任意 Groovy
                    ['a', 'b'].each { svc ->
                        sh "./build.sh ${svc}"
                    }
                }
            }
        }
    }
}
```

```groovy
// 脚本式：整个文件就是 Groovy，常见于老项目
node('linux') {
    stage('Checkout') {
        checkout scm
    }
    stage('Build') {
        try {
            sh './build.sh'
        } catch (e) {
            currentBuild.result = 'FAILURE'
            throw e
        } finally {
            junit '**/reports/*.xml'
        }
    }
}
```

```text
⚠️ 两个常见误区
    1.「声明式表达力不够」
       错的。任何时候都能用 script {} 嵌入 Groovy，只是要不要的问题。
    2.「脚本式更灵活所以更好」
       错的。大部分流水线不需要那个灵活度，声明式能少写一半代码。

怎么选
    新项目一律用声明式。
    只有「必须动态生成 stage」或「大量老代码复用」时才脚本式。
```

------

### 共享库（Shared Library）

```text
解决什么
    50 个项目，每个 Jenkinsfile 都复制一遍「拉代码 → 构建 → 推镜像 → 部署」，
    改一个地方要改 50 次。

共享库把公共流水线抽出来，Jenkinsfile 只留差异部分：
    @Library('my-shared-lib@v1.2.0') _
    deployApp(env: 'prod', image: 'app')
```

#### 目录结构

```text
(root)
├── vars/            全局步骤，每个 .groovy 文件名就是调用名
│   └── buildDocker.groovy
├── src/             Groovy 类，按包路径放
│   └── org/example/Utils.groovy
├── resources/       非 Groovy 文件，用 libraryResource() 读取
│   └── templates/deploy.yaml
└── README.md
```

```groovy
// vars/buildDocker.groovy —— 文件名就是调用名
def call(Map config = [:]) {
    def image = config.image ?: error("image 必填")
    def tag = config.tag ?: 'latest'

    sh """
        docker build -t ${image}:${tag} .
        docker push ${image}:${tag}
    """
    return "${image}:${tag}"
}
```

```groovy
// src/org/example/Utils.groovy —— 类要 import 才能用
package org.example

class Utils implements Serializable {
    static String shortSha(String sha) {
        return sha?.take(7)
    }
}
```

```groovy
// Jenkinsfile 里使用
@Library('my-shared-lib@v1.2.0') _

import org.example.Utils

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                script {
                    def img = buildDocker(image: 'registry/app', tag: Utils.shortSha(env.GIT_COMMIT))
                    echo "built ${img}"
                }
            }
        }
    }
}
```

```text
⚠️ 一定要锁版本
    @Library('lib@main') 会跟着 main 变，别人改了共享库你的流水线就挂。
    生产用 tag：@Library('lib@v1.2.0')

⚠️ 在 Jenkins 里注册共享库
    Manage Jenkins → System → Global Pipeline Libraries
    填名称、Git 地址、默认版本，并勾选 Allow default version to be overridden
```

------

### 凭据与 withCredentials

```text
凭据类型（Manage Jenkins → Credentials）
    Username with password    账号密码
    Secret text               令牌 / API key
    Secret file               证书、kubeconfig
    SSH Username with key     SSH 私钥
```

```text
⚠️ 三件绝对不要做的事
    1. 把密码写进 Jenkinsfile          → 会进 git 历史
    2. 用 echo 打印密码                → 会进构建日志，所有有读权限的人都能看到
    3. 用 environment 直接赋值         → 不会屏蔽日志，等于第 2 条
```

```groovy
// 正确做法：withCredentials 会屏蔽日志里的敏感值
// 打印出来是 ****
withCredentials([
    usernamePassword(
        credentialsId: 'harbor-cred',
        usernameVariable: 'HARBOR_USER',
        passwordVariable: 'HARBOR_PASS'
    ),
    string(credentialsId: 'slack-token', variable: 'SLACK_TOKEN')
]) {
    sh 'echo "$HARBOR_PASS" | docker login -u "$HARBOR_USER" --password-stdin registry.example.com'
}
```

```groovy
// SSH 私钥：会写到临时文件，用完自动删
withCredentials([sshUserPrivateKey(
    credentialsId: 'deploy-key',
    keyFileVariable: 'SSH_KEY'
)]) {
    sh 'ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no ops@host "systemctl restart app"'
}

// Secret file（证书 / kubeconfig）
withCredentials([file(credentialsId: 'kubeconfig-prod', variable: 'KUBECONFIG')]) {
    sh 'kubectl get pods -n prod'
}
```

```groovy
// 声明式里用 environment 注入（配合 credentials helper）
pipeline {
    agent any
    environment {
        // 用 credentials() 生成的变量，在日志里会自动打码
        HARBOR_CRED = credentials('harbor-cred')   // 会生成 _USR 和 _PSW 两个变量
    }
    stages {
        stage('Login') {
            steps {
                sh 'echo "$HARBOR_CRED_PSW" | docker login -u "$HARBOR_CRED_USR" --password-stdin registry.example.com'
            }
        }
    }
}
```

```text
⚠️ credentials() 和 withCredentials 的区别
    credentials()       声明式专用，注入到 environment，自动生成 _USR/_PSW
    withCredentials()   通用，作用域是一段代码块，更精确

    能用 withCredentials 就用它 —— 作用域小，不会在整个 stage 里都可见。
```

------

### Configure

```Shell
General（通用设置）
这是最基础的配置区域。可以填写项目描述，方便团队协作时了解用途。Discard old builds 用于控制构建历史保留策略，可按天数或数量限制，避免磁盘被占满。This project is parameterized 勾选后可以定义构建参数，支持字符串、布尔值、密码、选项等多种类型，构建时用户可以输入或选择。Throttle builds 设置构建之间的最小间隔和并发数量上限。Disable this project 可以临时停用这个 Job。此外还有并发构建控制、静默期设置、限制运行节点等选项。


Source Code Management（源码管理）
这里配置代码仓库地址，选择 None 表示不使用 SCM。常用的有 Git 和 SVN。以 Git 为例，需要填写仓库 URL、凭据、分支说明符等。如果在 General 中定义了参数，这里也可以引用参数来动态指定仓库路径或分支。


Build Triggers（构建触发器）
定义什么情况下自动开始构建。常见方式包括：外部通过 URL 远程触发、在其他项目构建完成后触发、Build periodically 按 cron 表达式定时触发、Poll SCM 定时轮询代码变更后触发。如果安装了对应插件，还可以使用 GitHub hook 等 Webhook 方式触发。


Build Environment（构建环境）
用于准备构建所需的运行环境。Delete workspace before build starts 可以在构建前清理工作空间。Abort the build if it‘s stuck 设置超时策略，防止卡死的构建一直占用资源。Use secret text(s) or file(s) 用于安全地传入密钥、证书等敏感信息。如果父文件夹配置了 Folder Properties，Freestyle 项目需要在这里启用相应的包装器才能继承那些属性。


Build（构建步骤）
这是核心执行区域。Freestyle 项目可以添加多个构建步骤，如执行 Shell、Windows 批处理、调用 Maven 目标、执行 Gradle 任务等。步骤按顺序串行执行，前一步失败后后续步骤通常不会继续。对于 Pipeline 类型的 Item，这个位置会变成 Pipeline 脚本的定义区域，可以选择内联编写，也可以从 SCM 中读取 Jenkinsfile。


Post-build Actions（构建后操作）
构建结束后触发的操作。常见的包括：归档构建产物（jar、war、报告等）、发送邮件通知、发布测试结果、触发下游 Job、记录构建指纹等。这些操作无论构建成功还是失败都可以配置执行，具体可用选项取决于安装的插件。


Pipeline 相关配置
如果是 Pipeline 类型的 Item，Configure 页面会额外包含 Pipeline 区块。可以选择 Pipeline script 直接粘贴脚本，或者选择 Pipeline script from SCM 从仓库读取 Jenkinsfile。使用 SCM 方式时可以指定 Jenkinsfile 的路径和是否使用轻量级检出。


Multibranch Pipeline 特有配置
Multibranch Pipeline 的 Configure 页面主要围绕分支发现和行为策略展开。Branch Sources 配置仓库地址和凭据，Property strategy 控制参数如何应用到分支——可以选择所有分支使用相同属性，也可以按正则表达式过滤特定分支。参数可以在文件夹层级集中定义，避免每个分支的 Jenkinsfile 都重复配置。


Maven Project 特有配置
Maven Project 类型有专门的 Maven 配置区块。可以指定根 POM 文件的路径（默认 pom.xml）、要执行的 Maven 目标（如 clean install deploy）、使用的 Maven 安装版本、是否启用增量构建、是否自动归档产物等。


Matrix Project 特有配置
Matrix Project（多配置项目）的核心是 Configuration Matrix 区块。可以添加多个轴（Axis），比如操作系统、JDK 版本、目标环境，每个轴定义一组值。Jenkins 会自动为轴的每个组合创建一个独立的构建配置来执行。执行策略中可以设置组合过滤器、是否顺序执行、以及 Touchstone 构建（先用一个配置验证，通过后再跑全部）。
```

### jenkins CLI

```Shell
java -jar /opt/jenkins/jenkins.war --httpPort=8080   # 启动 Jenkins 服务，HTTP 端口 8080
ssh -l admin -p 2222 129.204.28.181                  # SSH 连接 Jenkins 服务器
# 前置：在 Mac 的 ~/.ssh/config 中添加以下配置（只需一次）
# Host jenkins
#     HostName 129.204.28.181
#     Port 2222
#     User admin



# ===== 基础 / 身份 =====
ssh jenkins help                        # 列出所有可用命令，或查看某个命令的详细说明
ssh jenkins help build                  # 查看某个具体命令的详细用法（例如 build）
ssh jenkins version                     # 输出当前 Jenkins 版本
ssh jenkins session-id                  # 输出当前会话 ID（每次 Jenkins 重启后会变化）
ssh jenkins who-am-i                    # 报告当前登录身份和拥有的权限


# ===== Job 查看 =====
ssh jenkins list-jobs                             # 列出所有 Job（不填视图则列出全部）
ssh jenkins list-jobs <视图名称>                   # 列出某个视图下的 Job
ssh jenkins get-job <Job名称>                      # 导出某个 Job 的配置 XML 到标准输出
ssh jenkins console <Job名称>                      # 查看某个 Job 最新一次构建的控制台输出
ssh jenkins console <Job名称> <构建号>              # 查看指定构建的控制台输出
ssh jenkins list-changes <Job名称>                 # 导出指定构建的变更日志（changelog）
ssh jenkins list-changes <Job名称> <构建号>         # 导出指定构建号的变更日志


# ===== Job 构建 =====
ssh jenkins build <Job名称>                                    # 触发某个 Job 的构建（不等待完成）
ssh jenkins build <Job名称> -f -v                              # 触发构建并等待完成，同时输出构建日志
ssh jenkins build <Job名称> -p <参数名>=<参数值>                 # 触发构建并传入参数（-p 指定参数）
ssh jenkins stop-builds <Job名称>                              # 停止某个 Job 所有正在运行的构建
ssh jenkins set-build-description <Job名称> <构建号> "<描述内容>"# 设置某次构建的描述信息
ssh jenkins set-build-display-name <Job名称> <构建号> "<显示名>" # 设置某次构建的显示名称
ssh jenkins keep-build <Job名称> <构建号>                       # 将某次构建标记为永久保留
ssh jenkins delete-builds <Job名称> <构建号范围>                 # 删除某个 Job 的构建记录（可指定构建号范围）


# ===== Job 管理 =====
ssh jenkins create-job <Job名称> < <配置文件.xml>        # 通过标准输入读取 XML 配置来创建新 Job
ssh jenkins update-job <Job名称> < <配置文件.xml>        # 通过标准输入读取 XML 配置来更新已有 Job
ssh jenkins reload-job <Job名称>                        # 从磁盘重新加载某个 Job 的配置
ssh jenkins copy-job <源Job名称> <新Job名称>             # 复制一个已有 Job
ssh jenkins delete-job <Job名称>                        # 删除一个或多个 Job
ssh jenkins enable-job <Job名称>                        # 启用某个 Job
ssh jenkins disable-job <Job名称>                       # 禁用某个 Job


# ===== 视图（View）管理 =====
ssh jenkins create-view <视图名称> < <视图配置.xml>          # 通过标准输入读取 XML 配置来创建视图
ssh jenkins get-view <视图名称>                             # 导出某个视图的配置 XML
ssh jenkins update-view <视图名称> < <视图配置.xml>          # 通过标准输入读取 XML 配置来更新视图
ssh jenkins delete-view <视图名称>                           # 删除一个或多个视图
ssh jenkins add-job-to-view <视图名称> <Job名称>              # 向视图中添加 Job
ssh jenkins remove-job-from-view <视图名称> <Job名称>         # 从视图中移除 Job


# ===== 节点（Node）管理 =====
ssh jenkins create-node <节点名称> < <节点配置.xml>       # 通过标准输入读取 XML 配置来创建节点
ssh jenkins get-node <节点名称>                          # 导出某个节点的配置 XML
ssh jenkins update-node <节点名称> < <节点配置.xml>       # 通过标准输入读取 XML 配置来更新节点
ssh jenkins delete-node <节点名称>                       # 删除一个或多个节点
ssh jenkins connect-node <节点名称>                      # 重新连接某个节点
ssh jenkins disconnect-node <节点名称>                   # 断开某个节点
ssh jenkins offline-node <节点名称>                      # 将节点临时下线（停止用于构建）
ssh jenkins online-node <节点名称>                       # 将节点恢复上线
ssh jenkins wait-node-offline <节点名称>                 # 等待节点变为离线状态
ssh jenkins wait-node-online <节点名称>                  # 等待节点变为在线状态


# ===== 凭证（Credentials）管理 =====
ssh jenkins list-credentials <store>                              # 列出指定存储中的凭证（需指定 store 的上下文）
ssh jenkins list-credentials-as-xml <store>                       # 将凭证导出为 XML（敏感信息会被脱敏）
ssh jenkins list-credentials-context-resolvers                    # 列出凭证上下文解析器
ssh jenkins list-credentials-providers                            # 列出凭证提供者
ssh jenkins create-credentials-by-xml <store> <domain> < <凭证.xml>  # 通过 XML 创建凭证
ssh jenkins get-credentials-as-xml <store> <domain> <凭证ID>       # 获取某个凭证的 XML（敏感信息脱敏）
ssh jenkins import-credentials-as-xml <store> < <凭证.xml>         # 通过 XML 导入凭证
ssh jenkins update-credentials-by-xml <store> <domain> <凭证ID> < <凭证.xml>  # 通过 XML 更新凭证
ssh jenkins delete-credentials <store> <domain> <凭证ID>           # 删除某个凭证
ssh jenkins get-credentials-domain-as-xml <store> <domain>         # 获取某个凭证域的 XML
ssh jenkins create-credentials-domain-by-xml <store> < <域配置.xml>  # 通过 XML 创建凭证域
ssh jenkins update-credentials-domain-by-xml <store> <域名称> < <域配置.xml>  # 通过 XML 更新凭证域
ssh jenkins delete-credentials-domain <store> <域名称>              # 删除某个凭证域


# ===== 插件（Plugin）管理 =====
ssh jenkins list-plugins                       # 列出已安装的插件
ssh jenkins install-plugin <插件名或URL>        # 安装插件（可从文件、URL 或更新中心安装）
ssh jenkins enable-plugin <插件名>              # 启用一个或多个插件（含依赖）
ssh jenkins disable-plugin <插件名>             # 禁用一个或多个插件


# ===== Pipeline / Groovy =====
ssh jenkins declarative-linter < Jenkinsfile           # 校验一段 Declarative Pipeline 脚本（从标准输入读取）
ssh jenkins groovy <脚本文件>                            # 执行指定的 Groovy 脚本
ssh jenkins groovy = < <脚本文件>                        # 从标准输入执行 Groovy 脚本
ssh jenkins groovysh                                    # 启动交互式 Groovy Shell
ssh jenkins replay-pipeline <Job名称> < <脚本文件>        # 用编辑后的脚本重放某次 Pipeline 构建（从标准输入读取脚本）


# ===== 系统 / 维护 =====
ssh jenkins quiet-down                                   # 让 Jenkins 进入静默模式，准备重启（不启动新构建）
ssh jenkins cancel-quiet-down                            # 取消静默模式
ssh jenkins clear-queue                                  # 清空构建队列
ssh jenkins reload-configuration                         # 丢弃内存中已加载的数据，从文件系统重新加载全部配置
ssh jenkins restart                                      # 重启 Jenkins
ssh jenkins safe-restart                                 # 安全重启 Jenkins（等待已有构建完成）
ssh jenkins safe-shutdown                                # 将 Jenkins 置于静默模式，等待现有构建完成后关闭
ssh jenkins shutdown                                     # 立即关闭 Jenkins 服务器
ssh jenkins restart-from-stage <Job名称> <构建号> <阶段名>  # 从某个已完成的 Declarative Pipeline 构建的指定阶段重新开始


# ===== 邮件 =====
ssh jenkins mail < <邮件内容.txt>                         # 从标准输入读取内容并作为邮件发送
```

------

### 实战：从零写一条生产级 Jenkinsfile

```text
起点
    一个 Node.js 项目，要构建、测试、推镜像、部署。

终点
    一条 6 个阶段的流水线，跑在 docker agent 上，
    项目里的 Jenkinsfile 只有 4 行（逻辑全在共享库里）。
```

#### 第 1 步：最简 Pipeline

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'npm ci && npm run build' }
        }
        stage('Test') {
            steps { sh 'npm test' }
        }
    }
}
```

```text
问题（正是后面几步要解决的）
    · 依赖全装在 agent 上，不同项目互相污染
    · 没有参数，只能靠改代码切换环境
    · 失败时没有任何记录（测试报告、产物）
    · 推镜像没地方放凭据
```

#### 第 2 步：参数化

```groovy
pipeline {
    agent any
    parameters {
        choice(name: 'ENV', choices: ['test', 'prod'], description: '部署环境')
        string(name: 'VERSION', defaultValue: '', description: '镜像 tag，留空用 commit sha')
        booleanParam(name: 'SKIP_TEST', defaultValue: false, description: '跳过测试（仅紧急用）')
    }
    stages {
        stage('Prepare') {
            steps {
                script {
                    env.TAG = params.VERSION ?: env.GIT_COMMIT.take(7)
                    echo "将构建 ${env.TAG}，目标环境 ${params.ENV}"
                }
            }
        }
    }
}
```

```text
⚠️ SKIP_TEST 这类开关要慎用
    一旦有「跳过测试」的按钮，出事时大家都会点。
    如果一定要留，在 post 里记录「本次跳过了测试」，让它可追溯。
```

#### 第 3 步：凭据与推镜像

```groovy
stage('Push') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'harbor-cred',
                usernameVariable: 'HARBOR_USER',
                passwordVariable: 'HARBOR_PASS'
            )
        ]) {
            sh '''
                echo "$HARBOR_PASS" | docker login -u "$HARBOR_USER" --password-stdin registry.example.com
                docker build -t registry.example.com/shop/api:$TAG .
                docker push registry.example.com/shop/api:$TAG
            '''
        }
    }
}
```

```text
⚠️ 三个细节
    1. sh 脚本用单引号三连包起来
       双引号会被 Groovy 先做变量替换，$HARBOR_PASS 可能被提前展开成空字符串。

    2. withCredentials 的作用域越小越好
       不要整个 pipeline 包起来，只包真正需要凭据的那几步。

    3. 不要手动 echo 密码
       withCredentials 会屏蔽日志里的值，但你写到文件里它管不了。
```

#### 第 4 步：归档与通知

```groovy
post {
    always {
        junit 'reports/*.xml'
        archiveArtifacts artifacts: 'dist/**', fingerprint: true
    }
    success {
        slackSend channel: '#ci', color: 'good',
                  message: "成功 ${env.JOB_NAME} #${env.BUILD_NUMBER}"
    }
    failure {
        slackSend channel: '#ci', color: 'danger',
                  message: "失败 ${env.JOB_NAME} #${env.BUILD_NUMBER}\n${env.BUILD_URL}"
    }
}
```

```text
⚠️ junit 一定要放在 always 里
    放 success 里的话，测试失败时拿不到报告，
    只能去翻几百行日志找哪条用例挂了。

⚠️ archiveArtifacts 加 fingerprint: true
    这样能追踪「这个产物是从哪次构建来的」。
```

#### 第 5 步：换成 docker agent

```groovy
pipeline {
    agent {
        docker {
            image 'node:20'
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }
    stages {
        stage('Build') {
            steps { sh 'npm ci && npm run build' }
        }
    }
}
```

```text
好处
    · 每次构建都是干净环境，不互相污染
    · 依赖版本锁在镜像里，不会因为 agent 升级而变

⚠️ 挂 docker.sock 等于给了容器宿主机 root 权限
    更好的做法是用 Kaniko 构建镜像，不需要 docker daemon。
```

#### 第 6 步：抽成共享库

```groovy
// vars/nodePipeline.groovy
def call(Map config = [:]) {
    pipeline {
        agent { docker { image 'node:20' } }
        parameters {
            choice(name: 'ENV', choices: config.envs ?: ['test', 'prod'])
        }
        stages {
            stage('Build') {
                steps { sh 'npm ci && npm run build' }
            }
            stage('Test') {
                steps { sh 'npm test' }
                post {
                    always { junit 'reports/*.xml' }
                }
            }
            stage('Push') {
                when { expression { config.push != false } }
                steps {
                    withCredentials([usernamePassword(
                        credentialsId: 'harbor-cred',
                        usernameVariable: 'U', passwordVariable: 'P'
                    )]) {
                        sh 'echo "$P" | docker login -u "$U" --password-stdin registry.example.com'
                        sh "docker build -t registry.example.com/shop/api:${config.tag} . && docker push registry.example.com/shop/api:${config.tag}"
                    }
                }
            }
        }
    }
}
```

```groovy
// 项目里的 Jenkinsfile 只剩 4 行
@Library('company-ci@v1.3.0') _

nodePipeline(
    envs: ['test', 'prod'],
    tag: env.GIT_COMMIT.take(7)
)
```

```text
这一版的价值
    · 20 个项目共用一套流水线，改一处全部生效
    · 新项目接入从「复制 80 行再改」降到「写 4 行」
    · 强制统一：所有项目都带 junit 报告和镜像推送

⚠️ 共享库必须锁版本
    @Library('company-ci@v1.3.0')，不要用 @main。
```

#### 六个阶段的对比

```text
阶段                  Jenkinsfile 行数  解决了什么
第 1 步 最简版        15                能跑
第 2 步 参数化        30                能切环境
第 3 步 凭据推镜像    55                能推镜像
第 4 步 归档通知      70                失败能收到通知
第 5 步 docker agent  80                环境干净
第 6 步 共享库        4                 项目里只剩调用
```

#### 坑

```text
⚠️ sh 用双引号导致变量提前展开
    sh "echo $HARBOR_PASS"  → Groovy 先替换，可能变成空字符串
    sh 'echo $HARBOR_PASS'  → 交给 shell 展开，正确

⚠️ 把凭据写进 Jenkinsfile
    会进 git 历史，所有人都能看到。用 credentialsId。

⚠️ 没配构建保留策略
    Jenkins 默认保留所有构建，几个月后磁盘就满。
    配 Discard old builds：保留最近 30 次 / 30 天。

⚠️ 所有 job 都跑在 master 上
    master 会被构建拖垮。加 agent，用 label 分流。

⚠️ 共享库不锁版本
    @Library('lib@main') 意味着别人改共享库，你下次构建就变了。
```

------

