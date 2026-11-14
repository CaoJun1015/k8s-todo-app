# Prometheus + Grafana 监控系统搭建指南

> **适用人群**：运维工程师、SRE、云原生方向求职者  
> **学习曲线**：中等（需要基础 Linux 和 Docker 知识）  
> **成本**：完全免费开源  
> **适用场景**：服务器监控、容器监控、应用性能监控、告警通知

---

## 一、为什么 Prometheus + Grafana 是运维必备技能

在运维和云原生领域，Prometheus 已经成为事实上的监控标准。CNCF（云原生计算基金会）将其列为继 Kubernetes 之后第二个毕业项目，几乎所有主流云平台和容器编排工具都原生支持 Prometheus 格式。

**面试高频问题**：
- "你们的监控系统是怎么搭建的？"
- "Prometheus 的数据模型是什么？"
- "如何配置告警规则？"

掌握这套组合，能直接证明你具备生产环境可观测性建设能力。

**与其他方案对比**：

| 方案 | 成本 | 扩展性 | 生态 | 学习难度 |
|------|------|--------|------|----------|
| Prometheus + Grafana | 免费 | 优秀 | 最活跃 | 中等 |
| Zabbix | 免费 | 一般 | 成熟 | 较高 |
| Datadog | 昂贵 | 优秀 | 丰富 | 低 |
| AWS CloudWatch | 按量付费 | 一般 | AWS 生态 | 低 |

---

## 二、Prometheus 架构与核心概念

### 2.1 架构总览

```
                    ┌─────────────────┐
                    │   Alertmanager  │
                    │   (告警路由)     │
                    └────────▲────────┘
                             │ 告警推送
┌──────────────┐    ┌────────┴────────┐    ┌──────────────┐
│ Node Exporter│◄───│   Prometheus    │───►│   Grafana    │
│ (主机指标)    │ 拉取│   (时序数据库)   │ 查询│   (可视化)   │
└──────────────┘    └────────▲────────┘    └──────────────┘
                             │ 拉取
                    ┌────────┴────────┐
                    │  各种 Exporter   │
                    │ cAdvisor/MySQL..│
                    └─────────────────┘
```

**核心设计哲学**：Pull 模型。Prometheus 主动去拉取（scrape）指标，而不是等应用推送。这样做的好处是：
- Prometheus 掌握主动权，可以控制采集频率
- 目标服务不需要知道 Prometheus 的地址
- 更容易做服务发现和健康检查

### 2.2 数据模型

Prometheus 存储的是**时间序列数据**，每条数据由两部分组成：

```
指标名{标签1="值1", 标签2="值2"} 数值 时间戳
```

实际例子：

```
node_cpu_seconds_total{cpu="0", mode="idle"} 123456.78 1690000000
http_requests_total{method="GET", path="/api", status="200"} 1024 1690000000
```

**四种指标类型**：

| 类型 | 用途 | 示例 |
|------|------|------|
| Counter | 只增不减的计数器 | 请求总数、错误总数 |
| Gauge | 可增可减的瞬时值 | CPU 使用率、内存占用 |
| Histogram | 分桶统计分布 | 请求延迟分布 |
| Summary | 客户端计算的分位数 | P99 延迟 |

### 2.3 PromQL 查询语言

PromQL 是 Prometheus 的查询语言，掌握它是面试加分项：

```promql
# CPU 使用率（排除空闲）
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 内存使用率
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# 磁盘使用率
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# HTTP 请求速率（每秒）
rate(http_requests_total[5m])

# 错误率
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

---

## 三、环境准备

### 3.1 硬件建议

| 组件 | 最低配置 | 推荐配置 |
|------|----------|----------|
| Prometheus | 2C4G | 4C8G |
| Grafana | 1C2G | 2C4G |
| 存储 | 50GB SSD | 100GB+ SSD |

**存储估算公式**：`存储量 = 活跃时间序列数 × 每序列字节数 × 保留时间`

粗略估算：1000 个时间序列保留 15 天，约需 10GB 空间。

### 3.2 软件要求

```bash
# 操作系统
Ubuntu 22.04 LTS / CentOS Stream 9 / Debian 12

