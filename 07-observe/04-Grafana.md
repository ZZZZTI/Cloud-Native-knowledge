> Grafana：三类数据统一展示的地方。先想清楚「监控什么」，再看「用什么工具看」。
> 覆盖：监控对象四层、三大支柱、数据源与面板、Dashboard 设计、大盘怎么看。

------

### 组件架构

```text
┌─────────────────────────────────────────────────────┐
│           云服务器 (docker host 网络)                 │
│                                                      │
│       主机               容器              http       │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │ Node Exporter│  │   cAdvisor   │  │  Blackbox  │  │
│  │   :9100      │  │    :8080     │  │   :9115    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬─────┘  │
│         │                 │                 │        │
│         └─────────────────┼─────────────────┘        │
│                           │                          │
│                    ┌──────▼───────┐                  │
│                    │  Prometheus  │抓取+存储+查询      │
│                    │    :9090     │                  │
│                    └──────┬───────┘                  │
│                           │                          │
│                    ┌──────▼───────┐                  │
│                    │ Alertmanager │告警通知           │
│                    │    :9093     │                  │
│                    └──────────────┘                  │
│                                                      │
│                    ┌──────────────┐                  │
│                    │   Grafana    │ 可视化            │
│                    │    :3000     │                  │
│                    └──────────────┘                  │
└─────────────────────────────────────────────────────┘
```

```text
各组件职责
    Exporter      把指标暴露成 /metrics HTTP 接口
                  常见：node_exporter(主机)、cAdvisor(容器)、
                        mysqld_exporter、redis_exporter、blackbox_exporter(探测)
    Prometheus    定时拉取、存储、提供 PromQL 查询、评估告警规则
    Alertmanager  接收 Prometheus 发来的告警，做分组、抑制、路由、静默、通知
    Grafana       从 Prometheus 查数据画图（也可直接查 Loki / Tempo）

端口约定
    node_exporter :9100
    cAdvisor      :8080
    blackbox      :9115
    Prometheus    :9090
    Alertmanager  :9093
    Grafana       :3000
```

------

### 监控对象与三大支柱

#### 1.1 监控对象四层

```text
按「监控什么」分层（面试问「你们监控哪些东西」就答这个）

    第 1 层  基础设施    物理机 / 虚拟机 / 网络设备
             看         CPU、内存、磁盘、网络、硬件状态
             工具       node_exporter / 云监控

    第 2 层  中间件      MySQL / Redis / MQ / nginx
             看         连接数、慢查询、队列积压、缓存命中率
             工具       mysqld_exporter / redis_exporter / 云厂商模板

    第 3 层  应用        你的服务
             看         QPS、错误率、延迟（RED 三件套）
             工具       SDK 埋点 / 网关访问日志

    第 4 层  业务        订单量、支付成功率、活跃用户
             看         业务健康度
             工具       业务埋点 / 数仓
```

```text
⚠️ 监控盲区通常出在第 3、4 层

    很多团队只监控了 CPU 和内存（第 1 层），
    服务挂了才发现「CPU 很低，但接口全 500」——因为没监控应用层。

    另一类盲区是「资源正常、应用正常，但业务垮了」：
    比如下单接口 200 但创建订单数是 0（下游写库失败但吞了异常）。
    这只能靠第 4 层的业务指标发现。
```

```text
四层的工具分工
    基础设施  云监控（云上）/ node_exporter（自建）
    中间件    exporter + 现成模板
    应用      SDK 埋点，暴露 /metrics
    业务      业务代码埋点，或从数据库/日志里算

⚠️ 不要指望一层工具覆盖四层
    云监控看不到应用内部，Prometheus 默认也不懂业务指标。
```

#### 1.2 三大支柱各自的职责

```text
支柱     回答什么问题        数据特点             成本
──────────────────────────────────────────────────────
Metrics  健康吗？趋势如何？  数值 + 标签，体积小  低
Logs     具体出了什么错？    文本，量大           高
Traces   慢在哪一步？        带 trace_id 的链路   中
```

```text
排查时的使用顺序（从粗到细）

    1. 告警说「错误率上来了」     → Metrics，确认影响面和开始时间
    2. 定位到某个服务或实例       → Logs，找具体报错
    3. 是哪个下游导致的慢         → Traces，顺着调用链找
    4. 回到 Metrics 确认修复效果

⚠️ 只有 Metrics
    知道「5xx 变多了」，但不知道哪个接口、什么错。告警响了但没法定位。

⚠️ 只有 Logs
    出问题才去 grep，永远在被动救火，没有趋势和预警。
```

#### 1.3 三者在 Grafana 里怎么串

```text
关联           手段                              作用
──────────────────────────────────────────────────────────────────────────────────
Metrics→Trace  Exemplars                         指标图上某个点带一条示例 trace_id
Logs→Trace     TraceID 注入日志                  日志里打 trace_id，一键跳到链路
统一标签       Service / Env / Version / Region  三类数据用同一套标签，能互相筛选
```

