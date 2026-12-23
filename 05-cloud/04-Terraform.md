> Terraform 是一个开源的基础设施即代码（IaC）工具，通过声明式配置文件来安全、可预测地创建、变更和管理云基础设施资源。

------

### 配置文件

```
project/
├── main.tf               核心资源配置
├── provider.tf           Provider 声明 (云厂商)
├── variables.tf          接收的输入变量（所有 variable，必须写 type + description）
├── outputs.tf            执行后的对外输出
├── versions.tf           required_version + required_providers + backend
├── locals.tf             locals
├── terraform.tfvars      变量值（敏感值不要写这里，用 TF_VAR_ 环境变量）
├── terraform.tf          Terraform自身设置
├── terraform.tfstate     状态文件
└── .terraform.lock.hcl   provider 版本锁，必须提交进仓库
```

### .tf文件语法：声明式HCL

```json
# 一个块的格式
块类型 "标签1" "标签2" {
   参数名 = 表达式
   参数名 = {  # 嵌套
     ...
   }
 }

# 块类型 "标签1" "标签2"
resource "资源类型" "本地名称" {}   # 声明要创建和管理的基础设施资源（如虚拟机、网络、数据库）	
data	   "数据类型" "本地名称" {}   # 读取已有资源的信息，不创建或管理
variable  "变量名"  {}	          # 声明模块的输入变量，实现参数化	
output	  "输出名"  {}            # 声明模块或根配置对外输出的值
provider	"云厂商"  {}            # 配置云厂商的连接和认证（区域、凭证等）
module	  "子模块"  {}            # 引用可复用的子模块
terraform	{}                     # 配置 Terraform 自身（版本要求、backend 后端）
locals    {}                     # 定义模块内部复用的局部值
lifecycle	{}                     # 嵌套块，控制资源的生命周期行为（如创建前销毁、忽略变更）	

# 参数名 = 表达式（字面量，引用变量，函数，运算）
引用变量:resource.类型.名称.属性
```

### 块的配置示例