# 必需软件
Docker >= 24.0
Docker Compose >= 2.20

# 安装 Docker（Ubuntu）
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# 重新登录使用户组生效
```

### 3.3 目录结构规划

```bash
sudo mkdir -p /opt/monitoring/{prometheus,grafana,alertmanager}
sudo chown -R $USER:$USER /opt/monitoring
```

---

## 四、安装配置

### 4.1 Docker Compose 编排文件

创建文件 `/opt/monitoring/docker-compose.yml`：

```yaml
version: '3.8'

services:
  # ==================== Prometheus ====================
  prometheus:
    image: prom/prometheus:v2.53.0
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/alert_rules.yml:/etc/prometheus/alert_rules.yml:ro
      - ./prometheus/data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-lifecycle'       # 支持热加载配置
      - '--web.enable-admin-api'       # 启用管理 API
    networks:
      - monitoring

  # ==================== Alertmanager ====================
  alertmanager:
    image: prom/alertmanager:v0.27.0
    container_name: alertmanager
    restart: unless-stopped
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
      - ./alertmanager/data:/alertmanager
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--storage.path=/alertmanager'
    networks:
      - monitoring

  # ==================== Grafana ====================
  grafana:
    image: grafana/grafana:11.1.0
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=Admin@123456
      - GF_INSTALL_PLUGINS=grafana-clock-panel,grafana-piechart-panel
    volumes:
      - ./grafana/data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - monitoring

  # ==================== Node Exporter ====================
  node-exporter:
    image: prom/node-exporter:v1.8.1
    container_name: node-exporter
    restart: unless-stopped
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    networks:
      - monitoring

  # ==================== cAdvisor ====================
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.49.1
    container_name: cadvisor
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    privileged: true
    devices:
      - /dev/kmsg
    networks:
      - monitoring

networks:
  monitoring:
    driver: bridge
```

### 4.2 Prometheus 配置文件

创建文件 `/opt/monitoring/prometheus/prometheus.yml`：

```yaml
global:
  scrape_interval: 15s        # 全局采集间隔
  evaluation_interval: 15s    # 规则评估间隔
  scrape_timeout: 10s         # 采集超时

# 告警规则文件
rule_files:
  - "alert_rules.yml"

# Alertmanager 配置
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

# 采集目标
scrape_configs:
  # Prometheus 自身监控
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # 主机指标
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
        labels:
          instance: 'local-host'

  # 容器指标
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  # 采集其他远程主机的 Node Exporter
  # - job_name: 'remote-nodes'
  #   static_configs:
  #     - targets: ['192.168.1.101:9100', '192.168.1.102:9100']
  #       labels:
  #           env: 'production'

  # 基于文件的服务发现（动态添加目标）
  # - job_name: 'file-sd'
  #   file_sd_configs:
  #     - files:
  #         - /etc/prometheus/targets/*.json
  #       refresh_interval: 30s
```

### 4.3 告警规则配置

创建文件 `/opt/monitoring/prometheus/alert_rules.yml`：

```yaml
groups:
  - name: host-alerts
    rules:
      # CPU 使用率过高
      - alert: HighCpuUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU 使用率过高 ({{ $labels.instance }})"
          description: "CPU 使用率超过 80%，当前值: {{ $value | printf \"%.1f\" }}%"

      # 内存使用率过高
      - alert: HighMemoryUsage
        expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "内存使用率过高 ({{ $labels.instance }})"
          description: "内存使用率超过 85%，当前值: {{ $value | printf \"%.1f\" }}%"

      # 磁盘空间不足
      - alert: DiskSpaceLow
        expr: (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes) * 100 > 85
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "磁盘空间不足 ({{ $labels.instance }})"
          description: "挂载点 {{ $labels.mountpoint }} 使用率超过 85%，当前值: {{ $value | printf \"%.1f\" }}%"

      # 实例宕机
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "实例宕机 ({{ $labels.instance }})"
          description: "{{ $labels.job }} 的 {{ $labels.instance }} 已停止响应超过 1 分钟"

  - name: container-alerts
    rules:
      # 容器重启过于频繁
      - alert: ContainerRestarting
        expr: increase(container_restart_count[1h]) > 3
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "容器频繁重启 ({{ $labels.name }})"
          description: "容器 {{ $labels.name }} 在过去 1 小时内重启了 {{ $value }} 次"
