> Ansible 是一个开源的自动化配置管理和应用部署工具，通过 SSH 和无代理（agentless）方式批量管理服务器，常用于运维自动化和基础设施即代码。
>

------

### inventory.ini(管理的主机清单)

```ini
# 第一个组
[webservers]
web1 ansible_host=Web1服务器IP ansible_user=root [ansible_port=22]
web2 ansible_host=Web2服务器IP ansible_user=root
# 第二个组
[dbservers]
db1 ansible_host=数据库服务器IP ansible_user=root

# 定义父组，包含子组
[web_servers:children]
webservers
dbservers

# 组内变量
[webservers:vars]
ansible_user=deploy
ansible_python_interpreter=/usr/bin/python3.12

[dbservers:vars]
ansible_user=dbadmin
ansible_python_interpreter=/usr/bin/python3.11

# 所有主机的通用变量
[all:vars]
ansible_ssh_private_key_file=~/.ssh/id_rsa
ansible_python_interpreter=/usr/bin/python3.12
ansible_user=ops

# 范围写法（批量机器不用一条条写）
[workers]
worker-[01:50].example.com

[db]
db-[a:f].example.com

# 单台主机的连接参数
[legacy]
old-01 ansible_host=10.0.9.1 ansible_port=2222 ansible_ssh_private_key_file=~/.ssh/legacy
```

### ansible.cfg(配置文件)

```ini
[defaults]
# 主机清单文件
inventory = inventory.ini
# SSH 连接超
timeout = 30
# 禁用主机密钥检查
host_key_checking = False
# 显示警告
display_warnings = False
# Python 解释器路径
interpreter_python = /usr/bin/python3.12
# 日志文件
log_path = ./ansible.log
# 并行进程数
forks = 5
retry_files_enabled = False        # 默认生成 .retry 文件，一般关掉
stdout_callback     = yaml         # 输出改成 yaml，可读性大幅提升
callbacks_enabled   = profile_tasks # 每个任务耗时（找慢任务）
roles_path          = ./roles
library             = ./library    # 自定义模块
collections_paths   = ./collections
deprecation_warnings = False

# 使用更快的SSH连接方式
[ssh_connection]
pipelining       = True
control_path     = /tmp/ansible-%%h-%%p
ssh_args         = -o ControlMaster=auto -o ControlPersist=60s -o PreferredAuthentications=publickey
control_path_dir = ~/.ansible/cp

[privilege_escalation]
become          = True
become_method   = sudo
become_user     = root
become_ask_pass = False            # True 则每次问 sudo 密码
```

### playbook.yml(可重复执行的文件)

```yaml
---
- name: playbook1             # 描述这个Play要做什么
  hosts: webservers           # 目标主机组
  become: yes                 # 是否提权（sudo）
  gather_facts: yes           # 在任务前自动执行 setup 模块
  # 定义变量  vars_files/vars_prompt->外部变量文件/交互式变量
  vars:                      
    app_port: 8080
  # 引入roles
  roles:                      
    - role: nginx
      vars:                   # 给role传递变量
        nginx_port: 8080
        nginx_server_name: example.com
  # 任务列表（核心）  pre_tasks/post_tasks->前置任务/后续任务
  tasks:                      
    - name: 任务描述
      模块名:
        参数: 值
    - name: 另一个任务
      模块名:
        参数: 值
  # 触发器（只有任务变更时才执行）
  handlers:                   
    - name: 重启Nginx
      systemd:
        name: nginx
        state: restarted


执行顺序：pre_tasks → roles → tasks → post_tasks → handlers
  
# 使用变量
"应用 {{ app_name }} 运行在端口 {{ app_port }}"
# Facts（自动收集的主机信息）
"CPU核心数 {{ ansible_processor_cores }}"
# Register（保存任务的结果
register: hostname_result


# 控制流
when: ansible_os_family == "Debian"    # 条件
  loop:                                # 循环
    - nginx
    - mysql-server
    - python3
    - git

# 模块：
setup    filter过滤
debug    msg/var打印
assert   that断言验证
file     path路径/state创建的类型/owner,group设定/mode权限
copy     src/dest路径/content内容
template 
fecth    flat
stat
systemd  enable:yes开机自启
user
# 参数:值
path/src/dest: /usr/bin/python3 # 路径
tags: [nginx, install]   # 标记
force:yes  # 强制操作
backup:yes # 备份
recurse:yes# 递归
state:file/directory/link/hard/touch/absent# 创建普通文件/目录/软链接/硬链接/空文件/删除[file]
state:present/absent/latest                # 安装/卸载/更新到最新版[apt]
state:started/stopped/reloaded/restarted   # [systemd]
```