```json
# ============================================================
# 1. terraform 块 —— 配置 Terraform 自身（版本、Provider 来源、backend）
# ============================================================
terraform {                                              # 声明 terraform 块，全局唯一
  required_version = ">= 1.5.0"                          # 要求 Terraform 版本不低于 1.5.0

  required_providers {                                   # 声明本配置依赖的 Provider
    aws = {                                              # Provider 本地键名为 aws
      source  = "hashicorp/aws"                          # Provider 来源地址（Registry）
      version = "~> 5.0"                                 # 版本约束：5.x 最新版
    }
  }

  backend "s3" {                                         # 配置远端 state 存储
    bucket         = "my-terraform-state"                # state 存放的 S3 桶
    key            = "prod/terraform.tfstate"            # state 文件在桶内的路径
    region         = "us-west-2"                         # S3 桶所在区域
    dynamodb_table = "terraform-lock"                    # 用 DynamoDB 表实现状态锁
    encrypt        = true                                # 启用服务端加密
  }
}

# ============================================================
# 2. provider 块 —— 配置云厂商连接与认证
# ============================================================
provider "aws" {                                         # 声明 AWS Provider
  region  = var.region                                   # 区域由变量传入
  profile = "default"                                    # 使用本地 AWS CLI 的 default profile

  default_tags {                                         # 为所有资源自动附加默认标签
    tags = {
      Environment = var.env                              # 标签：环境
      ManagedBy   = "terraform"                          # 标签：管理工具
    }
  }
}

provider "aws" {                                         # 第二个同类型 Provider
  alias  = "east"                                        # 别名 east，用于多区域场景
  region = "us-east-1"                                   # 该别名指向 us-east-1
}

# ============================================================
# 3. variable 块 —— 声明输入变量
# ============================================================
variable "region" {                                      # 声明变量 region
  type        = string                                   # 类型为字符串
  default     = "us-west-2"                              # 默认值
  description = "AWS 区域"                               # 变量说明
}

variable "env" {                                         # 声明变量 env
  type        = string                                   # 类型为字符串
  default     = "dev"                                    # 默认值
  sensitive   = false                                    # 是否在输出中隐藏
  nullable    = false                                    # 禁止传 null

  validation {                                           # 变量校验块
    condition     = contains(["dev", "prod"], var.env)   # 校验条件：只能是 dev 或 prod
    error_message = "env 必须是 dev 或 prod。"             # 校验失败提示
  }
}

variable "instance_type" {                               # 声明变量 instance_type
  type    = string                                       # 类型为字符串
  default = "t3.micro"                                   # 默认值
}

# ============================================================
# 4. locals 块 —— 定义模块内部复用的局部值
# ============================================================
locals {                                                 # 声明 locals 块（可多个，会合并）
  common_tags = {                                        # 定义局部值 common_tags
    Project     = "myapp"                                # 标签：项目名
    Environment = var.env                                # 标签：引用变量 env
    ManagedBy   = "terraform"                            # 标签：管理工具
  }

  name_prefix = "${var.env}-myapp"                       # 定义局部值 name_prefix，字符串插值
}

# ============================================================
# 5. data 块 —— 读取已有资源信息（只读，不创建）
# ============================================================
data "aws_ami" "ubuntu" {                                # 声明数据源 aws_ami，本地名 ubuntu
  most_recent = true                                     # 只取最新的一条结果

  filter {                                               # 过滤条件块
    name   = "name"                                      # 过滤字段：name
    values = ["ubuntu/images/hvm-ssd/*"]                 # 匹配的取值列表
  }

  owners = ["099720109477"]                              # 限制镜像所有者（Canonical）
}

# ============================================================
# 6. module 块 —— 引用可复用的子模块
# ============================================================
module "vpc" {                                           # 声明模块实例，本地名 vpc
  source  = "terraform-aws-modules/vpc/aws"              # 模块来源（必须是字面字符串）
  version = "5.0.0"                                      # 模块版本约束

  name = "${local.name_prefix}-vpc"                      # 传给子模块 variable：name
  cidr = "10.0.0.0/16"                                   # 传给子模块 variable：cidr
  azs  = ["us-west-2a", "us-west-2b"]                    # 传给子模块 variable：azs

  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]       # 传给子模块 variable：私有子网
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]   # 传给子模块 variable：公有子网

  providers = {                                          # 将 Provider 配置传给子模块
    aws = aws.east                                       # 子模块使用别名为 east 的 Provider
  }

  depends_on = [aws_iam_role_policy.example]             # 显式声明模块依赖
}

# ============================================================
# 7. resource 块 —— 创建和管理基础设施资源
# ============================================================
resource "aws_instance" "web" {                          # 声明资源 aws_instance，本地名 web
  ami           = data.aws_ami.ubuntu.id                 # 参数：引用 data 块的属性
  instance_type = var.instance_type                      # 参数：引用变量
  subnet_id     = module.vpc.public_subnets[0]           # 参数：引用模块输出
  count         = var.env == "prod" ? 3 : 1              # 元参数 count：条件表达式决定数量
  provider      = aws.east                               # 元参数 provider：指定使用别名 Provider

  tags = merge(local.common_tags, { Name = "web" })      # 参数：调用函数合并局部值

  user_data = <<-EOT                                     # 参数：Heredoc 多行字符串
    #!/bin/bash
    echo "Hello, ${var.env}"
  EOT

  lifecycle {                                            # 嵌套块：控制资源生命周期
    create_before_destroy = true                         # 先建新再删旧，实现零停机
    prevent_destroy       = false                        # 是否阻止销毁
    ignore_changes        = [tags]                       # 忽略 tags 的外部变更
    replace_triggered_by  = [aws_security_group.web.id]  # 安全组变更时触发替换

    precondition {                                       # 前置条件校验
      condition     = var.instance_type != ""            # 校验条件
      error_message = "instance_type 不能为空。"           # 失败提示
    }

    postcondition {                                      # 后置条件校验
      condition     = self.public_ip != ""               # 校验资源创建结果
      error_message = "实例未分配公网 IP。"                 # 失败提示
    }
  }
}

resource "aws_security_group" "web" {                    # 声明安全组资源
  name   = "${local.name_prefix}-sg"                     # 参数：引用局部值
  vpc_id = module.vpc.vpc_id                             # 参数：引用模块输出

  ingress {                                              # 嵌套块：入站规则
    from_port   = 80                                     # 起始端口
    to_port     = 80                                     # 结束端口
    protocol    = "tcp"                                  # 协议
    cidr_blocks = ["0.0.0.0/0"]                          # 允许的来源网段
  }

  egress {                                               # 嵌套块：出站规则
    from_port   = 0                                      # 起始端口
    to_port     = 0                                      # 结束端口
    protocol    = "-1"                                   # -1 表示全部协议
    cidr_blocks = ["0.0.0.0/0"]                          # 允许的目标网段
  }
}

# ============================================================
# 8. output 块 —— 声明对外输出的值
# ============================================================
output "instance_id" {                                   # 声明输出 instance_id
  value       = aws_instance.web.id                      # 必需：输出值（引用资源属性）
  description = "EC2 实例 ID"                             # 输出说明
  sensitive   = false                                    # 是否在 CLI 输出中隐藏
}

output "vpc_id" {                                        # 声明输出 vpc_id
  value = module.vpc.vpc_id                              # 引用模块输出
}
```

