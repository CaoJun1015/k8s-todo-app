# Terraform + Ansible 基础设施即代码（IaC）完整指南

> **适用人群**：有 Linux 基础、了解云计算概念的运维/开发人员  
> **预计学习时间**：12-16 小时  
> **学习曲线**：中等（Terraform 较陡，Ansible 相对平缓）  
> **成本估算**：Terraform 开源版免费，Ansible 开源版免费；云资源费用按使用量计

---

## 一、为什么需要基础设施即代码

### 1.1 传统运维的痛点

回想一下你手动部署服务器的场景：登录云控制台、点点点创建实例、SSH 上去装软件、改配置文件、重启服务。如果要部署 10 台呢？如果要部署到 3 个不同区域呢？如果测试环境要和生产环境保持一致呢？

传统方式的问题：
- **不可重复**：每次手动操作都可能有细微差异
- **不可审计**：谁在什么时候改了什么，很难追溯
- **不可版本化**：配置变更无法像代码一样回滚
- **效率低下**：环境搭建耗时长，容易出错

### 1.2 IaC 的核心理念

基础设施即代码（Infrastructure as Code）的核心思想很简单：**用代码来定义和管理基础设施**。

就像你用 Git 管理代码版本一样，你也可以用代码来管理：
- 云服务器（EC2、ECS、VM）
- 网络配置（VPC、子网、安全组）
- 存储资源（对象存储、数据库）
- 负载均衡、CDN 等中间件

**好处**：
- **版本控制**：所有基础设施变更有迹可循
- **可重复执行**：同样的代码，产出同样的环境
- **自动化**：减少人工操作，降低出错概率
- **协作友好**：团队成员可以 Code Review 基础设施变更

### 1.3 Terraform vs Ansible：各司其职

| 维度 | Terraform | Ansible |
|------|-----------|---------|
| **定位** | 基础设施编排（Infrastructure Provisioning） | 配置管理（Configuration Management） |
| **工作方式** | 声明式（你想要什么状态） | 过程式（你怎么达到这个状态） |
| **状态管理** | 有状态，记录当前资源状态 | 无状态，每次执行都检查当前状态 |
| **典型场景** | 创建云服务器、网络、数据库 | 安装软件、配置服务、部署应用 |
| **类比** | 建筑师画蓝图 | 装修工人做室内装修 |

**最佳实践**：用 Terraform 创建基础设施，用 Ansible 配置和部署应用。两者配合使用，各取所长。

---

## 二、Terraform 基础与实践

### 2.1 核心概念

#### Provider（提供者）

Provider 是 Terraform 与云平台 API 交互的插件。每个云厂商（AWS、Azure、GCP、阿里云、腾讯云）都有对应的 Provider。

```hcl
# 定义阿里云 Provider
terraform {
  required_providers {
    alicloud = {
      source  = "aliyun/alicloud"
      version = "~> 1.200"
    }
  }
}

provider "alicloud" {
  region     = "cn-hangzhou"
  access_key = var.access_key
  secret_key = var.secret_key
}
```

#### Resource（资源）

Resource 是你要创建的具体资源，比如一台服务器、一个安全组、一个数据库。

```hcl
# 创建一个安全组
resource "alicloud_security_group" "default" {
  name        = "default-sg"
  description = "Default security group"
  vpc_id      = alicloud_vpc.main.id
}

# 创建一台 ECS 服务器
resource "alicloud_instance" "web" {
  count                      = 2
  instance_name              = "web-${count.index + 1}"
  instance_type              = "ecs.t6-c1m2.large"
  image_id                   = "ubuntu_22_04_x64_20G_alibase_20240101.vhd"
  security_groups            = [alicloud_security_group.default.id]
  vswitch_id                 = alicloud_vswitch.main.id
  internet_max_bandwidth_out = 10
  
  tags = {
    Environment = "production"
    Role        = "web"
  }
}
```

#### State（状态）

State 是 Terraform 记录当前基础设施状态的文件。它知道你已经创建了哪些资源、资源的当前配置是什么。

```bash
# 查看当前状态
terraform state list

# 查看某个资源的详细状态
terraform state show alicloud_instance.web[0]

# 导入已有资源到状态管理
terraform import alicloud_instance.existing i-xxxxxxxxxxxx
```

