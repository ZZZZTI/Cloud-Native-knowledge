> Alertmanager：Prometheus 生态里负责「告警怎么发、发给谁」的组件。
> 覆盖：职责边界、最小配置、路由与分组、抑制、静默、告警规则怎么写、告警收不到怎么查。

------

### 一、核心概念

```text
⚠️ 告警规则不写在 Alertmanager 里（最容易被误解的一点）

    规则写在 Prometheus 的 rule_files 指向的 rules/*.yml 里，由 Prometheus 评估；
    命中后把告警推给 Alertmanager。

    Alertmanager 只负责：去重、分组、抑制、静默、路由、通知。

分工
    Prometheus     定义「什么算异常」（expr + for）
    Alertmanager   决定「异常了通知谁、怎么通知、多久通知一次」
```

```text
在告警链路里的位置

    Exporter / 应用
         │ 指标
         ▼
    Prometheus ──评估 rules──> 告警（Firing）
         │                        │
         │                        ▼
         │                  Alertmanager
         │                  去重 / 分组 / 抑制 / 静默 / 路由
         │                        │
         ▼                        ▼
    Grafana（看板）         邮件 / 企微 / 钉钉 / Webhook
```

```text
状态流转
    Prometheus 侧：Inactive → Pending → Firing
        Pending  已满足条件，但还没到 for 的时长
        Firing   持续够久了，推给 Alertmanager

    Alertmanager 侧：active → resolved
        resolve_timeout 内没再收到同名告警，判定为已恢复
```

------

### 二、最小可用配置

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: 'default'
  group_by: ['alertname']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: 'default'
    email_configs:
      - to: 'oncall@example.com'
        send_resolved: true
```

```text
五个时间参数
    resolve_timeout    多久没再收到这条告警，就认为已恢复（默认 5m）
    group_wait         第一批告警攒多久再发（默认 30s）
    group_interval     同一组里有新告警时，多久发一次（默认 5m）
    repeat_interval    一直没恢复时，多久重复提醒（默认 4h）
```

```text
配 email 需要的全局项
    global:
      smtp_smarthost: 'smtp.example.com:465'
      smtp_from: 'alertmanager@example.com'
      smtp_auth_username: 'alertmanager@example.com'
      smtp_auth_password: 'xxxx'
      smtp_require_tls: true

⚠️ 密码不要明文提交进 git
   用挂载的 secret 文件或环境变量注入，文件权限设成 600。