### meta-arguments 汇总

```text
# 版本约束符号的含义
= 1.2.3          精确
!= 1.2.3         排除
> >= < <=        比较
~> 1.2           允许 1.x 升级（1.2 → 1.9）        ← 最常用
~> 1.2.3         只允许补丁升级（1.2.3 → 1.2.9）
>= 1.2, < 2.0    区间组合
```

```hcl
# versions.tf 模板
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    tencentcloud = {
      source  = "tencentcloudstack/tencentcloud"
      version = "~> 1.81"
    }
  }

  backend "cos" {
    bucket = "tfstate-1300000000"
    key    = "prod/network/terraform.tfstate"
    region = "ap-guangzhou"
  }
}
```

```text
写在 resource 块里的五种特殊参数
    count          按索引创建；删中间一个会导致后面全部重建
    for_each       按 key 创建（推荐）；与 count 互斥
    depends_on     显式依赖，用于无法通过引用表达的场景
    provider       指定 provider 别名（多区域 / 多云）
    lifecycle      生命周期控制，见下
```

```hcl
resource "tencentcloud_instance" "web" {
  # ... 正常参数 ...

  depends_on = [tencentcloud_security_group.web]
  provider   = tencentcloud.gz          # 用广州以外的 provider 别名

  lifecycle {
    create_before_destroy = true        # 先建新的再删旧的（LB 后端、DNS 记录）
    prevent_destroy       = true        # 禁止销毁（保护生产数据库）
    ignore_changes        = [tags]      # 忽略外部系统的改动（避免天天报漂移）
    replace_triggered_by  = [tencentcloud_vpc.main.id]   # 依赖变了就重建
  }
}
```

```text
lifecycle 四个参数的取舍
    create_before_destroy   要零中断时用；注意配额和端口冲突
    prevent_destroy         生产库/存储桶必加，防手滑 terraform destroy
    ignore_changes          字段被外部管理时用（如自动伸缩改的实例数）
    replace_triggered_by    比手动 taint 更优雅，声明式表达「什么变了要重建」
```

### plan输出

```bash
Terraform will perform the following actions:

  # tencentcloud_instance.web[0] will be created
  + resource "tencentcloud_instance" "web" {
      + instance_name = "web-0"
      + instance_id   = (known after apply)
    }

  # tencentcloud_instance.old will be destroyed
  - resource "tencentcloud_instance" "old" {
      - instance_id = "ins-old" -> null
    }

  # tencentcloud_security_group.web will be updated in-place
  ~ resource "tencentcloud_security_group" "web" {
      ~ description = "web" -> "web tier"
    }

  # tencentcloud_instance.app must be replaced
-/+ resource "tencentcloud_instance" "app" {
      ~ image_id = "img-old" -> "img-new" # forces replacement
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

```text
符号                  含义                 危险度
+                    创建                 低
-                    销毁                 高（会真删）
~                    原地更新（不重建）     低
-/+                  销毁后重建            最高，可能丢数据
<=                   读取 data source     无影响
(known after apply)  值在 apply 后才知道   正常（引用新建资源属性）
```

```text
看到 -/+ 必须停下来确认三件事
    1. 为什么会重建？plan 里会标注 # forces replacement 的原因（通常是改了不可变属性）
    2. 会不会丢数据？数据库、云盘、EIP 这类有状态资源重建 = 数据没了
    3. 有没有保护？prevent_destroy 兜底，create_before_destroy 减少中断