```text
Grafana 的 Derived fields（配置方法）
    1. 数据源 Loki → Derived fields → 新建
    2. 正则从日志里提取 trace_id：trace_id=(\w+)
    3. 内部链接指向 Tempo，URL 写 ${__value.raw}
    4. 日志行里的 trace_id 就变成了可点击的链接

⚠️ 前提是应用日志里真的打了 trace_id
    没有的话，只能靠「时间点 + 关键词」猜，分布式下几乎不可能精确关联。
```

### Grafana 配置

#### 2.1 数据源

```text
常用数据源
    Prometheus     指标
    Loki           日志
    Tempo          链路
    MySQL / PG     业务数据（做业务看板）
    CloudWatch     云监控

配置要点
    · URL 用集群内地址（http://prometheus:9090），不要用 localhost
    · 关掉 Browser access（除非确实需要浏览器直连）
    · Exemplar 要在 Prometheus 端开启 --enable-feature=exemplar-storage
```

```text
⚠️ 数据源要开「设为默认」
    新建 Panel 时不选数据源会用默认的。没设默认的话每次都要手选，
    团队协作时经常出现「我这能看、你那不能看」——其实是数据源不同。
```

#### 2.2 Panel 类型怎么选

```text
想看什么                用哪个 Panel
────────────────────────────────────
随时间变化的趋势        Time series
单个当前值（大数字）    Stat
百分比水位              Gauge
多条横向对比（可排序）  Bar gauge
明细表格（带排序筛选）  Table
分布（延迟直方图）      Heatmap
日志流                  Logs
调用链                  Traces
```

```text
⚠️ 最常见的错误：什么都用 Time series
    · 「当前 CPU 使用率」用 Stat 更直观
    · 「30 个实例的当前值对比」用 Bar gauge，排序后一眼看出异常那个
    · 「延迟分布」用 Heatmap，能看出双峰（一部分请求慢）
```

#### 2.3 模板变量

```text
变量类型
    Query       从 Prometheus 查（label_values(up, instance)）
    Interval    时间间隔（1m / 5m / 1h）
    Custom      手写选项（prod,staging,dev）
    Constant    常量

命名建议
    env / instance / namespace / pod / service —— 用有语义的名字，不要 var1/var2
```

```promql
# 变量 instance 的 Query 定义
label_values(node_uname_info, instance)

# 面板里引用
rate(node_cpu_seconds_total{instance="$instance", mode="idle"}[5m])
```

```text
⚠️ 用 $__rate_interval，不要写死 [5m]
    rate(x[$__rate_interval]) 会根据「时间范围 ÷ 采集间隔」自动算合适的窗口。
    写死 [5m] 时，把时间范围拉到 30 天，图上会出现大量空洞。
```

#### 2.4 Dashboard 设计原则

```text
一个可用的 Dashboard
    1. 顶部一行是关键指标（QPS / 错误率 / P99 延迟 / 饱和度）
    2. 按「全局 → 局部」往下排：服务 → 实例 → 依赖
    3. 每张图都有单位（别让人猜是秒还是毫秒）
    4. 告警阈值画成红线的 Reference line
    5. 用变量做筛选，不要为每个环境单独做一个 Dashboard

⚠️ 四个反模式
    · 一张图 20 条曲线（看不清异常）
    · 所有指标平铺，没有层次
    · 同一行的图时间范围不一致（没法对照）
    · 没有单位、没有图例说明
```

```text
命名和分层（团队协作时很重要）
    Folder: 按业务线分（shop / user / infra）
    Dashboard: <服务名> - <视角>（api - 概览 / api - 实例详情 / api - 依赖）
```

#### 2.5 Grafana 告警 vs Alertmanager

```text
维度        Alertmanager         Grafana Alerting
规则定义在  Prometheus rules 文件  Grafana 里或读数据源
路由能力    强（树状/抑制/静默）     中等
多数据源    只支持 Prometheus      支持 Loki / SQL
UI 体验     差，改配置要重启        好，界面直接改
可审计性    配置在 git 里，强       在 Grafana 里，弱
```

```text
怎么选
    Prometheus 为主 / 云原生    → Alertmanager（业界主流）
    多数据源 / 不想碰配置文件    → Grafana Alerting

⚠️ 不要两套同时用
    同一条告警会发两次，值班的人会疯。
```

------

### Grafana 实操

#### 3.1 常用 Dashboard（直接导入，不用自己画）

```text
Dashboard → New → Import → 输入 ID → 选数据源

常用 ID
    1860    Node Exporter Full          主机监控，最经典
    3662    Prometheus 2.0 Overview     Prometheus 自身状态
    315     Kubernetes cluster          K8s 集群总览
    6417    Kubernetes Cluster (详)      K8s 集群，指标更全
    12114   Kubernetes Deployment       单个 Deployment 的视角
    13770   Loki & Promtail             日志采集状态
    193     Docker and system monitoring 容器 + 主机
```

```text
⚠️ 导入的 Dashboard 一定要改
    · 把固定写死的 instance/job 换成变量（$instance / $env）
    · 删掉用不到的 Panel（1860 有 40 多个图，实际常用的只有 8 个）
    · 加上单位（有些社区 Dashboard 的 Y 轴没有单位）
```

#### 3.2 Panel 的四个必配项

