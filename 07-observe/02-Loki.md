> Loki 采集日志数据（Logs）：离散的文本事件记录，包含详细的上下文。
> 信息最丰富，但量大、成本高，适合排查具体错误。
>
> 覆盖：Loki 的设计思想、Promtail 配置、LogQL、日志告警、成本控制。

------

### 概念

```text
一句话
    一个「只给标签建索引、日志内容不建索引」的日志聚合系统。

核心设计（这是它和 ELK 最大的区别）
    · 只索引标签（job / instance / namespace / pod / container）
    · 日志正文压缩后存对象存储，不建倒排索引
    · 查询时先按标签缩小范围，再在范围内做全文扫描

带来的结果
    优点  存储成本比 ES 低一个数量级，运维简单
    缺点  全文搜索比 ES 慢，不能做复杂的全文索引查询
```

```text
和 ELK 的对比
维度            Loki                    ELK（Elasticsearch）
索引            只索引标签              全文倒排索引
存储成本        低                      高（通常是 Loki 的 5-10 倍）
全文搜索        慢（顺序扫描）           快
资源占用        低                      高（JVM 堆 + 磁盘）
运维复杂度      简单                    复杂（分片、副本、生命周期）
适合            云原生日志、成本敏感      需要复杂全文检索的场景
```

```text
⚠️ 最重要的一条使用原则
    标签一定要设计好。Loki 的查询性能完全取决于标签能不能把范围缩小。

    标签设计得好：{namespace="prod", app="api", level="error"}  → 只扫几 MB
    标签设计得差：{job="varlogs"} 然后 |= "error"              → 扫描几十 GB
```

#### Loki 的四个组件

```text
组件            职责
─────────────────────────────────────────────────────────────────
distributor     接收 Promtail 推来的日志，按 hash 分发到 ingester
ingester        在内存里攒日志，攒成 chunk 后写入存储
querier         执行 LogQL 查询，从 ingester 和存储里取数据
query-frontend  查询的排队、拆分、缓存（大集群才需要）
```

```text
⚠️ Loki 是推模型，Prometheus 是拉模型
    Prometheus  → 主动去 Target 抓
    Loki        → 等 Promtail/客户端 推过来

    所以 Loki 没有 target 页面，看采集状态要去 Promtail 那边看。
```

------

### Promtail 配置

```yaml
# 服务端配置（Promtail 自身的 HTTP 服务，用于健康检查等）
server:
  http_listen_port: 9080   # Promtail 对外暴露的 HTTP 端口
  grpc_listen_port: 0      # gRPC 端口，0 表示随机分配（一般无需改动）

# 记录 Promtail 已读取文件位置的文件，避免重启后重复采集
positions:
  filename: /tmp/positions.yaml

# 要推送日志的 Loki 服务地址
clients:
  - url: http://loki:3100/loki/api/v1/push   # Loki 的 push 接口地址

# 采集配置，可以配置多个 job
scrape_configs:
  # 示例 1：采集本地系统日志文件
  - job_name: system
    static_configs:
      - targets:
          - localhost                 # 目标地址（本地文件采集时一般写 localhost）
        labels:
          job: varlogs                # 自定义标签，用于在 Loki 中查询
          host: my-server             # 主机名标签
          __path__: /var/log/*.log    # 要采集的日志文件路径，支持通配符

  # 示例 2：采集 Docker 容器日志（通过 Docker 服务发现）
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock   # Docker socket 地址
        refresh_interval: 5s                # 容器列表刷新间隔
    relabel_configs:
      # 只采集运行中的容器
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'container_name'
      # 用容器名作为 job 标签
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'job'
      # 采集容器日志的实际路径
      - source_labels: ['__meta_docker_container_log_stream']
        target_label: 'stream'
```

```text
三个配置块的作用
    server       Promtail 自己的 HTTP 服务，访问 /metrics 看它自身的状态
    positions    记录「每个文件读到哪一行」。删掉会导致重启后全量重采
    clients      推给谁（可以配多个 Loki，做双写）

⚠️ positions 文件必须持久化
    放在容器里不挂卷，容器重启后 positions 丢失，
    会把所有日志重新推一遍，导致 Loki 里出现大量重复。
```

```text
⚠️ relabel_configs 里的 regex: '/(.*)'
    Docker 的容器名在元数据里带前导斜杠（/my-container），
    这个正则就是去掉斜杠。不加的话标签值会是 /my-container 而不是 my-container。
```

### 采集 Kubernetes 日志

```yaml
# K8s 场景用 kubernetes_sd_configs，Promtail 以 DaemonSet 部署
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: ['__meta_kubernetes_namespace']
        target_label: namespace
      - source_labels: ['__meta_kubernetes_pod_name']
        target_label: pod
      - source_labels: ['__meta_kubernetes_pod_container_name']
        target_label: container
      - source_labels: ['__meta_kubernetes_pod_label_app']
        target_label: app
      - source_labels: ['__meta_kubernetes_pod_node_name']
        target_label: node
```

```text
常用标签（决定了查询体验）
    namespace / pod / container / app / node

生产建议
    · 一定要加 app 或 workload 标签（用 pod 名查会疯，因为每次重建名字都变）
    · 敏感命名空间的日志用 action: drop 丢掉
```

------

### LogQL

#### 3.1 标签过滤

```bash
# 按标签精确过滤
{job="varlogs", filename="/var/log/syslog"}

# 正则匹配
{job!="varlogs"}                      # 不等于
{filename=~"/var/log/.*\\.log"}       # 正则匹配
{filename!~".*syslog.*"}              # 正则不匹配
```