常见触发 replace 的改动
    改 instance_type（部分云厂商）
    改可用区 / 子网
    改名（如果名字参与了不可变 ID 的生成）
    改 image_id
```

```Shell
# 只看某个资源的计划
terraform plan -target=tencentcloud_instance.app

# 输出成机器可读，便于 CI 里做检查
terraform plan -out=tfplan
terraform show -json tfplan | jq '.resource_changes[] | select(.change.actions[] == "delete")'
```

### 架构

```Shell
┌─────────────────────────────────────────────┐
│              Terraform Core                 │
│  ┌─────────────┐  ┌─────────────┐           │
│  │ 配置解析     │  │ 依赖图引擎    │           │
│  │ (HCL)       │  │ (Graph)     │           │
│  └─────────────┘  └─────────────┘           │
│  ┌─────────────┐  ┌─────────────┐           │
│  │ State 管理   │  │ 执行计划引擎  │           │
│  └─────────────┘  └─────────────┘           │
└───────────────┬─────────────────────────────┘
                │ gRPC / 插件协议
    ┌───────────┼───────────┬───────────┐
    ▼           ▼           ▼           ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│ AWS    │ │ Azure  │ │ GCP    │ │ K8s    │
│Provider│ │Provider│ │Provider│ │Provider│
└────────┘ └────────┘ └────────┘ └────────┘
    │           │           │           │
    ▼           ▼           ▼           ▼
 云 API      云 API      云 API      K8s API
 
Provider  → 跟谁对话（阿里云/AWS/本地文件/K8s）
Resource  → 要创建/管理什么（ECS、VPC、DNS 记录）
Data Source → 只读查询已有东西（现有 VPC ID、可用区列表）
State     → Terraform 记录"我管了哪些资源、它们现在啥样"的账本
```


### 问答

```text
Q1  声明式和命令式的区别？
    A  命令式：告诉系统「怎么做」，一步步执行（Ansible 的 shell、脚本）。
       声明式：只描述「最终要什么」，工具自己算怎么做（Terraform、K8s）。
       声明式的价值：幂等、可重复、能算 diff（plan）。

Q2  state 是什么？为什么必须有？
    A  state 是 Terraform 记录的「配置 ↔ 真实资源」的映射表（JSON），
       里面有资源 ID、属性、依赖关系、output。
       没有 state 就无法知道「某个资源是我创建的」，也就无法算 diff 和销毁。

Q3  为什么生产环境不能把 state 放本地？
    A  ① 多人协作会冲突（每个人的本地 state 不同）
       ② CI 机器换了 state 就丢
       ③ 没有锁，并发 apply 会互相覆盖
       ④ 无法审计和备份

Q4  state 锁的作用？
    A  防止两个 apply 同时写 state。后端支持锁（如 S3+DynamoDB、COS、Terraform Cloud）。
       获取不到锁会报错或等待；中途崩溃留下的锁用 force-unlock 解。

Q5  plan 到底做了什么？
    A  三步：refresh（读真实资源状态，更新 state）→ diff（比对配置与 state）
       → 生成执行计划（哪些 create / update / destroy / replace）。
       plan 不修改真实资源，但 refresh 会读云 API。

Q6  配置漂移（drift）是什么？怎么处理？
    A  有人在控制台手改了资源，与代码不一致。
       发现：plan 时出现意外的 update，或 terraform plan -refresh-only。
       处理：要么把改动写回代码，要么 apply 覆盖回去；
       根治：禁止控制台改生产资源（用 RAM 权限限制）。