### playbook常用模块

```text
分组         模块              用途
──────────  ────────────────  ──────────────────────────────────────────
文件         copy              复制文件或内容，带 owner/group/mode
            template          Jinja2 渲染后复制（配置模板必用）
            file              改属性：建目录/权限/属主/软链/删除
            lineinfile        按行改配置：匹配到就替换，没有就追加
            blockinfile       插入或更新一整段（带标记，可重复执行）
            replace           正则替换文件内容
            fetch             从被控端拉文件回控制端
            synchronize       rsync 同步目录（大批量文件比 copy 快）
            unarchive         解压 tar/zip 到目标目录
            stat              取文件状态（判断是否存在、大小、mtime）

包管理       dnf / yum         RHEL 系
            apt               Debian 系
            package           通用（按 ansible_os_family 自动选 yum 或 apt）
            pip               Python 包

服务         systemd           启停 / 开机自启 / daemon_reload
            service           通用服务管理（老系统兼容）

系统         user / group      用户与组
            authorized_key    下发 SSH 公钥
            hostname          设置主机名
            timezone          设置时区
            cron              管理定时任务（比手写 crontab 幂等）
            mount             挂载并写入 /etc/fstab
            parted            分区
            lvg / lvol        LVM 卷组 / 逻辑卷
            selinux           SELinux 模式与策略
            firewalld         防火墙规则

命令         command           执行命令（不走 shell，无管道/重定向/变量展开）
            shell             走 /bin/sh（支持管道，但失去幂等性）
            raw               不走 Python（被控端还没装 Python 时用它）
            script            把本地脚本传过去执行

网络         uri               调 HTTP 接口（健康检查、告警通知）
            get_url           下载文件
            git               拉代码仓库

数据/调试    setup             收集 facts
            debug             打印变量（排障第一招）
            assert            断言校验
            set_fact          定义或覆盖变量
            fail              主动失败并给消息
            wait_for          等端口/文件/连接就绪
```

```text
面试答题模板（问「你常用哪些模块」时按这个结构答）
    文件   copy / template / file / lineinfile
    包     dnf 或 apt，跨发行版用 package
    服务   systemd
    用户   user / authorized_key
    定时   cron
    命令   优先 command，必须管道才用 shell
    接口   uri
    排障   setup + debug
```

### playbook语法：when

```yaml
# ---- 1. 按系统区分 ----
- name: RHEL 系专用
  dnf: { name: httpd, state: present }
  when: ansible_os_family == "RedHat"

- name: 版本判断
  shell: echo "new"
  when: ansible_distribution_major_version | int >= 8

# ---- 2. 变量是否存在（避免 undefined 报错，最常用）----
  when: my_var is defined
  when: my_var is not defined

# ---- 3. 布尔开关（字符串 "false" 也是真值，必须 | bool）----
  when: enable_nginx | bool
  when: not skip_firewall | default(false) | bool

# ---- 4. 主机是否在某个组 ----
  when: "'webservers' in group_names"
  when: inventory_hostname in groups['dbservers']

# ---- 5. 基于 register 的结果 ----
  when: result.rc != 0
  when: result.stdout is search('running')
  when: result is changed

# ---- 6. 多条件组合 ----
  when:
    - ansible_os_family == "RedHat"
    - ansible_distribution_major_version | int >= 8
    - enable_nginx | bool
```

```text
⚠️ 三个坑
    1. when 里不要写 {{ }}：when 本身就是表达式，写了会有 warning
    2. 字符串 "false" / "no" 是真值，开关变量一定加 | bool
    3. 多个条件写成列表是「and」关系，不是「or」；要 or 得显式写 or
```