**警告**：State 文件非常重要，丢失它会导致 Terraform 无法管理已有资源。生产环境务必配置远程 Backend。

### 2.2 完整示例：创建阿里云 ECS 实例

创建一个项目目录，结构如下：

```
terraform-ecs/
├── main.tf           # 主配置文件
├── variables.tf      # 变量定义
├── outputs.tf        # 输出定义
├── terraform.tfvars  # 变量值（不要提交到 Git）
└── versions.tf       # 版本要求
```

**versions.tf**：

```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    alicloud = {
      source  = "aliyun/alicloud"
      version = "~> 1.200"
    }
  }
  
  # 远程 Backend 配置（推荐）
  backend "oss" {
    bucket = "your-terraform-state-bucket"
    prefix = "ecs-demo"
    region = "cn-hangzhou"
  }
}
```

**variables.tf**：

```hcl
variable "access_key" {
  description = "阿里云 Access Key"
  type        = string
  sensitive   = true
}

variable "secret_key" {
  description = "阿里云 Secret Key"
  type        = string
  sensitive   = true
}

variable "region" {
  description = "部署区域"
  type        = string
  default     = "cn-hangzhou"
}

variable "instance_count" {
  description = "ECS 实例数量"
  type        = number
  default     = 2
}

variable "instance_type" {
  description = "ECS 实例规格"
  type        = string
  default     = "ecs.t6-c1m2.large"
}
```

**main.tf**：

```hcl
provider "alicloud" {
  region     = var.region
  access_key = var.access_key
  secret_key = var.secret_key
}

# 创建 VPC
resource "alicloud_vpc" "main" {
  vpc_name   = "terraform-vpc"
  cidr_block = "172.16.0.0/12"
}

# 创建交换机
resource "alicloud_vswitch" "main" {
  vswitch_name = "terraform-vswitch"
  vpc_id       = alicloud_vpc.main.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_zones.available.zones[0].id
}

# 查询可用区
data "alicloud_zones" "available" {
  available_resource_creation = "VSwitch"
}

# 创建安全组
resource "alicloud_security_group" "web" {
  name        = "web-security-group"
  description = "Allow HTTP, HTTPS and SSH"
  vpc_id      = alicloud_vpc.main.id
}

# 安全组规则：允许 SSH
resource "alicloud_security_group_rule" "ssh" {
  type              = "ingress"
  ip_protocol       = "tcp"
  port_range        = "22/22"
  cidr_ip           = "0.0.0.0/0"
  security_group_id = alicloud_security_group.web.id
}

# 安全组规则：允许 HTTP
resource "alicloud_security_group_rule" "http" {
  type              = "ingress"
  ip_protocol       = "tcp"
  port_range        = "80/80"
  cidr_ip           = "0.0.0.0/0"
  security_group_id = alicloud_security_group.web.id
}

# 创建 ECS 实例
resource "alicloud_instance" "web" {
  count                = var.instance_count
  instance_name        = "web-${count.index + 1}"
  instance_type        = var.instance_type
  image_id             = "ubuntu_22_04_x64_20G_alibase_20240101.vhd"
  security_groups      = [alicloud_security_group.web.id]
  vswitch_id           = alicloud_vswitch.main.id
  system_disk_category = "cloud_essd"
  system_disk_size     = 40
  
  internet_charge_type       = "PayByTraffic"
  internet_max_bandwidth_out = 10
  
  # 使用 cloud-init 初始化
  user_data = base64encode(<<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y python3 python3-pip
  EOF
  )
  
  tags = {
    Environment = "production"
    Role        = "web"
    ManagedBy   = "terraform"
  }
}
```

**outputs.tf**：

```hcl
output "instance_ids" {
  description = "ECS 实例 ID 列表"
  value       = alicloud_instance.web[*].id
}

output "public_ips" {
  description = "ECS 公网 IP 列表"
  value       = alicloud_instance.web[*].public_ip
}

output "security_group_id" {
  description = "安全组 ID"
  value       = alicloud_security_group.web.id
}
```