Q7  依赖关系怎么表达？
    A  隐式依赖：A 的配置里引用了 B 的属性（如 subnet_id = vpc.id），TF 自动建依赖图。
       显式依赖：depends_on，只在无法通过引用表达时用（如权限、策略）。
       执行顺序由依赖图决定，可以并行的地方会并行。

Q8  count 和 for_each 的区别？推荐哪个？
    A  count 按数组下标创建（0,1,2），删中间一个会导致后面全部重建。
       for_each 按 map/set 的 key 创建，增删只影响对应那个。
       推荐 for_each（绝大多数场景），除非是「数量固定的同构资源」。

Q9  variable、locals、output 的区别？
    A  variable：外部入参，可被 tfvars/环境变量/命令行覆盖。
       locals：内部计算的中间值，不能从外部改。
       output：对外暴露的值，可被其他 module 或 print 使用。

Q10 变量优先级？
    A  从低到高：默认值 default → terraform.tfvars → *.auto.tfvars
       → -var-file → -var → TF_VAR_ 环境变量（实际顺序 -var 最高）。

Q11 module 的 source 有哪几种？
    A  本地路径、Git（git::...?ref=v1.0）、Terraform Registry、对象存储（s3::/gcs::）。
       生产建议用 git tag 锁版本，不要用分支。

Q12 workspace 和目录隔离怎么选？
    A  workspace：一份配置多套 state，简单但环境差异难处理，state 容易误删。
       目录：每个环境独立配置 + 独立 backend，隔离彻底，权限好控。
       生产推荐目录（或 Terragrunt 管理）。

Q13 怎么锁 provider 版本？
    A  required_providers 里写 version = "~> 1.81"（允许补丁升级），
       配合 .terraform.lock.hcl 提交进仓库，保证所有人用同一个版本。

Q14 import 的局限？
    A  只把资源写进 state，不生成配置。要手写 resource 块再 import，
       然后 plan 到无 diff。模块内的资源、部分资源类型还不好 import。

Q15 taint / -replace 什么时候用？
    A  资源状态异常但配置没变（如机器卡死、磁盘损坏）时，标记强制重建。
       terraform taint <addr> 是旧命令，新版用 terraform apply -replace=<addr>。

Q16 敏感值怎么处理？
    A  variable 加 sensitive = true（输出时打码）；state 里仍是明文，
       所以 state 存储必须加密 + 限制访问；用 KMS/Vault 管密钥，
       不要把 secret 写进 tfvars 提交仓库。

Q17 大项目怎么拆？
    A  按「变更频率 + 生命周期」拆 state：
       网络层（VPC/子网，很少变）、平台层（K8s/DB）、应用层（经常变）。
       拆完用 remote state data source 或 SSM 互相引用输出。
       拆太细会导致依赖复杂，拆太粗会导致 plan 很慢、影响面大。

Q18 Terraform 和 Ansible 分工？
    A  Terraform 管「资源的存在」（VPC、VM、DB、LB）——声明式、有 state。
       Ansible 管「资源内部的配置」（装软件、改配置、起服务）——过程式、无 state。
       典型流程：TF 创建机器 → output 出 IP → 生成 inventory → Ansible 配置。

Q19 Terraform Cloud / Atlantis 是什么？
    A  都是「把 TF 流程放进 PR」的方案：PR 里自动 plan、评论 approve 后 apply、
       托管 state 和锁、记录每次变更。区别是 Cloud 是托管服务，Atlantis 自建。

Q20 常见事故有哪些？
    A  ① 本地 state 覆盖了远程 state
       ② 两个人同时 apply，没锁 → state 损坏
       ③ 误删 resource 块，apply 把生产资源销毁
       ④ count 改顺序导致全量重建
       ⑤ 控制台手改资源，下次 apply 被覆盖回去
       ⑥ provider 大版本升级，资源 schema 变了
```



### 命令

```shell
# 初始化工作目录，下载 provider、初始化 backend、安装模块
terraform init [选项]
-upgrade        # 升级 provider 和模块到允许的最新版本
-reconfigure    # 忽略已有 backend 配置，重新配置
-migrate-state  # 迁移已有 state 到新的 backend