```text
① Unit（单位）
   没配单位的话，图上显示 0.05 / 500000000，没人看得懂。
   延迟用 seconds(ms)，流量用 bytes/sec，比率用 percent(0-100)。

② Thresholds（阈值线）
   把告警阈值画成红线（如 CPU 85% 画黄线、95% 画红线）。
   看图的人一眼就能判断「现在是不是危险」。

③ Legend（图例）
   默认是完整标签（{{instance}}="{{instance}}", job="{{job}}"），又长又乱。
   改成 {{instance}} 或 {{pod}} 就够了。

④ Transformations（数据变换）
   多个数据源要合并时用（如 Zabbix + Prometheus 放一张图里对比）。
   常见：Merge / Join by field / Rename by regex。
```

#### 3.3 一个真实服务的 Dashboard 该怎么排

```text
第一行（告警和概览，4 个 Stat）
    请求速率 QPS    |  错误率 5xx    |  P95 延迟    |  实例数（健康/总数）

第二行（趋势，2 个 Time series）
    请求量 & 错误量（双 Y 轴）      |   延迟 P50/P95/P99（三条线）

第三行（资源，3 个 Time series）
    CPU 使用率（按实例）            |   内存使用率（按实例）
    网络流量（入/出）

第四行（依赖，2 个 Time series）
    DB 连接数 & 慢查询              |   Redis 命中率 & 内存

第五行（日志和链路）
    最近的错误日志（Logs Panel）      |   慢请求 Trace（Traces Panel）
```

```text
⚠️ 排序的原则是「从全局到局部」
    第 1 行回答「服务现在健康吗」，
    第 2-3 行回答「哪方面不对」，
    第 4-5 行回答「是哪个依赖/哪条链路」。

    反例：把 40 个 CPU 曲线铺满一屏，找异常要滚动半天。
```

#### 3.4 变量做多级联动

```text
场景：先选环境，再选服务，最后选实例

变量定义
    $env         Query: label_values(up, env)                  → prod / staging
    $service     Query: label_values(up{env="$env"}, service)  → 依赖 $env
    $instance    Query: label_values(up{service="$service"}, instance)

作用
    切换环境时，服务列表自动刷新；切换服务时，实例列表自动刷新。
    一套 Dashboard 覆盖所有环境，不用复制三份。
```

```text
⚠️ 变量越多，Dashboard 越难维护
    3 个变量是甜点，超过 5 个就开始互相干扰、容易选错。
```

#### 3.5 告警放在哪一层

```text
两种做法

    全部用 Alertmanager
        Prometheus 规则写死，Grafana 只看图。
        优点：规则可进 git，审计清晰。
        缺点：改规则要重启或 reload。

    全部用 Grafana Alerting
        UI 上直接配，改完立刻生效。
        优点：多数据源统一告警，产品/业务同学也能自己配。
        缺点：配置在 Grafana 里，不好版本管理。

推荐
    核心告警（服务可用性、SLO）放 Alertmanager，规则进 git。
    业务看板上的临时告警（如「今天订单量异常低」）用 Grafana Alerting。

⚠️ 同一个问题不要两处都配
    会收到两条重复告警，值班的人会疯。
```

------

### 查看 Dashboard

#### 4.1 拿到一个 K8s 大盘，先看这 5 个数

```text
30 秒内判断「现在健不健康」

    1. Pod 重启次数        是否在反复崩溃
    2. CPU / 内存使用率     是否饱和（接近 limit 了吗）
    3. 请求速率 + 错误率    用户是否受影响
    4. P95 延迟            是否变慢
    5. 磁盘使用率          是否要满

⚡ 顺序：先看「四黄金信号」那一行（延迟/流量/错误/饱和度），
   不要从头滚到尾找异常。
```

```text
⚠️ 三个读盘误区

1. 一上来就滚动找异常
   大盘是「分层」的：第一行是结论，往下才是原因。
   先看第一行有没有红，再往下钻。

2. 只看当前值，不看趋势
   CPU 现在 60% 看着正常，但半小时前是 20%，
   斜率比绝对值更重要。

3. 只看一台实例
   「这台 CPU 90%」不可怕，「所有实例都在 90%」才可怕。
   大盘上按 instance 分组的图，要看是单点还是全局。
```

#### 4.2 从大盘到定位的三步

```text
Step 1  确认影响面
    是单实例、单服务，还是全站？
    看错误率和延迟是「一个尖峰」还是「持续上升」

Step 2  缩小到对象
    按 service / namespace / instance 逐层筛选
    找到那条异常的曲线，看它什么时候开始变

Step 3  转到下钻页面
    大部分大盘都有「点击某个服务 → 跳到该服务详情」的链接
    或者从 Exemplar / 日志跳到具体 trace
```

#### 4.3 大盘应该有哪些层

```text
一个团队通常有三级大盘

    集群大盘    整个 K8s 集群：节点、Pod 总数、资源水位
    服务大盘    单个服务：RED 指标 + 依赖健康
    实例大盘    单台机器 / 单个 Pod：资源 + 进程

⚠️ 不要做成一个「万能大盘」
    40 个 Panel 铺满一屏，找异常要滚半天。
```