**terraform.tfvars**（根据实际情况填写）：

```hcl
access_key      = "your-access-key"
secret_key      = "your-secret-key"
region          = "cn-hangzhou"
instance_count  = 2
instance_type   = "ecs.t6-c1m2.large"
```

### 2.3 Terraform 工作流程

```bash
# 1. 初始化（下载 Provider 插件）
terraform init

# 2. 格式化代码
terraform fmt

# 3. 验证配置
terraform validate

# 4. 预览变更（非常重要！）
terraform plan

# 5. 应用变更
terraform apply

# 6. 查看输出
terraform output

# 7. 销毁所有资源（测试完记得清理）
terraform destroy
```

### 2.4 状态管理与远程 Backend

本地 State 文件（terraform.tfstate）不适合团队协作。推荐使用远程 Backend：

```hcl
# 阿里云 OSS Backend
terraform {
  backend "oss" {
    bucket              = "your-terraform-state-bucket"
    prefix              = "project-name"
    region              = "cn-hangzhou"
    encrypt             = true
    tablestore_endpoint = "https://tf-state-lock.cn-hangzhou.ots.aliyuncs.com"
    tablestore_table    = "terraform_lock"
  }
}
```

**State 锁定**：使用 TableStore 实现状态锁定，防止多人同时操作导致冲突。

---

## 三、Ansible 基础与实践

### 3.1 核心概念

#### Inventory（主机清单）

Inventory 定义了你要管理的主机列表和分组。

**inventory/hosts.yml**：

```yaml
all:
  children:
    webservers:
      hosts:
        web-1:
          ansible_host: 1.2.3.4
          ansible_user: root
        web-2:
          ansible_host: 1.2.3.5
          ansible_user: root
      vars:
        http_port: 80
        app_env: production
    
    dbservers:
      hosts:
        db-master:
          ansible_host: 1.2.3.10
          ansible_user: root
          mysql_role: master
        db-slave:
          ansible_host: 1.2.3.11
          ansible_user: root
          mysql_role: slave
```

#### Playbook（剧本）

Playbook 是 Ansible 的配置管理脚本，用 YAML 格式编写。

```yaml
# playbook.yml
---
- name: 配置 Web 服务器
  hosts: webservers
  become: yes
  vars:
    nginx_version: "1.24"
    app_name: "myapp"
  
  tasks:
    - name: 安装 Nginx
      apt:
        name: nginx={{ nginx_version }}.*
        state: present
        update_cache: yes
      
    - name: 复制 Nginx 配置
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: '0644'
      notify: Restart Nginx
      
    - name: 确保 Nginx 运行
      service:
        name: nginx
        state: started
        enabled: yes
  
  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

#### Role（角色）

Role 是组织 Playbook 的最佳方式，将任务、变量、文件、模板等按功能模块化。

```
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── files/
    │   └── index.html
    ├── vars/
    │   └── main.yml
    └── defaults/
        └── main.yml
```

### 3.2 完整示例：Nginx + Node.js 应用部署

**目录结构**：

```
ansible-deploy/
├── inventory/
│   ├── production.yml
│   └── staging.yml
├── playbooks/
│   └── site.yml
├── roles/
│   ├── common/
│   │   ├── tasks/main.yml
│   │   └── handlers/main.yml
│   ├── nginx/
│   │   ├── tasks/main.yml
│   │   ├── templates/nginx.conf.j2
│   │   └── handlers/main.yml
│   └── nodejs/
│       ├── tasks/main.yml
│       ├── templates/app.service.j2
│       └── vars/main.yml
└── ansible.cfg
```

**ansible.cfg**：

```ini
[defaults]
inventory = inventory/production.yml
remote_user = root
host_key_checking = False
retry_files_enabled = False
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts_cache
fact_caching_timeout = 3600

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True
control_path = /tmp/ansible-ssh-%%h-%%p-%%r
```

**roles/common/tasks/main.yml**：

```yaml
---
- name: 更新 apt 缓存
  apt:
    update_cache: yes
    cache_valid_time: 3600

- name: 安装基础软件包
  apt:
    name:
      - curl
      - wget
      - git
      - vim
      - htop
      - net-tools
      - software-properties-common
      - unattended-upgrades
    state: present

