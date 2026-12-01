> 本篇包含两部分：监控方案选型（怎么在 Prometheus / Zabbix / 云监控之间选），以及 Zabbix 详解。
> 选型放在前面，是因为面试问「你们用什么监控」之后，必然追问「为什么不用另一个」。

------

### 一、监控方案选型

#### 监控对象

```text
监控的四层对象（决定了方案能不能覆盖）

    第 1 层  基础设施    物理机 / 虚拟机 / 网络设备
                         看 CPU、内存、磁盘、网络、硬件状态

    第 2 层  编排平台    Kubernetes / 容器
                         看 Pod、Deployment、节点、Service

    第 3 层  中间件      MySQL / Redis / MQ / nginx
                         看连接数、慢查询、队列积压、缓存命中

    第 4 层  应用业务    你的服务
                         看 QPS、错误率、延迟、业务指标

⚠️ 「监控盲区」通常出在第 3、4 层
    很多团队只监控了 CPU 和内存（第 1 层），
    服务挂了才发现「CPU 很低，但接口全 500」——因为没监控应用层。
```

#### Prometheus 和 Zabbix 区别

```text
维度      Prometheus               Zabbix
────────────────────────────────────────────────────────────────────
存储      自研 TSDB                关系型数据库（MySQL/PG）
数据模型  指标名 + 标签（多维）    Host + Item（二维）
采集      Pull（Server 去抓）      Agent 主动上报 / Server 拉
配置      yaml 文件，可进 git      存数据库，Web UI 上改
告警      规则文件 + Alertmanager  Trigger（触发器）+ Action（动作）
扩展      几百个 Exporter          几百个模板 + 自定义 UserParameter
```

```text
一句话区别
    Prometheus 是「为容器和动态环境设计的时序数据库」，
    Zabbix 是「为成千上万台固定主机和网络设备设计的监控平台」。

    这不是谁强谁弱，是设计目标不同。
```

```text
⚠️ 存储方式的差异带来两个直接后果

1. Zabbix 的数据量受数据库限制
   采集项一多（比如每台机器 100 个 Item × 1000 台），
   数据库压力和清理（housekeeper）会成为瓶颈。
   Prometheus 的 TSDB 是专为时序设计的，同样数据量下轻得多。

2. Zabbix 的历史数据查询能力弱
   「按 10 个维度任意聚合」这种查询，Zabbix 做不了，
   它的数据模型从根上就不支持多维标签。
```

```text
什么时候选 Zabbix
    · 环境以物理机 / 虚拟机为主，容器很少
    · 有大量网络设备（交换机、防火墙、存储）要监控
    · 团队偏传统运维，需要 UI，不想写 PromQL
    · 需要现成的「触发器 + 动作 + 升级」体系

什么时候选 Prometheus
    · 环境以 K8s / 容器为主
    · 需要多维标签做灵活聚合（按 pod / namespace / service 任意切）
    · 需要和 CI/CD、GitOps 打通（规则即代码）
    · 已经在用 Grafana 生态

什么时候两个都要
    · 混合环境：主机和网络设备用 Zabbix，K8s 和应用用 Prometheus
    · 都接进 Grafana，统一看板
    · 告警可以各自发，也可以统一收敛到 IM
```

```text
⚠️ 两个都上的代价
    · 两套系统要维护（升级、备份、容量）
    · 标签体系要人工对齐（service/env 在各系统里叫法不同）
    · 值班的人要会两套查询语言（Zabbix 表达式 + PromQL）

    小团队上两套，往往是「两套都半死不活」。
    没有明确需求时，选一个做深。
```

#### 面试怎么答

```text
问：你们用什么监控？

答（三段式）
    1. 说现状
       「基础设施用云监控看云资源，K8s 集群和应用指标用 Prometheus + Grafana，
        告警统一走 Alertmanager，路由到企微和电话。」

    2. 说理由
       「选 Prometheus 是因为容器环境下服务发现和多维标签更合适，
        云监控只能看云产品指标，看不到应用内部。」

    3. 说边界
       「没选 Zabbix 是因为我们没有大量传统主机和网络设备；
        如果以后要接 IDC 那批交换机，会考虑 Zabbix 补这块。」
```

```text
问：为什么不用 Zabbix？

答
    「Zabbix 适合传统主机和网络设备，Agent 采集稳定、有 UI。
     但我们的核心是 K8s，Zabbix 对容器的支持不是原生的，
     而且它的数据模型是 Host+Item，做多维聚合很别扭。
     如果哪天要管大量物理机和交换机，我们会补一套 Zabbix，
     两边都接进 Grafana 统一看。」
```