```yaml
# register 的常用字段
- name: 查服务状态
  command: systemctl is-active nginx
  register: r
  changed_when: false          # 查询类命令不算变更

# r.rc         退出码
# r.stdout     标准输出
# r.stderr     标准错误
# r.changed    是否 changed
# r.failed     是否失败
# r.stdout_lines  按行拆成列表

# loop 的常用控制
- name: 批量建用户
  user: { name: "{{ item.name }}", groups: "{{ item.groups }}" }
  loop: "{{ users }}"
  loop_control:
    label: "{{ item.name }}"   # 输出只显示名字，不刷屏
    pause: 1                   # 每个之间停 1 秒
  when: item.enabled | default(true) | bool

# facts 最常用的几个变量
# ansible_hostname                     主机名
# ansible_default_ipv4.address         默认网卡 IP
# ansible_os_family                    RedHat / Debian
# ansible_distribution_major_version   8 / 9
# ansible_memtotal_mb                  总内存
# ansible_processor_vcpus              vCPU 数
```

### Jinja2模版(动态生成配置文件)

```conf
# templates/nginx.conf.j2
user {{ nginx_user | default('www-data') }};
worker_processes {{ ansible_processor_cores * 2 }};
pid /run/nginx.pid;

events {
    worker_connections {{ worker_connections | default(1024) }};
}

http {
    server {
        listen {{ app_port | default(80) }};
        server_name {{ server_name | default('_') }};
        root /var/www/{{ app_name }};
        
        location / {
            try_files $uri $uri/ /index.html;
        }
    }
}
```

### 架构

```Shell
基础概念
Ansible 是什么：开源自动化运维工具，用于配置管理、应用部署、任务执行。基于 Python，无 Agent，通过 SSH 通信。
核心特点：无 Agent、SSH 连接、YAML 编写、幂等性、模块化、简单易学。
和其他工具区别：比 Puppet、Chef 轻量无 Agent；比 SaltStack 简单；比 Shell 脚本规范、幂等、可复用。


核心组件
Inventory：主机清单，定义被管理主机，可分组，默认 /etc/ansible/hosts。
Playbook：YAML 剧本，定义任务序列，是核心。
Module：模块，执行具体操作。
Task：任务，调用模块的最小单元。
Role：角色，把任务、变量、文件、模板组织成可复用结构。
Handler：处理器，被 notify 触发，任务 changed 时执行，常用于重启服务。
Variable：变量。
Fact：Ansible 自动收集的被控端信息。
Template：Jinja2 模板，动态生成配置文件。

幂等性
多次执行同一任务结果一致，不会重复改变状态。靠模块内部判断当前状态，只在需要时改变。好处是安全可重复。

Inventory
INI 或 YAML 格式，中括号定义组，可设主机变量和组变量。
常用变量：ansible_host、ansible_port、ansible_user、ansible_password、ansible_ssh_private_key_file。
动态 Inventory：从云平台或 CMDB 动态获取

Playbook 结构
每个 play 含 hosts、become、vars、tasks、handlers、roles。
hosts 目标主机，become 提权，vars 变量，tasks 任务列表，handlers 处理器，roles 引用角色。

错误处理
ignore_errors 忽略错误，failed_when 自定义失败，changed_when 自定义 changed，block、rescue、always 错误块，retries、until 重试。

性能优化
pipelining 减少 SSH 连接，facts 缓存，strategy free 并行，加大 forks，async 异步，关闭 gather_facts，SSH 长连接 ControlPersist。
```


### 问答