```

### 4.4 Alertmanager 配置

创建文件 `/opt/monitoring/alertmanager/alertmanager.yml`：

```yaml
global:
  resolve_timeout: 5m

# 告警路由
route:
  receiver: 'default'
  group_by: ['alertname', 'instance']
  group_wait: 30s          # 等待多久发送同组第一条告警
  group_interval: 5m       # 同组告警间隔
  repeat_interval: 4h      # 重复告警间隔

  routes:
    # critical 告警走钉钉/企业微信
    - match:
        severity: critical
      receiver: 'critical-webhook'
      repeat_interval: 1h

# 接收器配置
receivers:
  # 默认接收器（仅日志）
  - name: 'default'
    webhook_configs:
      - url: 'http://localhost:9095/alert'  # 可替换为实际 webhook

  # 紧急告警（企业微信/钉钉 Webhook 示例）
  - name: 'critical-webhook'
    webhook_configs:
      # 企业微信机器人 Webhook
      - url: 'https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=YOUR_KEY'
        send_resolved: true
      # 钉钉机器人 Webhook（需要加 /dingtalk/ 前缀，配合 prometheus-webhook-dingtalk）
      # - url: 'http://dingtalk-webhook:8060/dingtalk/ops/send'
      #   send_resolved: true

  # 邮件告警（可选）
  # - name: 'email'
  #   email_configs:
  #     - to: 'your-email@example.com'
  #       from: 'alertmanager@example.com'
  #       smarthost: 'smtp.example.com:587'
  #       auth_username: 'alertmanager@example.com'
  #       auth_password: 'your-password'

# 告警抑制规则
inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'instance']
```

### 4.5 启动服务

```bash
cd /opt/monitoring

# 启动所有服务
docker compose up -d

# 查看运行状态
docker compose ps

# 查看日志
docker compose logs -f prometheus

# 验证 Prometheus 配置
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml

# 验证告警规则
docker exec prometheus promtool check rules /etc/prometheus/alert_rules.yml
```

**验证访问**：
- Prometheus：`http://your-ip:9090`
- Grafana：`http://your-ip:3000`（账号 `admin`，密码 `Admin@123456`）
- Node Exporter 指标：`http://your-ip:9100/metrics`
- cAdvisor：`http://your-ip:8080`

---

## 五、Grafana 配置与使用

### 5.1 添加 Prometheus 数据源

1. 登录 Grafana（首次登录会要求修改密码）
2. 左侧菜单 → Configuration → Data Sources → Add data source
3. 选择 Prometheus
4. URL 填写：`http://prometheus:9090`（Docker 内部网络）
5. 点击 "Save & Test"，显示绿色 "Data source is working" 即成功

### 5.2 导入推荐 Dashboard

Grafana 社区有大量现成的仪表盘，直接导入即可使用。

**推荐 Dashboard 列表**：

| Dashboard ID | 名称 | 用途 |
|-------------|------|------|
| 1860 | Node Exporter Full | 主机全面监控（CPU/内存/磁盘/网络） |
| 11600 | Docker Host & Container | Docker 容器监控 |
| 893 | Docker & System Monitoring | 综合监控 |
| 14282 | Kubernetes Cluster | K8s 集群监控 |
| 3662 | Prometheus Stats | Prometheus 自身状态 |

**导入步骤**：

1. 左侧菜单 → Dashboards → Import
2. 输入 Dashboard ID（如 `1860`）
3. 点击 "Load"
4. 选择 Prometheus 数据源
5. 点击 "Import"

### 5.3 自定义 Dashboard 面板示例

以创建一个 "系统概览" Dashboard 为例：