- name: 设置时区
  timezone:
    name: Asia/Shanghai

- name: 配置 NTP 时间同步
  apt:
    name: chrony
    state: present
  
- name: 启动 chrony 服务
  service:
    name: chrony
    state: started
    enabled: yes

- name: 配置系统参数
  sysctl:
    name: "{{ item.name }}"
    value: "{{ item.value }}"
    state: present
    reload: yes
  loop:
    - { name: 'net.ipv4.tcp_max_syn_backlog', value: '65535' }
    - { name: 'net.core.somaxconn', value: '65535' }
    - { name: 'net.ipv4.tcp_tw_reuse', value: '1' }
    - { name: 'vm.swappiness', value: '10' }
```

**roles/nginx/tasks/main.yml**：

```yaml
---
- name: 添加 Nginx 官方源
  apt_key:
    url: https://nginx.org/keys/nginx_signing.key
    state: present

- name: 添加 Nginx APT 源
  apt_repository:
    repo: "deb https://nginx.org/packages/mainline/ubuntu/ jammy nginx"
    state: present

- name: 安装 Nginx
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: 创建网站目录
  file:
    path: /var/www/{{ app_name }}
    state: directory
    owner: www-data
    group: www-data
    mode: '0755'

- name: 部署 Nginx 配置
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/{{ app_name }}.conf
    owner: root
    group: root
    mode: '0644'
  notify: Reload Nginx

- name: 删除默认配置
  file:
    path: /etc/nginx/conf.d/default.conf
    state: absent
  notify: Reload Nginx

- name: 启动 Nginx 服务
  service:
    name: nginx
    state: started
    enabled: yes
```

**roles/nginx/templates/nginx.conf.j2**：

```nginx
upstream {{ app_name }}_backend {
    {% for host in groups['webservers'] %}
    server {{ hostvars[host]['ansible_host'] }}:{{ app_port }};
    {% endfor %}
}