```text
⚠️ 答题要点
    · 不要贬低别的方案，说清「在什么场景下它更合适」
    · 一定要提到「组合」而不是「二选一」
    · 能说出自己方案的局限（这比只说优点更可信）
```

------




------

### 二、核心概念

```text
┌─────────────────────────────────────────────────────────┐
│                      Zabbix Server                      │
│  接收数据 / 评估触发器 / 执行动作 / 计算趋势              │
└───────┬──────────────────────┬──────────────────────────┘
        │                      │
   ┌────▼─────┐          ┌─────▼──────┐
   │ Zabbix   │          │  Database  │
   │  Web     │          │ MySQL/PG   │
   │ (PHP UI) │          │ 配置+历史   │
   └──────────┘          └────────────┘
        │
   ┌────▼──────────────────────────────┐
   │  Zabbix Agent / Proxy / SNMP      │
   │  被监控端                          │
   └───────────────────────────────────┘
```

```text
组件            职责
──────────────────────────────────────────────────────────────
Zabbix Server   核心：接收数据、评估触发器、执行动作、算趋势
Zabbix Web      PHP 写的管理界面，配置都存在数据库里
Database        存配置和历史数据（MySQL / PostgreSQL）
Zabbix Agent    装在被监控机上，被动响应 Server 的请求，
                或主动上报；也支持自定义 UserParameter
Zabbix Proxy    代理，用于跨网段 / 大规模场景（见下）
```

```text
Proxy 解决什么问题（面试可能问）
    · 跨网段：Server 在总部，被监控机器在客户内网，只有 Proxy 能双向通
    · 分担压力：几千台机器直接连 Server 扛不住，用多个 Proxy 分摊
    · 网络不稳：Proxy 本地缓存数据，网络恢复后批量上传

⚠️ 小规模（几百台以内）不需要 Proxy，直接 Server 连 Agent 就行。
```

```text
概念        说明
───────────────────────────────────────────────────────────────────
Host        一台被监控的对象（主机、交换机、数据库实例）
Host Group  主机分组，用于批量授权和批量套模板
Item        监控项：采什么、多久采一次、用什么方式采
Trigger     触发器：什么条件算异常（表达式 + 严重级别）
Action      动作：异常了做什么（发邮件、发短信、跑脚本）
Template    模板：一套 Item + Trigger + 图形 打包，套到主机上就生效
Discovery   自动发现：自动纳管新机器 / SNMP 自动扫端口和接口
Macro       宏：{$CPU_THRESHOLD} 这种变量，模板里用，主机上覆盖
```

```text
四者的关系（这条链要能讲出来）

    Template ──套用──> Host ──采集──> Item ──评估──> Trigger ──触发──> Action

    模板给主机定义了一批监控项；
    监控项定时采集数据；
    触发器持续评估这些数据；
    条件满足就通过动作通知出去。
```

```text
⚠️ 面试最容易被问倒的一个点
    「Triggers 和 Actions 的区别」
    Trigger 判断「是不是有问题」（逻辑），
    Action 决定「有问题了通知谁、做什么」（执行）。
    很多人把两者混在一起答。
```

```text
⚠️ Discovery 的两种含义，别搞混
    网络发现（Network discovery）    扫一个网段，发现有哪些 IP 活着
    自动发现（Low-level discovery）  在一个 Host 上自动发现磁盘、网卡、端口

    前者解决「有哪些机器」，后者解决「一台机器上有哪些东西」。
```

------

### 三、常用 Item 与 Trigger

#### 4.1 主机类

```text
Item（Zabbix Agent 内置的 key）
    system.cpu.util[,idle]                     CPU 空闲率
    vm.memory.size[available]                  可用内存
    vfs.fs.size[/,pfree]                       根分区使用率（百分比）
    vfs.fs.size[/,free]                        根分区剩余字节
    net.if.in[eth0]                            网卡入流量
    net.if.out[eth0]                           网卡出流量
    proc.num[nginx]                            nginx 进程数
    system.uptime                              运行时长
```

```text
Trigger 表达式示例
    {host:system.cpu.util[,idle].avg(5m)} < 15          # CPU 空闲低于 15%
    {host:vm.memory.size[available].last()} < 1G        # 可用内存低于 1G
    {host:vfs.fs.size[/,pfree].last()} < 15             # 磁盘使用率超过 85%
    {host:proc.num[nginx].last()} < 1                    # nginx 进程消失了
    {host:system.uptime.last()} < 300                   # 5 分钟内重启过
```