1. 左侧菜单 → Dashboards → New Dashboard → Add visualization
2. 选择 Prometheus 数据源
3. 添加面板：

**CPU 使用率面板**：
```promql
# 查询
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 面板设置
# Panel type: Time series
# Unit: percent (0-100)
# Thresholds: 60(黄色), 80(红色)
```

**内存使用率面板**：
```promql
# 查询
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Panel type: Gauge
# Unit: percent (0-100)
# Min: 0, Max: 100
```

**磁盘 I/O 面板**：
```promql
# 读取速率
rate(node_disk_read_bytes_total[5m])

# 写入速率
rate(node_disk_written_bytes_total[5m])

# Panel type: Time series
# Unit: bytes/sec
```

**网络流量面板**：
```promql
# 入站流量
rate(node_network_receive_bytes_total{device!="lo"}[5m])

# 出站流量
rate(node_network_transmit_bytes_total{device!="lo"}[5m])

# Panel type: Time series
# Unit: bytes/sec
```

---

## 六、扩展 Exporter

### 6.1 常用 Exporter 列表

| Exporter | 监控对象 | 默认端口 |
|----------|----------|----------|
| node_exporter | Linux 主机 | 9100 |
| mysqld_exporter | MySQL | 9104 |
| redis_exporter | Redis | 9121 |
| nginx_exporter | Nginx | 9113 |
| blackbox_exporter | HTTP/TCP/ICMP 探针 | 9115 |
| kafka_exporter | Kafka | 9308 |
| mongodb_exporter | MongoDB | 9216 |

### 6.2 添加 MySQL Exporter 示例

在 `docker-compose.yml` 中添加：

```yaml
  mysql-exporter:
    image: prom/mysqld-exporter:v0.15.1
    container_name: mysql-exporter
    restart: unless-stopped
    ports:
      - "9104:9104"
    environment:
      - DATA_SOURCE_NAME=exporter:password@(mysql-host:3306)/
    networks:
      - monitoring
```

在 MySQL 中创建监控用户：

```sql
CREATE USER 'exporter'@'%' IDENTIFIED BY 'password';
GRANT PROCESS, REPLICATION CLIENT ON *.* TO 'exporter'@'%';
GRANT SELECT ON performance_schema.* TO 'exporter'@'%';
FLUSH PRIVILEGES;
```

在 `prometheus.yml` 中添加采集配置：

```yaml
  - job_name: 'mysql'
    static_configs:
      - targets: ['mysql-exporter:9104']
```

### 6.3 Blackbox Exporter（黑盒监控）

用于探测外部服务的可用性：

```yaml
# docker-compose.yml 添加
  blackbox-exporter:
    image: prom/blackbox-exporter:v0.25.0
    container_name: blackbox-exporter
    restart: unless-stopped
    ports:
      - "9115:9115"
    volumes:
      - ./blackbox/blackbox.yml:/etc/blackbox_exporter/config.yml:ro
    networks:
      - monitoring
```

Blackbox 配置文件 `blackbox/blackbox.yml`：

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      valid_status_codes: [200, 301, 302]
      follow_redirects: true
  tcp_connect:
    prober: tcp
    timeout: 5s
  icmp:
    prober: icmp
    timeout: 5s
```

在 `prometheus.yml` 中添加：

```yaml
  - job_name: 'blackbox-http'
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://www.baidu.com
          - https://www.google.com
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

---

## 七、告警最佳实践

### 7.1 告警分级原则

| 级别 | 含义 | 响应时间 | 示例 |
|------|------|----------|------|
| Critical | 服务中断，需立即处理 | 5 分钟内 | 实例宕机、磁盘满 |
| Warning | 潜在风险，需尽快关注 | 30 分钟内 | CPU 持续高位、内存告警 |
| Info | 信息通知，无需立即处理 | 当天 | 配置变更、证书即将过期 |

### 7.2 避免告警疲劳

