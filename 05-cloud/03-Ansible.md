> Ansible 是一个开源的自动化配置管理和应用部署工具，通过 SSH 和无代理（agentless）方式批量管理服务器，常用于运维自动化和基础设施即代码。

------

## 基础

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
# SSH 连接超时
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
retry_files_enabled = False         # 默认生成 .retry 文件，一般关掉
stdout_callback     = yaml          # 输出改成 yaml，可读性大幅提升
callbacks_enabled   = profile_tasks # 每个任务耗时（找慢任务）
roles_path          = ./roles
library             = ./library     # 自定义模块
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

### 基础命令

```Shell
# Ad-Hoc（临时执行task）
ansible [-i inventory.ini] [all/组] [模块 -a "参数"] [--limit ip]  [-b]    [-v]
#           指定清单         执行对象       模块         限制主机    root权限  详情

# 常用模块
-m command   -a "命令"              # 普通命令（不走 shell）
-m shell     -a "命令"              # shell 命令（支持管道/重定向）
-m systemd   -a "name=服务 state=started enabled=yes"      # 服务管理
-m apt/yum   -a "name=包 state=present/latest/absent"     # 包管理
-m user      -a "name=用户 state=present shell=/bin/bash"  # 用户管理
-m setup     -a "filter=ansible_os_family"                # 查看系统信息
-m copy      -a "src=本地 dest=远端"                       # 复制文件
-m file      -a "path=/dir state=directory mode=0755"     # 文件/目录属性

# 调试 inventory
ansible-inventory --list            # 完整 JSON
ansible-inventory --graph           # 树状组关系
ansible-inventory --host web-01     # 看主机最终拿到的变量
# 查文档/配置
ansible-doc -l                      # 列出全部模块
ansible-doc user                    # 看某模块
ansible-doc -s user                 # 给出可粘贴片段
ansible-config dump --only-changed  # 只看被改过的项
ansible-galaxy collection install community.general  # 安装社区扩展集合
```

## playbook

### playbook.yml(定义任务序列)

```yaml
---
- name: playbook1             # 描述这个Play要做什么
  hosts: webservers           # 目标主机组
  serial: "25%"               # 一批 25% 机器，成功后再下一批
  max_fail_percentage: 0      # 任何一台失败就整体中止（0 表示零容忍）
  become: yes                 # 是否提权（sudo）
  gather_facts: yes           # 在任务前自动执行 setup 模块
  
  # 定义变量
  vars:                      
    app_port: 8080
    app_name: myapp
  # 外部变量文件
  vars_files:
    ...

  # 引入roles
  roles:                      
    - role: nginx             # role名
      vars:                   # 给role传递变量
        nginx_port: 8080
        nginx_server_name: example.com

  # 任务列表（核心）  [pre_tasks/post_tasks->前置任务/后续任务]
  tasks:                      
    - name: Install latest httpd package       # 任务描述
      ansible.builtin.yum:                     # 调用 yum 模块
        name: httpd                            # 参数: 值
        state: latest
      notify: Restart httpd                    # 若发生变更，通知 handler
      when: ansible_os_family == "RedHat"      # 条件判断
    - name: 另一个任务
      模块名:
        参数: 值
        参数: "{{ app_port }}"                  # 使用变量
      ...
    
  # 触发器（只有任务变更时才执行）
  handlers:                   
    - name: 重启Nginx
      systemd:
        name: nginx
        state: restarted

# Register（保存任务的结果）
  register: hostname_result

# 执行顺序：pre_tasks → roles → tasks → post_tasks → handlers
```

### playbook常用模块