terraform fmt [-recursive递归]  # 格式化 .tf 文件（统一缩进、对齐）
terraform validate             # 校验语法和配置合法性（不访问远端）


# 预览将要执行的操作（最重要，先看再改）
terraform plan [选项]
-out=tfplan               # 把计划保存到文件，供 apply 使用
-var="key=value"          # 传入变量
-var-file="prod.tfvars"   # 使用变量文件
-target=aws_instance.web  # 只针对指定资源做计划
-destroy                  # 预览销毁操作


# 执行变更（会再次确认）
terraform apply [选项]
-auto-approve             # 跳过确认，直接执行（CI/CD 常用）
tfplan                    # 执行之前保存的计划文件
-target=aws_instance.web  # 只应用指定资源
-refresh-only             # 刷新 state 与真实资源同步


# 销毁所有管理的基础设施（⚠️不然烧钱）
terraform destroy [选项]
-auto-approve             # 跳过确认销毁
-target=aws_instance.web  # 只销毁指定资源


# 查看当前 state 内容
terraform show [选项]
list                      # 列出 state 中所有资源
show <资源地址>            # 查看某个资源详情
mv <源> <目标>             # 重命名/移动资源（重构用）
rm <资源地址>              # 从 state 移除（不删除真实资源）
pull/push                 # 拉取/推送远端 state 到本地


terraform import <资源地址> <资源ID>  # 把已有资源导入 state
terraform output <名称> [-json输出]  # 查看 output


terraform workspace list          # 列出所有工作区
terraform workspace new <名称>     # 创建工作区
terraform workspace select <名称>  # 切换工作区
terraform workspace show          # 显示当前工作区
terraform workspace delete <名称>  # 删除工作区


terraform providers            # 列出当前配置使用的 provider
terraform providers lock       # 生成依赖锁文件 .terraform.lock.hcl
terraform graph                # 输出资源依赖图（DOT 格式）
terraform console              # 交互式控制台，测试表达式/函数
terraform version              # 查看版本
terraform -help                # 查看帮助
TF_LOG=DEBUG terraform apply   # 开启调试日志
```

### 内置函数速查

```json
# ---- 1. lookup：从 map 取值，没有就给默认 ----
locals {
  instance_type = lookup(var.env_sizes, var.env, "S5.MEDIUM4")
}


# ---- 2. templatefile：渲染模板（生成 cloud-init / inventory / 配置）----
resource "local_file" "inventory" {
  filename = "${path.module}/inventory.ini"
  content  = templatefile("${path.module}/templates/inventory.tpl", {
    hosts = tencentcloud_instance.web
  })
}


# ---- 3. cidrsubnet：按网段自动划子网（写网络模块必用）----
locals {
  # 从 10.0.0.0/16 切出 4 个 /24
  app_subnets = [for i in range(4) : cidrsubnet("10.0.0.0/16", 8, i)]
  # → 10.0.0.0/24 10.0.1.0/24 10.0.2.0/24 10.0.3.0/24
}
# cidrsubnet(prefix, newbits, netnum)
#   newbits：往右借几位（/16 → /24 是借 8）
#   netnum ：第几个子网


# ---- 4. flatten：多层列表压平 ----
locals {
  all_cidrs = flatten([for s in var.subnets : s.cidrs])
}


# ---- 5. jsonencode：生成 JSON（IAM 策略、容器配置必用）----
resource "tencentcloud_cam_policy" "readonly" {
  name = "readonly-cvm"
  policy_document = jsonencode({
    version = "2.0"
    statement = [{
      effect    = "allow"
      action    = ["cvm:Describe*"]
      resource  = ["*"]
    }]
  })
}


# ---- 6. file / filebase64：读本地文件 ----
locals {
  pub_key  = file("~/.ssh/id_rsa.pub")
  userdata = filebase64("${path.module}/cloud-init.sh")
}


# ---- 7. try / can：容错取值（属性不存在不报错）----
locals {
  public_ip = try(tencentcloud_instance.web[0].public_ip, "")
}