server {
    listen 80;
    server_name {{ domain_name | default('_') }};
    
    access_log /var/log/nginx/{{ app_name }}_access.log;
    error_log /var/log/nginx/{{ app_name }}_error.log;
    
    location / {
        proxy_pass http://{{ app_name }}_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 90;
    }
    
    location /static/ {
        alias /var/www/{{ app_name }}/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

**roles/nodejs/tasks/main.yml**：

```yaml
---
- name: 安装 Node.js 18.x
  shell: |
    curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
    apt-get install -y nodejs
  args:
    creates: /usr/bin/node

- name: 验证 Node.js 版本
  command: node --version
  register: node_version
  changed_when: false

- name: 显示 Node.js 版本
  debug:
    msg: "Node.js version: {{ node_version.stdout }}"

- name: 创建应用用户
  user:
    name: "{{ app_user | default('deploy') }}"
    shell: /bin/bash
    system: yes

- name: 创建应用目录
  file:
    path: /opt/{{ app_name }}
    state: directory
    owner: "{{ app_user | default('deploy') }}"
    group: "{{ app_user | default('deploy') }}"
    mode: '0755'

- name: 同步应用代码
  synchronize:
    src: "{{ playbook_dir }}/../../app/"
    dest: /opt/{{ app_name }}/
    rsync_opts:
      - "--exclude=node_modules"
      - "--exclude=.git"
  delegate_to: localhost

- name: 安装应用依赖
  npm:
    path: /opt/{{ app_name }}
    state: present
    production: yes
  become_user: "{{ app_user | default('deploy') }}"

- name: 部署 Systemd 服务
  template:
    src: app.service.j2
    dest: /etc/systemd/system/{{ app_name }}.service
    owner: root
    group: root
    mode: '0644'
  notify: Restart App

- name: 启动应用服务
  systemd:
    name: "{{ app_name }}"
    state: started
    enabled: yes
    daemon_reload: yes
```

**roles/nodejs/templates/app.service.j2**：

```ini
[Unit]
Description={{ app_name }} Node.js Application
Documentation=https://github.com/your-org/{{ app_name }}
After=network.target

[Service]
Type=simple
User={{ app_user | default('deploy') }}
Group={{ app_user | default('deploy') }}
WorkingDirectory=/opt/{{ app_name }}
ExecStart=/usr/bin/node /opt/{{ app_name }}/server.js
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=10
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier={{ app_name }}
Environment=NODE_ENV={{ app_env | default('production') }}
Environment=PORT={{ app_port | default(3000) }}

[Install]
WantedBy=multi-user.target
```

**playbooks/site.yml**：

```yaml
---
- name: 配置 Web 服务器基础环境
  hosts: webservers
  roles:
    - common
    - nginx

- name: 部署 Node.js 应用
  hosts: webservers
  roles:
    - nodejs
  vars:
    app_name: "myapp"
    app_port: 3000
    app_env: "production"
    domain_name: "example.com"
```

### 3.3 Ansible 常用命令

```bash
# 测试连接
ansible all -m ping

# 执行 Playbook
ansible-playbook playbooks/site.yml

# 指定 Inventory
ansible-playbook -i inventory/staging.yml playbooks/site.yml

# 干跑模式（只显示要做什么，不实际执行）
ansible-playbook playbooks/site.yml --check

# 逐步执行（每一步都确认）
ansible-playbook playbooks/site.yml --step

# 只执行特定 Tag
ansible-playbook playbooks/site.yml --tags "nginx,deploy"

# 限制执行主机
ansible-playbook playbooks/site.yml --limit "web-1"

# 使用 Vault 加密敏感信息
ansible-vault create secrets.yml
ansible-vault edit secrets.yml
ansible-playbook playbooks/site.yml --ask-vault-pass
```

---

## 四、Terraform + Ansible 联合作战

### 4.1 工作流程设计

```
┌─────────────────────────────────────────────────────────────────┐
│                      IaC 工作流程                                │
├─────────────────────────────────────────────────────────────────┤
│  1. Terraform 创建基础设施                                       │
│     └─ VPC、子网、安全组、ECS 实例                                │
│                                                                 │
│  2. Terraform 输出 Inventory                                    │
│     └─ 生成 Ansible 可用的主机清单                                │
│                                                                 │
│  3. Ansible 配置和部署                                           │
│     └─ 安装软件、配置服务、部署应用                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Terraform 自动生成 Ansible Inventory

**outputs.tf** 添加：

```hcl
# 生成 Ansible Inventory 文件
resource "local_file" "ansible_inventory" {
  content = templatefile("${path.module}/inventory.tpl", {
    webservers = alicloud_instance.web[*]
    db_servers = alicloud_instance.db[*]
  })
  filename = "${path.module}/../ansible-deploy/inventory/production.yml"
}
```

**inventory.tpl** 模板：

```yaml
all:
  children:
    webservers:
      hosts:
%{ for instance in webservers ~}
        ${instance.instance_name}:
          ansible_host: ${instance.public_ip}
          private_ip: ${instance.private_ip}
          instance_id: ${instance.id}
%{ endfor ~}
      vars:
        app_env: production
        app_port: 3000
    
    dbservers:
      hosts:
%{ for instance in db_servers ~}
        ${instance.instance_name}:
          ansible_host: ${instance.public_ip}
          private_ip: ${instance.private_ip}
          instance_id: ${instance.id}
%{ endfor ~}
```

### 4.3 完整部署脚本

**deploy.sh**：

```bash
#!/bin/bash
set -e

echo "=== Step 1: Terraform Apply ==="
cd terraform-ecs
terraform init
terraform plan -out=tfplan
terraform apply tfplan
cd ..

echo "=== Step 2: Wait for SSH Ready ==="
# 从 Terraform output 获取 IP
IPS=$(cd terraform-ecs && terraform output -json public_ips | jq -r '.[]')
for ip in $IPS; do
    echo "Waiting for SSH on $ip..."
    for i in $(seq 1 30); do
        if ssh -o StrictHostKeyChecking=no -o ConnectTimeout=5 root@$ip "echo ok" 2>/dev/null; then
            echo "SSH ready on $ip"
            break
        fi
        sleep 10
    done
done

echo "=== Step 3: Ansible Deploy ==="
cd ansible-deploy
ansible-playbook playbooks/site.yml
cd ..

echo "=== Deployment Complete ==="
```

### 4.4 最佳实践

1. **代码组织**：
   ```
   infrastructure/
   ├── terraform/
   │   ├── modules/          # 可复用模块
   │   ├── environments/     # 环境配置
   │   │   ├── dev/
   │   │   ├── staging/
   │   │   └── prod/
   │   └── global/           # 全局资源
   └── ansible/
       ├── inventory/
       ├── roles/
       ├── playbooks/
       └── group_vars/
   ```

2. **敏感信息管理**：
   - Terraform：使用 `terraform.tfvars` 并加入 `.gitignore`，或使用云厂商的 Secret Manager
   - Ansible：使用 `ansible-vault` 加密敏感变量

3. **状态管理**：
   - Terraform：使用远程 Backend + 状态锁定
   - Ansible：无状态设计，每次执行都是幂等的

4. **环境隔离**：
   - 使用 Terraform Workspace 或目录隔离不同环境
   - 使用不同的 Inventory 文件区分环境

---

## 五、故障排查

### 5.1 Terraform 常见问题

**问题 1：State 锁冲突**
```bash
# 错误信息：Error: Error acquiring the state lock
# 解决方案：确认没有其他人执行后，手动解锁
terraform force-unlock LOCK_ID
```

**问题 2：Provider 版本不兼容**
```bash
# 错误信息：Provider version constraints cannot be satisfied
# 解决方案：更新 Provider
terraform init -upgrade
```

**问题 3：资源漂移（Drift）**
```bash
# 检测实际状态与代码定义的差异
terraform plan -refresh-only

# 导入已有资源
terraform import alicloud_instance.existing i-xxxxxxxxxxxx
```

### 5.2 Ansible 常见问题

**问题 1：SSH 连接失败**
```bash
# 检查 SSH 连接
ansible all -m ping -vvv

# 常见原因：
# 1. 安全组未开放 22 端口
# 2. SSH 密钥权限错误（chmod 600）
# 3. known_hosts 记录冲突
```

**问题 2：权限问题**
```yaml
# 确保使用 become 提权
- hosts: all
  become: yes
  tasks:
    - name: This will run as root
      apt:
        name: nginx
        state: present
```

**问题 3：任务执行超时**
```ini
# ansible.cfg 中增加超时配置
[defaults]
timeout = 30

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o ServerAliveInterval=30
```

---

## 六、学习资源

### 官方文档
- [Terraform 官方文档](https://developer.hashicorp.com/terraform/docs)
- [Ansible 官方文档](https://docs.ansible.com/)
- [阿里云 Terraform Provider](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)

### 推荐书籍
- 《Terraform: Up & Running》（Yevgeniy Brikman）
- 《Ansible: Up and Running》（Lorin Hochstein, René Moser）

### 实践项目
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/) - 社区 Role 仓库

### 认证考试
- **HashiCorp Certified: Terraform Associate**
- **Red Hat Certified Specialist in Ansible Automation**

---

## 七、成本与适用场景

### 成本估算
- **工具成本**：Terraform 和 Ansible 开源版完全免费
- **云资源成本**：按实际使用量计费，建议使用按量付费或抢占式实例测试
- **学习成本**：约 40-60 小时达到基本熟练

### 适用场景
- **推荐使用**：
  - 多环境管理（开发/测试/生产）
  - 团队协作的基础设施管理
  - 需要频繁变更的动态基础设施
  - 多云/混合云架构

- **可能过重**：
  - 单机部署的简单应用
  - 一次性临时环境
  - 团队只有一人且环境极少变更

### 学习路线建议
1. **Week 1-2**：Terraform 基础，完成简单的云服务器创建
2. **Week 3-4**：Ansible 基础，完成服务器配置自动化
3. **Week 5-6**：两者联合使用，完成端到端部署流程
4. **Week 7-8**：深入 State 管理、Role 设计、CI/CD 集成

---

> **最后的话**：IaC 不是一蹴而就的，从简单的脚本开始，逐步完善。当你习惯了用代码管理基础设施，你会发现自己再也不想回到手动操作的时代了。