```yaml
  tasks:
    # ==================== 文件操作 ====================

    - name: "[file] 创建应用目录并设置权限"
      ansible.builtin.file:
        path: "{{ app_dir }}"     # 目标路径，可用变量
        state: directory          # 关键：确保是目录；其他可选 touch/link/absent
        mode: '0755'              # 八进制权限，建议加引号避免 YAML 解析歧义
        owner: root
        group: root
      # 说明：file 只管理"状态"，不传输内容；创建空目录用它

    - name: "[copy] 复制本地静态配置文件到远程"
      ansible.builtin.copy:
        src: files/app.conf       # 本地源文件（相对 playbook 所在目录）
        dest: "{{ app_dir }}/app.conf"
        mode: '0644'
        backup: yes               # 覆盖前备份原文件，便于回滚
      # 说明：copy 负责传输内容；纯静态文件用它，含变量的用 template

    - name: "[template] 渲染 Jinja2 模板到远程"
      ansible.builtin.template:
        src: templates/nginx.conf.j2   # 模板文件，内部可使用 {{ 变量 }} 和 {% 逻辑 %}
        dest: /etc/nginx/nginx.conf
        mode: '0644'
      notify: reload nginx             # 配置变化时触发 handler 重载服务
      # 说明：模板渲染依赖变量，是配置管理的核心模块

    - name: "[lineinfile] 确保 /etc/hosts 中存在指定条目"
      ansible.builtin.lineinfile:
        path: /etc/hosts
        regexp: '^10\.0\.0\.1\s+db\.example\.com'   # 匹配已有行，避免重复追加
        line: "10.0.0.1 db.example.com"
        state: present
      # 说明：精确管理"单行"，比整文件覆盖更安全，适合改系统文件

    - name: "[blockinfile] 向 sshd_config 追加多行配置块"
      ansible.builtin.blockinfile:
        path: /etc/ssh/sshd_config
        block: |
          ClientAliveInterval 300
          ClientAliveCountMax 3
        marker: "# {mark} ANSIBLE MANAGED BLOCK"   # 用标记包围，便于幂等更新
      # 说明：管理一段多行文本，自动加注释标记，重复执行不会重复插入

    - name: "[fetch] 从远程拉取日志到本地备份目录"
      ansible.builtin.fetch:
        src: /var/log/app/app.log
        dest: /backup/logs/       # 本地目标目录
        flat: yes                 # 不保留远程主机路径层级，直接放到 dest 下
      # 说明：方向与 copy 相反，常用于收集各节点日志或产物

    - name: "[stat] 检查配置文件状态"
      ansible.builtin.stat:
        path: "{{ app_dir }}/app.conf"
      register: app_conf_stat          # 关键字段: .stat.exists / .size / .mode / .mtime / .checksum

    # ==================== 软件包管理 ====================

    - name: "[yum] RHEL/CentOS 安装 nginx"
      ansible.builtin.yum:
        name: nginx
        state: latest             # latest 会升级到最新；present 仅确保已安装
      when: ansible_os_family == "RedHat"
      # 说明：yum/dnf 仅适用于 RedHat 系，用 when 做系统条件判断

    - name: "[apt] Debian/Ubuntu 安装 nginx"
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: yes         # 安装前刷新 apt 索引，等价于 apt-get update
      when: ansible_os_family == "Debian"
      # 说明：apt 仅适用于 Debian 系；update_cache 在首次安装时很关键

    - name: "[package] 跨发行版通用安装 curl"
      ansible.builtin.package:
        name: curl
        state: present
      # 说明：自动检测目标机的包管理器（yum/apt/...），混合 OS 环境首选

    - name: "[pip] 安装 Python 包 requests"
      ansible.builtin.pip:
        name: requests
        state: present
        executable: pip3          # 指定 pip 可执行文件，避免用到 Python2 的 pip
      # 说明：管理 Python 依赖；executable 不写时默认 pip，可能指向 Python2

    # ==================== 服务管理 ====================

    - name: "[service] 启动 nginx 并设置开机自启"
      ansible.builtin.service:
        name: nginx
        state: started            # started/stopped/restarted/reloaded
        enabled: yes              # 开机自启
      # 说明：通用服务模块，兼容 SysV/Upstart/systemd，简单场景够用

    - name: "[systemd_service] 重载 systemd 并重启 nginx"
      ansible.builtin.systemd_service:
        name: nginx
        state: restarted
        daemon_reload: yes        # 修改 unit 文件后必须重载，service 模块不支持
      # 说明：systemd 专用，功能更全；旧版本模块名为 systemd，新版本推荐 systemd_service

    # ==================== 命令执行 ====================

    - name: "[command] 执行简单命令列目录"
      ansible.builtin.command:
        cmd: ls -l /tmp
      register: ls_result         # 保存结果到变量，供后续任务引用（如 ls_result.stdout）
      # 说明：command 是默认模块，不支持管道/重定向/变量展开，但更安全可预测

    - name: "[shell] 执行带管道的查询命令"
      ansible.builtin.shell:
        cmd: "ps -ef | grep nginx | grep -v grep"
      register: ps_result
      changed_when: false         # 查询类命令不会改变系统状态，标记为 unchanged
      # 说明：shell 走 /bin/sh，支持管道、重定向、通配符；仅必要时使用

    # ==================== 用户与组 ====================

    - name: "[group] 创建部署用户组"
      ansible.builtin.group:
        name: "{{ app_user }}"
        state: present
      # 说明：先建组再建用户，避免 user 模块因组不存在而失败

    - name: "[user] 创建部署用户并加入 sudo 组"
      ansible.builtin.user:
        name: "{{ app_user }}"
        groups: sudo              # 附加组；注意不是 append，会覆盖原附加组
        shell: /bin/bash
        state: present
      # 说明：管理用户账户；删除用户时 state: absent + remove: yes 可连带删家目录

    - name: "[authorized_key] 部署 SSH 公钥实现免密登录"
      ansible.posix.authorized_key:    # 注意: 属于 posix 集合, 非 builtin
        user: "{{ app_user }}"
        key: "{{ lookup('file', 'files/deploy_id_rsa.pub') }}"
        state: present                 # present 添加 / absent 移除
        exclusive: no                  # no=追加保留已有 / yes=只留本 key
        manage_dir: yes                # 自动建 ~/.ssh 并设 0700

    # ==================== 系统信息与连通性 ====================

    - name: "[ping] 检测目标主机连通性与 Python 环境"
      ansible.builtin.ping:
      # 说明：无参数，返回 pong 表示 SSH 可达且远程 Python 可用，是最常用的冒烟测试

    - name: "[setup] 手动收集目标主机事实变量"
      ansible.builtin.setup:
      # 说明：Play 默认会自动执行 setup 收集 facts；手动调用用于临时刷新或局部收集

    - name: "[hostname] 设置目标主机名"
      ansible.builtin.hostname:
        name: web-01.example.com
      # 说明：修改主机名，通常需要 become；不同发行版底层实现不同，模块已做兼容

    - name: "[debug] 打印变量"
      ansible.builtin.debug:
        msg: "app_dir={{ app_dir }}, 存在={{ app_conf_stat.stat.exists }}"
      # 另一种写法: var: app_conf_stat.stat  (直接打印嵌套结构)

    # ==================== 防火墙与定时任务 ====================

    - name: "[uri] GET 健康检查"
      ansible.builtin.uri:
        url: "http://127.0.0.1:8080/health"
        method: GET
        status_code: 200
        return_content: yes            # 响应体存入 .content / .json
        timeout: 10
      register: health_result
      changed_when: false              # 只读请求不标 changed

    - name: "[iptables] 放行 TCP 80 端口入站"
      ansible.builtin.iptables:
        chain: INPUT
        protocol: tcp
        destination_port: 80
        jump: ACCEPT
        state: present
      # 说明：管理 iptables 规则；注意规则顺序和持久化，重启后可能丢失，需配合保存

    - name: "[cron] 添加每日凌晨 2 点备份定时任务"
      ansible.builtin.cron:
        name: "daily backup"      # 任务标识，用于幂等匹配和删除
        minute: "0"
        hour: "2"
        job: "/usr/local/bin/backup.sh >> /var/log/backup.log 2>&1"
        state: present
      # 说明：name 是幂等关键，同名任务会被更新而非重复添加
```