# ---- 8. merge / toset：合并与类型转换 ----
locals {
  tags = merge(var.common_tags, { Name = "web", Env = var.env })
  azs  = toset(["ap-guangzhou-3", "ap-guangzhou-4"])   # for_each 必须 set/map
}
```

```text
按用途速记
    取值容错   lookup / try / can / coalesce
    模板文件   templatefile / file / filebase64
    网络计算   cidrsubnet / cidrhost
    结构变换   flatten / merge / concat / toset / tolist / zipmap
    编码       jsonencode / yamlencode / base64encode
    字符串     format / join / split / replace / lower / upper / trimspace
    判断       contains / length / startswith / endswith
```

### 云厂商认证方式

```json
# ❌ 不要把 AK/SK 写进 provider 块
provider "tencentcloud" {
  secret_id  = "AKIDxxxxx"      # 会进仓库，等于泄露
  secret_key = "xxxxx"
  region     = "ap-guangzhou"
}

# ✅ provider 留空，让它从环境变量读
provider "tencentcloud" {
  region = var.region
}
```

```Shell
# 方式一：环境变量（最常用，CI 里注入 secret）
export TENCENTCLOUD_SECRET_ID="AKIDxxxxx"
export TENCENTCLOUD_SECRET_KEY="xxxxx"
terraform plan

# 方式二：CLI 配置文件（本地开发）
tccli configure
# 会写到 ~/.tccli/default.credential，terraform 会自动读

# 方式三：CI 里的角色/临时凭证（推荐）
# 云厂商 CI 通常支持 OIDC 换取临时凭证，无需长期 AK
```

```text
跨云对照（环境变量名）
    腾讯云    TENCENTCLOUD_SECRET_ID / TENCENTCLOUD_SECRET_KEY
    阿里云    ALICLOUD_ACCESS_KEY / ALICLOUD_SECRET_KEY
    AWS       AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY
```

### Terraform实战

#### 场景 1：从零建一套 VPC + 子网 + 安全组 + 实例

```json
# versions.tf —— 锁版本，团队协作必须
terraform {
  required_version = ">= 1.5"
  required_providers {
    tencentcloud = {
      source  = "tencentcloudstack/tencentcloud"
      version = "~> 1.81"
    }
  }
}

# main.tf
provider "tencentcloud" {
  region = var.region
}

variable "region" {
  type    = string
  default = "ap-guangzhou"
}

# VPC
resource "tencentcloud_vpc" "main" {
  name       = "${var.env}-vpc"
  cidr_block = "10.0.0.0/16"
}

# 两个可用区各一个子网
resource "tencentcloud_subnet" "app" {
  for_each          = toset(["ap-guangzhou-3", "ap-guangzhou-4"])
  name              = "${var.env}-app-${each.key}"
  vpc_id            = tencentcloud_vpc.main.id
  cidr_block        = each.key == "ap-guangzhou-3" ? "10.0.1.0/24" : "10.0.2.0/24"
  availability_zone = each.key
}

# 安全组：只放 22 和 80
resource "tencentcloud_security_group" "web" {
  name        = "${var.env}-web-sg"
  description = "web tier"
}

resource "tencentcloud_security_group_rule" "ssh" {
  security_group_id = tencentcloud_security_group.web.id
  type              = "ingress"
  protocol          = "tcp"
  port_range        = "22"
  cidr_ip           = "10.0.0.0/8"
}

resource "tencentcloud_security_group_rule" "http" {
  security_group_id = tencentcloud_security_group.web.id
  type              = "ingress"
  protocol          = "tcp"
  port_range        = "80"
  cidr_ip           = "0.0.0.0/0"
}

# 实例：引用上面的子网和安全组（隐式依赖，TF 自动算顺序）
resource "tencentcloud_instance" "web" {
  for_each                  = tencentcloud_subnet.app
  instance_name             = "${var.env}-web-${each.key}"
  availability_zone         = each.key
  image_id                  = "img-xxxxx"
  instance_type             = "S5.MEDIUM4"
  subnet_id                 = each.value.id
  security_groups           = [tencentcloud_security_group.web.id]
  allocate_public_ip        = false
}