```text
Q1  Ansible 为什么不需要装 agent？
    A  基于 SSH + 被控端已有的 Python。控制节点把模块临时推到被控端执行，跑完删除。
       只要求被控端有 SSH 和 Python（2.6+ / 3.5+）。这也是它比 Puppet/Chef 上手快的原因。

Q2  幂等性怎么实现的？
    A  不是框架保证，是每个模块自己实现的：
       模块执行前先检查当前状态（如 user 模块查 /etc/passwd），
       已经符合期望就返回 ok（不是 changed），不符合才动作。
       所以自己写 shell/command 就失去了幂等性，要用 creates/removes/changed_when 补回来。

Q3  Ad-Hoc、Playbook、Role 什么区别？
    A  Ad-Hoc：一行命令临时执行，ansible all -m ping，用于临时排查。
       Playbook：YAML 编排的一组任务，可重复执行。
       Role：Playbook 的可复用封装（tasks/templates/vars/handlers 的目录规范）。

Q4  command 和 shell 模块的区别？
    A  command 不经过 shell，不支持管道 |、重定向 >、&&、变量展开 $HOME。
       shell 走 /bin/sh，这些都支持，但有注入风险且不幂等。
       优先用专用模块，其次 command，最后才 shell。

Q5  handler 什么时候执行？notify 多次会执行几次？
    A  handler 只在触发它的任务状态为 changed 时才会被 notify；
       同一个 handler 被多次 notify，整个 play 结束时只执行一次；
       handler 在 play 的所有 tasks 之后统一执行（不是立刻执行）。

Q6  facts 是什么？为什么要关？
    A  facts 是被控端自动采集的系统信息（IP、内存、CPU、磁盘、OS），
       命令是 setup 模块，存在 ansible_facts 变量里。
       gather_facts: no 能省 1-3 秒/主机，大批量或不需要 facts 时必关。

Q7  变量的优先级能说几个关键的吗？
    A  从低到高：role defaults < inventory group_vars < inventory host_vars
       < play vars < task vars < 命令行 -e（extra vars，最高，且不可被覆盖）。
       记住「-e 最高，defaults 最低」基本够用。

Q8  Ansible 跑几百台机器很慢，怎么加速？
    A  四个手段：
       ① forks 调大（默认 5，改成 50）
       ② gather_facts: no
       ③ 开 pipelining（ansible.cfg 里 pipelining=True，同时要关 requiretty）
       ④ fact 缓存（jsonfile/redis），下次直接复用
       ⑤ 异步任务 async + poll: 0（长任务不阻塞）

Q9  只想跑一部分怎么控制？
    A  --limit 限定主机；--tags 只跑打了 tag 的任务；
       --start-at-task 从某个任务开始；--step 逐个确认。

Q10 怎么保证「文件不存在时才创建」？
    A  用 copy 模块本身就幂等；如果要「已存在就不动」，用
       copy: force=no，或 command 加 creates=/path（文件存在就跳过）；
       目录用 file: state=directory；配置片段用 lineinfile/blockinfile。

Q11 delegate_to、run_once、local_action 分别干什么？
    A  delegate_to：把这个任务放到另一台机器执行（如去 LB 摘流量）。
       run_once：整个 play 只在一台上执行一次（如数据库迁移）。
       local_action：在控制节点本地执行（delegate_to: 127.0.0.1 的简写）。

Q12 serial 是什么？
    A  控制一批处理多少台主机，用于滚动发布：serial: "25%" 或 serial: [1,5,10]。
       配合 max_fail_percentage 做「失败即停」。

Q13 和 SaltStack / Puppet / Chef 的区别？
    A  Ansible：无 agent、SSH、YAML、上手快，适合中小规模和临时编排；
       SaltStack：需装 minion、基于消息队列、速度快，适合大规模；
       Puppet：C/S、有自己的 DSL、强声明式，适合长期稳定的大规模配置管理；
       Chef：C/S、Ruby DSL、编程能力强，学习曲线陡。

Q14 被控节点需要什么？
    A  SSH 可达 + Python 解释器（2.6+ 或 3.5+）。不需要 root，但需要 sudo 权限做特权操作。

Q15 become 提权原理？
    A  用 sudo（或 su/pbrun）以另一个用户执行命令，默认 root。
       可以用 become_user 指定，become_method 选 sudo/su/doas。

Q16 怎么做「失败自动回滚」？
    A  用 block / rescue / always：
       block 里放正常流程，rescue 里放回滚 + 告警，always 里放收尾（日志、锁释放）。

Q17 changed_when 和 failed_when 什么场景用？
    A  changed_when: false —— shell 命令只是查询，不该算变更（避免触发 handler）；
       failed_when: rc not in [0,2] —— 自定义什么算失败（如 grep 找不到返回 1 是正常）。

Q18 动态 inventory 怎么实现？
    A  写一个可执行脚本（或插件），支持 --list 输出 JSON（含 _meta.hostvars 和各组 hosts），
       可选 --host 输出单台变量。云厂商官方都有对应插件。

Q19 敏感信息怎么管？
    A  ansible-vault 加密变量文件或单个字符串；密码文件路径用
       --vault-password-file 或 ANSIBLE_VAULT_PASSWORD_FILE 传入；
       密码文件本身不进仓库，放 CI secret 或本地 ~/.vault_pass。

Q20 Ansible 不适合什么场景？
    A  ① 追求极致性能的大规模（几千台）→ SaltStack 更合适
       ② 需要强一致、持续纠偏的配置管理 → Puppet 的常驻 agent 模式更合适
       ③ 复杂的编排逻辑（大量条件分支、循环）→ 用 Python 写更清晰
       ④ 管理状态而非动作（K8s 那类声明式收敛）→ 用 Terraform/K8s
```