```

------

### 三、路由与分组

#### 3.1 路由树

```yaml
route:
  receiver: default                  # 兜底接收器
  group_by: [alertname, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

  routes:
    # 紧急的走电话
    - matchers: [severity="critical"]
      receiver: phone
      group_wait: 10s

    # 业务告警走业务群
    - matchers: [team="backend"]
      receiver: wechat-backend

    # 测试环境只发邮件
    - matchers: [env="test"]
      receiver: email-only
```

```text
⚠️ 三条路由规则

1. 从上往下匹配，命中即停
   除非写 continue: true，否则第一条匹配后就不再往下走。

2. 子路由继承父路由的配置
   group_wait 等参数在子路由里不写，就继承父路由的。

3. matchers 是新语法
   matchers: [severity="critical"]     新（0.22+）
   match:    {severity: "critical"}    旧，仍可用但不推荐
```

#### 3.2 分组（group_by）

```text
作用
    把「同一个问题的多条告警」合成一条通知。

选择                             效果                   适合
──────────────────────────────────────────────────────────────
group_by: [alertname]            100 台机器挂 = 1 条    推荐
group_by: [alertname, instance]  100 台机器挂 = 100 条  灾难
group_by: [alertname, service]   按服务分组             微服务
```

```text
⚠️ group_by 是降噪的第一道关口
    选太细 → 刷屏；选太粗 → 一条通知里混了不同问题，看不出重点。
    实践中从 [alertname] 开始，觉得信息不够再加维度。
```

#### 3.3 三个时间参数怎么调

```text
group_wait
    第一批告警攒多久再发。
    ⚠️ 太短：同一次故障的 20 条告警会被拆成好几批发出去
    ⚠️ 太长：故障发生了还在等，延迟通知
    经验值：30s 够用，紧急路由可以调到 10s。

group_interval
    同一组里又来了新告警，多久发一次。
    经验值：5m。

repeat_interval
    一直没恢复，多久重复提醒。
    ⚠️ 太长：值班的人换了班不知道还在故障
    ⚠️ 太短：一小时提醒 10 次，没人再看
    经验值：critical 1h，warning 4h。
```

------

### 四、抑制（inhibit）

```text
作用
    A 发生时，B 就算触发也不发。
    典型：上游挂了 → 下游必然是红的 → 只发上游那条。
```

```yaml
inhibit_rules:
  # 节点挂了，压制这台机器上的所有 warning
  - source_matchers: [alertname="NodeDown"]
    target_matchers: [severity="warning"]
    equal: [instance]

  # 主库故障，压制从库延迟告警
  - source_matchers: [alertname="MySQLMasterDown"]
    target_matchers: [alertname="MySQLReplicaLag"]
    equal: [cluster]
```

```text
三个字段缺一不可
    source_matchers   「谁触发了抑制」
    target_matchers   「谁被抑制」
    equal             「哪些标签相同时才抑制」

⚠️ equal 不写等于「全局抑制」
    不写的话，任何 NodeDown 都会抑制所有 warning，
    不管你写的是哪台机器。这是最危险的配置错误。
```

```text
⚠️ 没配抑制的后果
    一台机器宕机，触发 20 条告警（CPU、内存、磁盘、服务不可用、探活失败...），
    值班的人淹没在噪音里，真正的根因被埋没。
```

------

### 五、静默（silence）

```text
什么时候用
    · 计划内变更（发版、扩容、迁移）
    · 已知问题的临时压制

怎么用
    Alertmanager UI → New Silence
        填 matcher（如 service="api"）
        填起止时间
        填备注（为什么静默、谁创建的）
```

```text
⚠️ 三条纪律
    1. 必须写截止时间
       永久静默等于永久失聪。

    2. 必须写原因和创建人
       三个月后没人知道当时为什么静默。

    3. 静默到期前要有人复查
       问题没解决的话，要么续期要么真的去修。
```

```text
静默 vs 抑制（面试可能问）
    静默    人为的、有时间范围的、针对特定 matcher
    抑制    规则的、自动的、基于「另一个告警是否在 firing」
```

------

### 六、告警规则怎么写

```yaml
groups:
  - name: api.rules
    rules:
      - alert: ApiHighErrorRate          # ① 名字：一眼看懂是什么问题
        expr: |                          # ② 表达式：什么条件算异常
          sum(rate(http_requests_total{code=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m]))
          > 0.05
        for: 5m                          # ③ 持续时长
        labels:
          severity: critical             # ④ 标签：决定 Alertmanager 怎么路由
          team: backend
        annotations:
          summary: "接口错误率 {{ $value | humanizePercentage }}"
          runbook_url: "https://wiki/runbook/api-error"
```

```text
labels 里的两个键直接决定 Alertmanager 的行为
    severity    路由用（critical 走电话，warning 走群）
    team        路由用（backend 走业务群，infra 走基础群）

⚠️ 不要在 labels 里塞太多东西
    labels 是告警的身份，会影响去重和分组；详细说明放 annotations。
```

```text
for 的取值经验
    存活类（实例/进程）     1m         服务已经没了，要快
    错误率 / 延迟          2m ~ 5m     过滤瞬时抖动
    资源类（CPU/内存）     5m ~ 10m    资源高不等于故障
    容量类（磁盘将满）     30m ~ 1h    变化慢，不需要急

⚠️ 不写 for 等于 for: 0
    一次采集抖动就告警，一天能响几十次，最后没人看。
```

```text
annotations 必须写三项
    summary       一句话说清「什么出了问题」
    description   加上关键数值和持续时间
    runbook_url   第一步该干什么

⚠️ 不要写「出问题了，请检查」
    值班的人还是得从头查。要写清看哪个看板、查哪台机器。
```

```promql
# ✅ 有问题时有值，没问题时结果为空
up{job="node"} == 0
sum(rate(http_requests_total{code=~"5.."}[5m])) > 0

# ❌ 永远有值，会一直告警
up
rate(http_requests_total[5m])
```

```text
原理
    Prometheus 的规则是「表达式返回非空结果就进入 Pending」，
    所以必须写成「只有异常时才返回数据」。

常见错误
    up == 0     ✅ 正确（实例挂了才返回）
    up == 1     ❌ 反了，这是「正常时告警」
    up          ❌ 永远有值
```

------

### 七、告警收不到怎么查

```text
按链路逐段查

1. Prometheus 侧
   打开 /alerts 页面，状态是 Firing 吗？还是卡在 Pending（for 没到）？

2. 推给 Alertmanager 了吗
   curl http://alertmanager:9093/api/v2/alerts
   能看到这条告警吗？

3. Alertmanager 页面
   打开 /#/alerts，能看到吗？
   状态是 active 还是 suppressed（被抑制了）？

4. 路由对不对
   这条告警的 labels，能匹配到某个 route 的 matchers 吗？
   不匹配任何 route 就走默认 receiver（可能是个没人看的邮箱）。

5. 被拦了吗
   看 /#/silences 有没有匹配的静默；
   看 inhibit_rules 的 source 是否正在 firing。

6. 通知渠道
   receiver 的日志里有没有 error。
```

```text
⚠️ 最常见的三个原因
    1. 路由匹配不上 → 落到默认 receiver
    2. 被抑制规则压掉 → suppressed，不报错但静默
    3. webhook 地址不通 → 日志有 error，但页面看起来正常
```

```Shell
# 改完配置，先校验再 reload
amtool check-config /etc/alertmanager/alertmanager.yml
curl -X POST http://localhost:9093/-/reload

# 看日志
docker logs alertmanager --tail 50
```

```text
⚠️ 两个静默失败的点
    1. 配置改了但没 reload → 还是旧的，不报错
    2. 路由逻辑写错但语法没问题 → 落到默认 receiver，不报错

    amtool check-config 能发现语法错误，但发现不了「逻辑写错」。
    逻辑问题只能靠实际发一条告警验证。
```

------

### 八、告警重复发怎么办

```text
原因排序
    1. 路由写了 continue: true 又没控制好，命中多个 receiver
    2. repeat_interval 太短
    3. group_by 太细，同一问题分成多组
    4. Prometheus 多副本，各自推了一份
```

```text
⚠️ Prometheus 双副本的坑
    两个 Prometheus 都配了同一个 Alertmanager，
    同一条告警会被推两次，Alertmanager 会按 fingerprint 去重；
    但如果 replica 标签不同，指纹就不同，就变成了两条告警。

    解法：external_labels 里加 replica，
    或者干脆只在主副本上开告警规则。
```

### 九、一套完整的告警规则

#### 目标

```text
主机 + 容器 + 应用三层都有告警，且每一层只告警「用户真正受影响」的情况。
```

#### 主机层

```yaml
groups:
  - name: host.rules
    rules:
      - alert: HostDown
        expr: up{job="node"} == 0
        for: 1m
        labels: { severity: critical }

      - alert: HostHighCpu
        expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
        for: 5m
        labels: { severity: warning }

      - alert: HostHighMemory
        expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 90
        for: 5m
        labels: { severity: warning }

      - alert: HostDiskFull
        expr: |
          (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
             / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100 > 85
        for: 10m
        labels: { severity: critical }

      - alert: HostDiskWillFillIn4h
        expr: |
          predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[1h], 4*3600) < 0
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.instance }} 磁盘预计 4 小时内写满"
```

```text
⚠️ 最后那条 predict_linear 比「使用率 > 85%」更有价值
    使用率 50% 但每小时涨 10%，比使用率 85% 但稳定不变的更危险。
    预测型告警能提前几小时给你处理时间。
