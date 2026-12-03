## Welcome to ZTI's Cloud-Native knowledge repository


### Knowledge structure

```css
.
├── 01-linux
│   ├── 01-巡检与排障.md
│   ├── 02-CPU与内存.md
│   ├── 03-磁盘与IO.md
│   ├── 04-服务与进程.md
│   ├── 05-权限与安全.md
│   ├── 06-内核与启动.md
│   ├── 07-系统管理.md
│   ├── 08-存储配置.md
│   ├── 09-日志系统.md
│   ├── 10-目录速查.md
│   └── 11-RHEL命令.md
├── 02-shell
│   ├── 01-文件操作.md
│   ├── 02-文本操作.md
│   ├── 03-条件函数语法.md
│   ├── 04-字符数值语法.md
│   ├── 05-调试与规范.md
│   ├── 06-巡检告警脚本.md
│   └── 07-运维发布脚本.md
├── 03-network
│   ├── 01-网络理论基础.md
│   ├── 02-网络配置.md
│   ├── 03-网络排障.md
│   ├── 04-SSH配置.md
│   ├── 05-nginx配置.md
│   ├── 06-nginx实战.md
│   └── 07-nginx原理.md
├── 04-k8s
│   ├── 01-docker实战.md
│   ├── 02-docker配置.md
│   ├── 03-kubeadm部署.md
│   ├── 04-架构与组件.md
│   ├── 05-核心对象Pod.md
│   ├── 06-应用控制器.md
│   ├── 07-服务与网络.md
│   ├── 08-存储与挂载.md
│   ├── 09-调度与资源.md
│   ├── 10-命令与排障.md
│   ├── 11-安全与维护.md
│   ├── 12-交付与扩展.md
│   └── 13-实战应用部署.md
├── 05-cloud
│   ├── 01-云平台设施.md
│   ├── 02-云服务运维.md
│   ├── 03-云搭建实战.md
│   ├── 04-云运维实战.md
│   ├── 05-Ansible配置.md
│   ├── 06-Ansible实战.md
│   ├── 07-Terraform配置.md
│   └── 08-Terraform实战.md
├── 06-cicd
│   ├── 01-git命令手册.md
│   ├── 02-git原理实战.md
│   ├── 03-GitLab平台.md
│   ├── 04-GitLab-CI.md
│   ├── 05-Jenkins.md
│   ├── 06-构建工具.md
│   ├── 07-质量门禁.md
│   ├── 08-制品镜像.md
│   ├── 09-发布策略.md
│   ├── 10-ArgoCD.md
│   ├── 11-CI实战.md
│   └── 12-CD实战.md
├── 07-observe
│   ├── 01-Prometheus.md
│   ├── 02-Loki.md
│   ├── 03-Tempo.md
│   ├── 04-Grafana.md
│   ├── 05-Alertmanager.md
│   ├── 06-Zabbix.md
│   ├── 07-监控实战.md
│   ├── 08-SRE方法论.md
│   └── 09-安全合规.md
├── 09-database
│   ├── 01-MySQL基础.md
│   ├── 02-MySQL原理.md
│   ├── 03-MySQL运维.md
│   ├── 04-Redis基础.md
│   ├── 05-Redis原理.md
│   ├── 06-Redis运维.md
│   └── 07-数据库演练实战.md
└── 10-python
    ├── 01-基础语法.md
    ├── 02-文件与异常.md
    ├── 03-系统与命令.md
    ├── 04-HTTP与API.md
    ├── 05-SSH与批量执行.md
    ├── 06-日志配置与CLI.md
    ├── 07-云SDK.md
    ├── 08-运维脚本实战.md
    ├── 09-正则与文本.md
    ├── 10-并发与重试.md
    ├── 11-测试与工程化.md
    ├── 12-可观测与K8s自动化.md
    ├── 13-语言进阶与八股.md
    └── 14-常用文件格式.md
└── README.md
```

------

### 学习顺序

```text
第一阶段：基本功
    01-linux      操作系统：巡检排障、CPU/内存、磁盘 IO、进程、权限、内核、存储、日志
    02-shell      脚本：文件、文本三剑客、语法、调试、巡检与发布脚本

第二阶段：网络
    03-network    TCP/IP、配置、排障、SSH、nginx（配置/实战/原理）

第三阶段：容器与云
    04-k8s        Docker → kubeadm 部署 → 架构 → 对象/控制器/网络/存储/调度 → 排障 → 安全 → 交付
    05-cloud      云平台设施、云服务运维、搭建实战、运维实战、Ansible、Terraform

第四阶段：交付
    06-cicd       Git → GitLab 平台/CI → Jenkins → 构建 → 质量门禁 → 制品 → 发布策略 → ArgoCD → 实战

第五阶段：可观测与安全
    07-observe    Prometheus、Loki、Tempo、Grafana、Alertmanager、Zabbix、监控实战、SRE 方法论、安全合规

第六阶段：数据与编程
    09-database   MySQL（基础/原理/运维）、Redis（基础/原理/运维）、演练实战
    10-python     Python 运维脚本：系统、HTTP、SSH、云 SDK、并发、测试、K8s 自动化
```


------

## two big project

**基于 IaC 与 GitOps 的多环境云原生交付平台（自动化、工具链整合）**

https://github.com/ZZZZTI/Cloud-Native-knowledge.git

**核心链路 SLO 保障与全链路可观测性治理（稳定性、监控、应急响应）**

https://github.com/ZZZZTI/Cloud-Native-knowledge.git

------

## some small projects

```text
服务器变慢的全链路排查
MySQL 备份恢复演练
Helm chart 化三层应用
Ansible 标准化服务器初始化
Trivy 镜像漏洞扫描 + 修复闭环
Prometheus 从零搭一套监控 + 告警
```

https://github.com/ZZZZTI/Cloud-Native-knowledge.git