### playbook进阶语法

```yaml
# ---- 1. 变量等值 ----
  when: ansible_os_family == "RedHat"
  when: ansible_distribution_major_version | int >= 8

# ---- 2. 变量是否存在（避免 undefined 报错，最常用）----
  when: my_var is defined
  when: my_var is not defined

# ---- 3. 布尔开关（字符串 "false" 也是真值，必须 | bool）----
  when: enable_nginx | bool
  when: not skip_firewall | default(false) | bool

# loop 的常用控制
- name: 批量建用户
  user: { name: "{{ item.name }}", groups: "{{ item.groups }}" }
  loop: "{{ users }}"
  loop_control:
    label: "{{ item.name }}"   # 输出只显示名字，不刷屏
    pause: 1                   # 每个之间停 1 秒
  when: item.enabled | default(true) | bool
```

```yaml
# register 的常用字段
- name: 查服务状态
  command: systemctl is-active nginx
  register: r
  changed_when: false          # 查询类命令不算变更

# r.rc            退出码
# r.stdout        标准输出
# r.stderr        标准错误
# r.changed       是否 changed
# r.failed        是否失败
# r.stdout_lines  按行拆成列表


# Facts（自动收集的主机信息作为变量）
"CPU核心数 {{ ansible_processor_cores }}"
# ansible_hostname                     主机名
# ansible_default_ipv4.address         默认网卡 IP
# ansible_os_family                    RedHat / Debian
# ansible_distribution_major_version   8 / 9
# ansible_memtotal_mb                  总内存
# ansible_processor_vcpus              vCPU 数
```