output "private_ips" {
  value = { for k, v in tencentcloud_instance.web : k => v.private_ip }
}
```

#### 场景 2：多环境隔离

```Shell
# 方案 A：workspace（同一份配置，不同 state）
terraform workspace new prod
terraform workspace select prod
terraform apply -var-file=env/prod.tfvars

# 方案 B：目录隔离（推荐，环境间完全独立）
environments/
├── dev/
│   ├── main.tf        → module 调用
│   └── backend.tf
└── prod/
    ├── main.tf
    └── backend.tf
```

```hcl
# 两个环境共用同一套模块
module "app" {
  source = "../../modules/app"
  env    = "prod"
  region = "ap-guangzhou"
}
```

```text
workspace vs 目录
    workspace   简单，但 state 容易误删、难以差异化配置
    目录         干净，环境完全隔离，CI 好做权限控制 —— 生产推荐
```

#### 场景 3：远程 state + 锁

```hcl
# backend.tf
terraform {
  backend "cos" {
    bucket = "tfstate-1300000000"
    key    = "prod/terraform.tfstate"
    region = "ap-guangzhou"
  }
}
```

```text
为什么必须远程
    · 本地 state 只有你有，别人 apply 会冲突
    · CI 里跑，机器换了 state 就丢了
    · 没有锁，两个人同时 apply 会互相覆盖

锁的作用
    apply 时加锁，第二个 apply 会等待或报错，防止并发写坏 state
```

```Shell
# 初始化后端（迁移本地 state 到远程）
terraform init -migrate-state

# 手动解卡（apply 中途崩了会留锁）
terraform force-unlock <LOCK_ID>
```

#### 场景 4：模块化

```text
modules/
└── app/
    ├── main.tf       资源定义
    ├── variables.tf  入参（必须有 description 和 type）
    ├── outputs.tf    出参
    └── README.md
```

```hcl
# modules/app/variables.tf
variable "env" {
  type        = string
  description = "环境名：dev/test/prod"
}

variable "instance_count" {
  type        = number
  default     = 2
  description = "实例数量"
}

# modules/app/outputs.tf
output "instance_ids" {
  value = tencentcloud_instance.web[*].id
}

# 调用
module "app_prod" {
  source         = "../../modules/app"
  env            = "prod"
  instance_count = 4
}
```

```Shell
# source 的四种写法
source = "./modules/app"                      # 本地
source = "git::https://git.example.com/tf/mod-app.git?ref=v1.2.0"   # git
source = "terraform-aws-modules/vpc/aws"      # registry
source = "s3::https://s3.../mod.zip"          # 对象存储
```

#### 场景 5：import 现有资源

```Shell
# 手工创建的资源纳入 TF 管理
terraform import tencentcloud_instance.web ins-xxxxx

# 批量（TF 1.5+）
```

```hcl
import {
  to = tencentcloud_instance.web
  id = "ins-xxxxx"
}
```

```text
⚠️ import 只写 state，不生成配置
    正确顺序：先照着现有资源手写 resource 块 → import → terraform plan
    如果 plan 显示有 diff，说明配置写得和实际不一致，继续改到无 diff 为止
    不能「先 import 再让 TF 生成配置」——那会让 TF 以为资源不存在而销毁
```

#### 场景 6：CI 里跑（plan 审批后 apply）

```Shell
# CI 里标准流程
terraform init
terraform validate
terraform fmt -check
terraform plan -out=tfplan        # 存成文件，apply 时用同一个 plan
# 人工审批
terraform apply tfplan

# 注意
# · plan 和 apply 之间资源可能变了 → apply 会报错，需要重新 plan
# · 生产环境必须「plan 存档 → 审批 → apply 同一份 plan」
# · 敏感变量从 CI secret 注入，不要写进 tfvars 提交
```

```text
常用配套工具
    Atlantis      PR 里自动跑 plan，评论 approve 后 apply
    Terraform Cloud / Spacelift   托管 state + 审批流 + 策略检查
    OPA / Sentinel                 强制策略（如禁止开公网、必须打标签）
```

