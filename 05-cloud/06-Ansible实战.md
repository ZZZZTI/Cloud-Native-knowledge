> ansible命令和实战
>

-----

### ansible命令

```Shell
# Ad-Hoc临时命令
ansible [-i inventory.ini] [all/特定组] [模块] [--limit ip]  [-v]    [-b]     [> txt]
          指定清单            执行对象            限制主机      信息  root权限   结果写入文件

模块：
# 简单命令/shell命令/原始命令/服务管理命令/包管理命令/用户管理
-m command/shell/raw/systemd/apt/user -a "命令"  

-m setup -a "filter=过滤信息"   # 查看系统信息
-m script -a "script.sh"      # 执行脚本
-m copy -a "txt1 txt2"        # 复制文件
-m file	-a "path= state= "    # 管理文件和目录属性

name=对象/服务名
state=present(安装)/absent(卸载)/latest(更新到最新版)


# 调试 inventory（配了动态 inventory 时必须会）
ansible-inventory --list           # 解析后的完整 JSON
ansible-inventory --graph          # 树状看组关系
ansible-inventory --host web-01    # 看这台主机最终拿到哪些变量（查「变量没生效」）

# 查模块文档（比搜文章准，永远对应当前版本）
ansible-doc -l                     # 列出全部模块
ansible-doc user                   # 看某个模块
ansible-doc -s user                # 给出可粘贴的片段

# 查配置（排「我改了配置怎么没生效」第一招）
ansible-config dump --only-changed # 只看被改过的项
ansible-config list                # 所有配置项及默认值
ansible-config view                # 打印当前生效的 ansible.cfg

# 其他
ansible-galaxy role init myrole            # 建 role 骨架
ansible-galaxy collection install community.general
ansible-console                            # 交互式 REPL
```

### playbook的执行

```Shell
ansible-playbook playbook01.yml [--syntax-check] [-v] [--tags 标记]
ansible-playbook site.yml -i inventory/prod/hosts.ini

# ---- 上线前必用的四个检查（都不用改生产）----
--syntax-check          # 语法校验，最快
--list-tasks            # 会跑哪些任务
--list-hosts            # 影响哪些主机
-C -D                   # 干跑 + 显示文件 diff（最有用，改配置前必跑）

# ---- 执行控制 ----
--start-at-task "部署应用"      # 从某个任务开始，前面不重跑
--step                         # 每个任务前 y/n 确认
-l web-01                      # = --limit，临时限定主机
-t deploy                      # = --tags，只跑打了这个 tag 的任务
--skip-tags slow               # 跳过
-e "version=v1.2.3"            # 传变量，优先级最高
-e @vars.yml                   # 从文件传变量
-f 50                          # 覆盖 forks
--private-key ~/.ssh/prod.pem  # 指定私钥
--vault-password-file FILE     # vault 密码文件


# 配置文件的查找顺序
1. $ANSIBLE_CONFIG 指向的文件
2. 当前工作目录下的 ./ansible.cfg
3. ~/.ansible.cfg
4. /etc/ansible/ansible.cfg
只要找到第一个就停。所以「在 A 目录改了配置，在 B 目录跑」不生效。
排障：ansible --version 输出的 config file 就是实际加载的那个。
```

### Role(在playbook上引用)

```Shell
# 搜索Nginx相关的Role
ansible-galaxy search nginx

# 查看某个Role的详细信息
ansible-galaxy info geerlingguy.nginx

# 安装到项目目录 roles/
ansible-galaxy install geerlingguy.nginx -p roles/

# 初始化一个Role
ansible-galaxy init <nginx>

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

### 实战配置

#### 场景 1：批量初始化新机器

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

#### 场景 2：部署 Web 应用（配置用模板）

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

#### 场景 3：滚动发布（不停服）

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

#### 场景 4：多环境变量组织

```text
目录结构
inventory/
├── dev/
│   ├── hosts.ini
│   └── group_vars/all.yml
├── prod/
│   ├── hosts.ini
│   ├── group_vars/
│   │   └── all.yml
│   └── host_vars/
│       └── web-01.yml
```

```Shell
ansible-playbook -i inventory/dev/hosts.ini site.yml
ansible-playbook -i inventory/prod/hosts.ini site.yml --ask-vault-pass
```

```text
变量的四个层次（从广到细）
    role/defaults/main.yml     最低，给默认值
    inventory/group_vars/      按组覆盖
    inventory/host_vars/       按主机覆盖
    -e key=value（命令行）      最高，临时覆盖
```

#### 场景 5：动态 inventory（从云上拉主机）

```Shell
# 云厂商插件（腾讯云/阿里云/AWS 都有对应 inventory 插件）
pip install ansible-collection-tencentcloud

# ansible.cfg 里启用
[inventory]
enable_plugins = tencentcloud, ini, yaml

# 或者用脚本输出 JSON（自定义）
./inventory.py --list
```

```python
#!/usr/bin/env python3
# 最小动态 inventory：输出 JSON 即可
import json, subprocess

def main():
    out = subprocess.check_output(["tccli", "cvm", "DescribeInstances"])
    data = json.loads(out)
    hosts = [i["PrivateIpAddresses"][0] for i in data["InstanceSet"]]
    print(json.dumps({
        "_meta": {"hostvars": {}},
        "webservers": {"hosts": hosts},
    }))

if __name__ == "__main__":
    main()
```

```text
要点
    · ansible 只认 JSON 格式，字段是 _meta / 组名 / hosts
    · 必须支持 --list（列出所有）和 --host（列单台，可选）
    · 脚本要可执行 chmod +x
```

#### 场景 6：错误处理与回滚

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

#### 场景 7：用 Role 组织

```Shell
# 建一个 role 骨架
ansible-galaxy init roles/nginx
```

```text
roles/nginx/
├── defaults/main.yml     默认变量（最低优先级）
├── vars/main.yml         常量（比 defaults 高，一般不放可选值）
├── tasks/main.yml        任务入口
├── handlers/main.yml     handler
├── templates/            Jinja2 模板
├── files/                静态文件
├── meta/main.yml         依赖声明
└── README.md
```

```yaml
# 使用
- hosts: webservers
  roles:
    - role: nginx
      vars:
        nginx_port: 8080
    - role: app
      when: deploy_app | bool
```

```Shell
# 从 galaxy 拉第三方 role
ansible-galaxy install geerlingguy.nginx
ansible-galaxy install -r requirements.yml

# requirements.yml
# - src: geerlingguy.nginx
#   version: 3.1.4
```