```yaml
# 好的告警：有明确的阈值和持续时间
- alert: HighCpuUsage
  expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
  for: 5m  # 持续 5 分钟才触发，避免毛刺

# 不好的告警：阈值太敏感
- alert: CpuSpike
  expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 50
  # 没有 for，任何瞬间超过 50% 都会告警
```

### 7.3 热加载配置

```bash
# 方式一：API 热加载（需要启动时加 --web.enable-lifecycle）
curl -X POST http://localhost:9090/-/reload

# 方式二：发送 SIGHUP 信号
kill -HUP $(pgrep prometheus)

# 方式三：Docker 环境
docker exec prometheus kill -HUP 1
```

---

## 八、故障排查

### 8.1 常见问题

**Q1: Prometheus 无法采集到目标**

```bash
# 检查目标状态
# 访问 http://prometheus:9090/targets 查看是否有红色错误

# 常见原因：
# 1. 网络不通
docker exec prometheus wget -qO- http://node-exporter:9100/metrics

# 2. 防火墙阻止
sudo ufw allow 9100/tcp

# 3. Exporter 未启动
docker compose ps | grep exporter
```

**Q2: Grafana 图表显示 "No data"**

```bash
# 1. 检查数据源配置
# Grafana → Data Sources → 选择 Prometheus → Save & Test

# 2. 检查时间范围
# 右上角时间选择器，确保选择了正确的时间范围

# 3. 在 Prometheus 中测试查询
# 访问 http://prometheus:9090/graph 执行查询
```

**Q3: 告警不触发**

```bash
# 1. 检查告警规则是否加载
# 访问 http://prometheus:9090/alerts 查看规则列表

# 2. 检查 Alertmanager 是否连通
# 访问 http://alertmanager:9093/#/status

# 3. 检查告警表达式
# 使用 Prometheus Graph 页面测试表达式

# 4. 检查 for 持续时间
# 告警需要持续满足条件 for 指定时间才会触发
```

**Q4: Prometheus 启动报错**

```bash
# 检查配置文件语法
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml

# 检查数据目录权限
ls -la /opt/monitoring/prometheus/data/

# 查看详细日志
docker compose logs prometheus | tail -50
```

### 8.2 性能优化

```yaml
# prometheus.yml 优化配置
global:
  scrape_interval: 30s        # 非关键指标可以降低采集频率
  scrape_timeout: 10s

# 启动参数优化
command:
  - '--storage.tsdb.retention.time=15d'      # 数据保留 15 天
  - '--storage.tsdb.retention.size=10GB'     # 或按大小限制
  - '--query.max-samples=50000000'           # 查询最大样本数
  - '--query.timeout=2m'                     # 查询超时
```

---

## 九、参考资源

### 官方文档
- [Prometheus 官方文档](https://prometheus.io/docs/)
- [Grafana 官方文档](https://grafana.com/docs/)
- [Alertmanager 配置](https://prometheus.io/docs/alerting/latest/configuration/)

### 学习资源
- [Prometheus 实战](https://yunlzheng.gitbook.io/prometheus-book/)（中文电子书）
- [Grafana Dashboard 模板库](https://grafana.com/grafana/dashboards/)
- [Awesome Prometheus](https://github.com/roaldnefs/awesome-prometheus)

### 面试准备
- 熟练编写 PromQL 查询
- 能画出 Prometheus 架构图并解释每个组件
- 理解 Pull vs Push 模型的优劣
- 能配置完整的告警链路

---

## 十、快速检查清单

搭建完成后，用这个清单确认所有功能正常：

- [ ] Prometheus 页面可访问（:9090）
- [ ] Grafana 页面可访问（:3000）
- [ ] Prometheus Targets 页面所有目标显示绿色 "UP"
- [ ] Grafana 数据源测试通过
- [ ] 导入的 Dashboard 有数据显示
- [ ] 手动触发告警测试（如停止 node-exporter）
- [ ] Alertmanager 接收到告警并发送通知
- [ ] 配置热加载正常工作

完成以上所有步骤，你就拥有了一套生产级的监控系统。这套系统可以从小规模单机监控扩展到大规模集群监控，是运维工程师的核心技能之一。