```text
⚠️ 标签选择器不能用 {job=~".*"} 这种全匹配
    Loki 会拒绝执行（报错：queries require at least one regexp or equality matcher
    that does not have an empty-compatible value）。

    原因：全匹配等于要扫全部数据，性能上不允许。
    至少给一个非空的等值条件。
```

#### 3.2 行过滤

```bash
{job="varlogs"} |= "error"        # 包含 error
{job="varlogs"} != "debug"        # 排除 debug
{job="varlogs"} |~ "timeout|refused"     # 正则匹配
{job="varlogs"} !~ "healthcheck|ping"    # 正则排除

# 多个条件组合（过滤性最强的放前面）
{job="varlogs"} |= "error" != "timeout" !~ "connection reset"
```

```text
过滤顺序很重要
    |= 是「包含」，走的是字节匹配，很快
    |~ 是正则，慢得多

    所以：先用 |= 把范围缩小，再用 |~ 精筛。
    写反了（先正则）会让每条日志都跑一遍正则。
```

#### 3.3 解析日志格式

```bash
# JSON 解析（最常见）
{job="app"} | json

# 解析后按字段过滤
{job="app"} | json | level="error"
{job="app"} | json | status >= 500

# logfmt 解析（key=value 格式）
{job="app"} | logfmt

# 正则解析（带命名分组）
{job="nginx"} | regexp `(?P<ip>\S+) - - \[(?P<time>[^\]]+)\]`

# pattern 解析（比正则快，用 <字段名> 占位）
{job="nginx"} | pattern `<_> - - <_> "<method> <path> <_>" <status> <_>`

# 重写输出
{job="app"} | json | line_format "{{.level}} {{.msg}}"
```

```text
解析方式的性能排序
    json / logfmt  >  pattern  >  regexp

能用 json 就别用 regexp，能用 pattern 就别用 regexp。
```

#### 3.4 指标查询（把日志转成指标）

```bash
# 每秒日志行数
rate({job="varlogs"}[5m])

# 按 filename 分组
sum by (filename) (rate({job="varlogs"}[5m]))

# 时间窗口内的总行数
count_over_time({job="varlogs"} |= "error" [1h])

# 按日志里的字段分组（先解析再聚合）
sum by (level) (count_over_time({job="app"} | json [5m]))

# 把某个字段当数值做聚合（unwrap）
quantile_over_time(0.95, {job="app"} | json | unwrap duration [5m])
```

```text
⚠️ unwrap 的用途
    日志里有个 duration=123 的字段，unwrap 之后就能像指标一样算分位数、平均值。
    这是把「应用日志」变成「类指标数据」的关键能力。
```

------

### 成本控制

```text
日志成本 = 采集量 × 存储时长 × 索引开销

三个方向
    1. 采集侧过滤
       只采 error/warn，info 级别不采或降采样

    2. 保留策略分层
       热数据 7 天（可查）→ 温数据 30 天（对象存储）→ 之后删除

    3. 标签精简
       标签越多，索引越大。不要给每条日志加 request_id 这类唯一值。
```

```text
⚠️ 日志量暴涨的四个常见原因
    · access log 全量采集（每秒几万条）
    · 应用里有死循环在刷错误日志
    · 采集器把 .git / node_modules 里的文件也收了
    · 调试日志忘了关（debug 级别打到生产）
```

------

### 日志查询实战

#### 5.1 线上报错，怎么在 Loki 里定位

```text
Step 1  确定范围
    哪个服务？大致什么时间点？
    来源：告警内容、Grafana 大盘的异常点、用户反馈的时间

Step 2  缩小标签（这一步最影响性能）
    {namespace="prod", app="api"}
    ⚠️ 不要只写 {job="varlogs"} 然后全文搜

Step 3  限定时间窗口
    Grafana 右上角选时间范围，先取前后 5 分钟
    ⚠️ 时间范围开太大（比如 24 小时），查询会超时

Step 4  关键字过滤
    {namespace="prod", app="api"} |= "error"
    再逐步加：|= "timeout"、!= "healthcheck"

Step 5  解析后按字段筛
    {namespace="prod", app="api"} | json | level="error" | status >= 500

Step 6  找 trace_id 跳链路
    日志里应该有 trace_id，在 Grafana 里配了 Derived fields 就能一键跳转
```

```text
⚠️ 一个实用的判断
    如果「按标签缩小后还是查不动」，说明标签设计有问题。
    Loki 的性能完全取决于标签能不能把范围缩小到几十 MB。
```

#### 5.2 查不到日志怎么办

```text
按顺序排查

1. 标签对不对
   在 Grafana 的 Explore 里先只写 {namespace="prod"}，
   看返回的标签列表里有没有你要的 app。

2. 时间范围对不对
   服务器时区和你的浏览器时区不一致，会差 8 小时。

3. 采集器在工作吗
   Promtail 的 /metrics 里看 promtail_sent_entries_total 有没有增长。

4. 日志真的没有吗
   先去机器上 tail -f 看一眼，确认应用在打日志。

5. 是不是被过滤掉了
   Promtail 的 pipeline_stages 里可能有 drop 规则。
```

```text
⚠️ 最常见的两个原因
    · 标签写错（app 名字和实际的不一致）
    · 时间范围选错（时区问题）
```

#### 5.3 日志查询的三个习惯

```text
1. 先在 Explore 里试，确认能看到数据，再做成 Panel
2. 查的时候从窄到宽：先精确标签，查不到再放宽
3. 把常用的查询存成 Favorites，别每次重写
```