```

#### 容器层

```yaml
groups:
  - name: container.rules
    rules:
      - alert: PodCrashLooping
        expr: |
          increase(kube_pod_container_status_restarts_total[15m]) > 3
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} 反复重启"

      - alert: PodNotReady
        expr: |
          sum by (namespace, pod) (kube_pod_status_ready{condition="true"}) == 0
        for: 10m
        labels: { severity: warning }

      - alert: ContainerOOMKilled
        expr: |
          kube_pod_container_status_last_terminated_reason{reason="OOMKilled"} == 1
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.pod }} 因 OOM 被杀，检查 memory limit"

      - alert: DeploymentReplicasMismatch
        expr: |
          kube_deployment_spec_replicas != kube_deployment_status_replicas_available
        for: 15m
        labels: { severity: warning }

      - alert: NodeNotReady
        expr: kube_node_status_condition{condition="Ready",status="true"} == 0
        for: 5m
        labels: { severity: critical }
```

```text
⚠️ PodCrashLooping 用 increase() 而不是直接看 status
    容器重启是一个 counter，要看「15 分钟内涨了多少」。
    直接判断「重启次数 > 3」会把历史上重启过的都算上，永远在告警。
```

#### 应用层

```yaml
groups:
  - name: app.rules
    rules:
      - alert: HighErrorRate
        expr: |
          sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
          /
          sum by (service) (rate(http_requests_total[5m]))
          > 0.05
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "{{ $labels.service }} 5xx 占比 {{ $value | humanizePercentage }}"

      - alert: HighLatency
        expr: |
          histogram_quantile(0.95,
            sum by (le, service) (rate(http_request_duration_seconds_bucket[5m]))
          ) > 1
        for: 10m
        labels: { severity: warning }

      - alert: NoTraffic
        expr: sum by (service) (rate(http_requests_total[10m])) == 0
        for: 10m
        labels: { severity: critical }
        annotations:
          summary: "{{ $labels.service }} 10 分钟无请求，服务可能已挂"
```

```text
⚠️ NoTraffic 这条最容易被忽略但很重要
    「没有请求」比「有错误」更严重 —— 可能是服务挂了、LB 摘了、
    或者上游全挂了。用 == 0 判断，比 > 阈值 更早发现问题。

⚠️ 应用层告警的阈值要按业务定
    内部服务 5% 错误率可能已经不可接受，
    第三方 API 代理服务 5% 可能还算正常。
```

#### 分层验证

```Shell
# 主机层：打满 CPU
docker run --rm -d polinux/stress stress --cpu 8 --timeout 300s

# 容器层：让 Pod 反复重启
kubectl -n shop patch deploy api -p '{"spec":{"template":{"spec":{"containers":[{"name":"api","image":"nginx:broken"}]}}}}'

# 应用层：制造 5xx
# 在应用里加一个会抛异常的接口，然后用 ab 打
ab -n 10000 -c 100 http://api.example.com/boom
```

```text
⚠️ 验证的标准是「告警到达了正确的人，并且内容能看懂」
    不是「Prometheus 里变成 Firing 了」。
    后者只能证明规则写对了，证明不了链路通。
```

------