```text
⚠️ Trigger 和 Prometheus 的 expr 最大的区别
    Zabbix 的表达式里直接带聚合函数（avg/last/min/max）和时间窗口，
    也就是「先取函数值，再判断」。
    Prometheus 是「先 rate/sum 算出序列，再用比较运算符过滤」。
```

#### 4.2 网络设备（Zabbix 的独有优势）

```text
这一块是 Prometheus 很难替代的

做法
    1. 交换机的 SNMP 写团体名（community）
    2. Zabbix 添加 Host，接口类型选 SNMP
    3. 套用对应的 SNMP 模板（Cisco / H3C / Huawei 都有现成的）
    4. 自动发现会扫出所有端口，生成端口流量和状态监控项
```

```text
常用 SNMP OID（模板里已经封装好，知道有这么回事即可）
    接口状态     ifOperStatus
    入流量       ifHCInOctets
    出流量       ifHCOutOctets
    CPU 使用率   各厂商私有 OID（模板里处理）
```

```text
⚠️ 为什么云原生工具替代不了
    Prometheus 的 node_exporter 只能跑在机器上，管不了交换机、防火墙、存储。
    网络设备能暴露的就是 SNMP，Zabbix 的 SNMP 采集是现成且成熟的。
```

#### 4.3 中间件

```text
Zabbix 有大量现成模板
    Template DB MySQL          连接数、QPS、慢查询、主从状态
    Template App Redis         内存、连接数、命中率
    Template App Nginx by HTTP 状态码、连接数、请求数

怎么加
    Configuration → Hosts → 选主机 → Templates → 搜索添加
    ⚠️ 装模板后要确认宏（Macro）填了没
       比如 MySQL 模板需要 {$MYSQL.USER} / {$MYSQL.PASSWORD}，
       不填就采集不到数据，而且不会报错，只是 Item 变成「不支持」。
```

------

### 四、告警动作与升级

```text
Action 的三个部分
    Conditions   什么条件下触发（触发哪个 Trigger、属于哪个组、严重级别）
    Operations   触发后做什么（发邮件/发短信/执行远程命令）
    Recovery     恢复后做什么（发恢复通知）
```

```text
Escalation（升级）—— 这是 Zabbix 相对完善的地方

    Step 1    立即通知值班工程师
    Step 2    10 分钟未确认 → 通知二线
    Step 3    30 分钟未确认 → 通知主管

配置方式
    Operations 里加多个 step，每个 step 设「间隔时间 + 通知对象」
```


```text
⚠️ Maintenance 和 Dependency 一定要配
    Maintenance    发版期间把主机关掉告警，否则刷屏
    Dependency     交换机挂了，别让它下面 50 台机器的告警也响
                   这是 Zabbix 做得比 Prometheus 更自然的一点
                   （Prometheus 要用 inhibit 手动写规则）
```

------

### 问答

```text
问：Zabbix 和 Prometheus 有什么区别？

答
    「根本差异在数据模型和存储。
     Zabbix 是 Host + Item 的二维模型，数据存关系型数据库，
     适合大量固定主机和网络设备，有完整的 UI 和触发器/动作体系。
     Prometheus 是指标名 + 标签的多维模型，自研 TSDB，
     适合容器这种动态环境，靠服务发现自动纳管，但需要配 Grafana 才有界面。

     我们现在的场景是 K8s 为主，所以用 Prometheus；
     如果以后要接 IDC 的交换机和物理机，会补一套 Zabbix。」
```

```text
问：Zabbix 里 Trigger 和 Action 有什么区别？

答
    「Trigger 负责判断『是不是有问题』，它是个表达式，比如
     CPU 空闲率 5 分钟均值低于 15% 就算异常，并带一个严重级别。
     Action 负责『有问题了通知谁、做什么』，可以按触发器级别、
     主机组来路由，还能配多级升级。
     简单说：Trigger 是逻辑判断，Action 是执行动作。」
```

```text
问：你们用 Zabbix 监控什么？

答（给具体的东西，别说「什么都监控」）
    「三类：
     一是主机，用 Agent 采 CPU、内存、磁盘、进程存活，套统一模板；
     二是网络设备，用 SNMP 采交换机端口流量和状态，这块 Prometheus 做不了；
     三是中间件，MySQL 用现成模板看连接数和主从状态，nginx 看 5xx 比例。
     告警配了维护窗口和触发器依赖，避免发版和上游故障时刷屏。」
```