### playbook的执行

```Shell
# 基本用法
ansible-playbook playbook.yml -i inventory.ini

# ---- 上线前检查（不改生产）----
--syntax-check          # 语法校验，最快
--list-tasks            # 会跑哪些任务
--list-hosts            # 影响哪些主机
-C -D                   # 干跑 + 显示文件 diff（改配置前必跑）

# ---- 执行控制 ----
-l web-01                      # = --limit，临时限定主机
-t deploy                      # = --tags，只跑打了这个 tag 的任务
--skip-tags slow               # 跳过指定 tag
-e "version=v1.2.3"            # 传变量，优先级最高
-e @vars.yml                   # 从文件传变量
--start-at-task "部署应用"      # 从某个任务开始，前面不重跑
--vault-password-file FILE     # vault 密码文件

# 配置文件的查找顺序（第一个找到就停）
1. $ANSIBLE_CONFIG 指向的文件
2. ./ansible.cfg          # 当前工作目录
3. ~/.ansible.cfg
4. /etc/ansible/ansible.cfg
# 排障：ansible --version 输出的 config file 就是实际加载的那个
```

### Role (可复用、可参数化、自带资源)

```Shell
ansible-galaxy search nginx                          # 搜索Nginx相关的Role
ansible-galaxy info geerlingguy.nginx                # 查看某个Role的详细信息
ansible-galaxy install geerlingguy.nginx -p roles/   # 安装到项目目录 roles/
ansible-galaxy role init <nginx>                     # 初始化一个Role，生成标准的目录骨架

# role的目录结构
roles/
└── nginx/                    # Role名称
    ├── tasks/
    │   └── main.yml          # 主任务文件（必需）
    ├── handlers/
    │   └── main.yml          # 触发器
    ├── templates/            # Jinja2模板文件
    │   └── nginx.conf.j2
    ├── files/                # 静态文件（copy模块用）
    │   └── index.html
    ├── vars/
    │   └── main.yml          # 变量（优先级高）
    ├── defaults/
    │   └── main.yml          # 默认变量（优先级最低，推荐放这里）
    ├── meta/
    │   └── main.yml          # Role的依赖关系
    └── README.md             # 说明文档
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

## 实战

### 场景 1：批量初始化新机器

```text
要做的：创建用户 → 时区 → 内核参数 → 基础包 → 防火墙 → 时间同步
关键点：全部用模块，不要用 shell；每一步都要幂等
```

```yaml
- name: 初始化新机器
  hosts: new_servers
  become: yes
  vars:
    admin_user: ops

  tasks:
    - name: 创建运维账号
      user:
        name: "{{ admin_user }}"
        groups: wheel
        shell: /bin/bash
        state: present
      # 幂等：账号已存在时只校正属性，不重复创建

    - name: 下发公钥
      authorized_key:
        user: "{{ admin_user }}"
        key: "{{ lookup('file', 'files/id_rsa.pub') }}"
        state: present

    - name: 设置时区
      timezone:
        name: Asia/Shanghai

    - name: 开启时间同步
      service:
        name: chronyd
        state: started
        enabled: yes

    - name: 安装基础包
      dnf:
        name:
          - vim
          - lsof
          - sysstat
          - telnet
          - bash-completion
        state: present

    - name: 写入内核参数
      copy:
        dest: /etc/sysctl.d/99-tuning.conf
        content: |
          net.core.somaxconn = 32768
          vm.swappiness = 10
          fs.file-max = 2097152
      notify: reload sysctl          # 只有内容变化才触发

    - name: 关闭不需要的服务
      service:
        name: "{{ item }}"
        state: stopped
        enabled: no
      loop: [postfix, rpcbind]

  handlers:
    - name: reload sysctl
      command: sysctl --system
```

### 场景 2：部署 Web 应用（配置用模板）

```yaml
- name: 部署 web 应用
  hosts: webservers
  become: yes
  vars:
    app_port: 8080
    app_version: "{{ version | default('latest') }}"

  tasks:
    - name: 创建应用目录
      file:
        path: /opt/app
        state: directory
        owner: app
        mode: '0755'

    - name: 拉取代码
      git:
        repo: https://git.example.com/app.git
        dest: /opt/app
        version: "{{ app_version }}"

    - name: 渲染配置文件（Jinja2）
      template:
        src: app.conf.j2
        dest: /etc/app/app.conf
        owner: root
        mode: '0644'
        validate: /usr/bin/app --check-config %s   # 写坏前先校验
      notify: restart app

    - name: 启动服务
      systemd:
        name: app
        state: started
        enabled: yes
        daemon_reload: yes

    - name: 等待健康检查通过
      uri:
        url: "http://127.0.0.1:{{ app_port }}/healthz"
        status_code: 200
      register: health
      until: health.status == 200
      retries: 10
      delay: 3

  handlers:
    - name: restart app
      systemd:
        name: app
        state: restarted
```

### 场景 3：滚动发布（不停服）

```yaml
- name: 滚动更新 web 集群
  hosts: webservers
  serial: "25%"                  # 一批 25% 机器，成功后再下一批
  max_fail_percentage: 0         # 任何一台失败就整体中止（0 表示零容忍）
  become: yes

  pre_tasks:
    - name: 从负载均衡摘除
      uri:
        url: "http://lb-api/deregister"
        method: POST
        body_format: json
        body: {host: "{{ inventory_hostname }}"}

  roles:
    - deploy_app

  post_tasks:
    - name: 健康检查通过后挂回
      uri:
        url: "http://lb-api/register"
        method: POST
        body_format: json
        body: {host: "{{ inventory_hostname }}"}
```

```text
serial 的三种写法
    serial: 1           一台一台来（最稳最慢）
    serial: 5           每批 5 台
    serial: "25%"       每批 25%
    serial: [1, 5, 10]  第一批 1 台探路，然后 5 台，最后 10 台（金丝雀式）
```

### 场景 4：错误处理与回滚

```yaml
- name: 发布，失败自动回滚
  hosts: webservers
  become: yes
  tasks:
    - block:
        - name: 记录当前版本
          shell: cat /opt/app/VERSION
          register: old_version
          changed_when: false

        - name: 部署新版本
          include_role:
            name: deploy_app

        - name: 健康检查
          uri:
            url: http://127.0.0.1:8080/healthz
          register: hc
          until: hc.status == 200
          retries: 5

      rescue:
        - name: 回滚到旧版本
          include_role:
            name: deploy_app
          vars:
            version: "{{ old_version.stdout }}"

        - name: 告警
          uri:
            url: https://hooks.example.com/alert
            method: POST
            body: '{"text":"{{ inventory_hostname }} 发布失败，已回滚"}'

      always:
        - name: 记录发布日志
          lineinfile:
            path: /var/log/deploy.log
            line: "{{ ansible_date_time.iso8601 }} {{ old_version.stdout | default('none') }} -> {{ version }}"
            create: yes
```

```text
错误处理四件套
    ignore_errors: yes      忽略，继续（不推荐）
    failed_when: expr       自定义失败条件
    changed_when: expr      自定义变更判定（避免无谓的 changed 和 handler 触发）
    any_errors_fatal: yes   一台失败即全局停止
```
