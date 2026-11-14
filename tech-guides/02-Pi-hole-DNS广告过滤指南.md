# Pi-hole DNS 广告过滤指南

> **适用场景**：全屋广告过滤、家庭/小型办公网络净化、IoT 设备广告屏蔽、家长控制基础层  
> **学习曲线**：低到中等（Docker 方式几乎零门槛，树莓派方式需要基础 Linux 操作）  
> **成本**：树莓派方案约 ¥200-400（一次性硬件），Docker 方案复用现有设备，软件免费

---

## 一、背景与原理

### 为什么浏览器插件不够用？

uBlock Origin 确实好用，但它只能在浏览器里工作。你的智能电视、手机 App、IoT 设备里的广告，浏览器插件管不了。更根本的问题是：浏览器插件是在**请求已经发出之后**才拦截的，而 Pi-hole 在**请求发出之前**就把它拦住了。

### DNS 层过滤：一图胜千言

理解 Pi-hole 的工作原理，先搞清楚 DNS 是什么。

当你在浏览器输入 `www.example.com`，电脑并不知道这个域名对应哪个 IP。它会问 DNS 服务器："www.example.com 的 IP 是多少？" DNS 服务器回答："是 93.184.216.34。"然后浏览器才去连接这个 IP。

Pi-hole 做的事情很简单：**劫持这个问答过程，充当你的 DNS 服务器**。

```
正常流程：
  设备 --> DNS 服务器："广告域名的 IP 是多少？"
  DNS 服务器 --> 设备："是 x.x.x.x"
  设备 --> 广告服务器："给我广告内容"
  广告服务器 --> 设备：[广告数据]

有 Pi-hole 之后：
  设备 --> Pi-hole："广告域名的 IP 是多少？"
  Pi-hole --> 设备："0.0.0.0（不存在）"
  设备：放弃请求，广告消失了
```

关键点在于：Pi-hole 返回的是一个空地址（`0.0.0.0`），设备拿到这个地址后连接不上，自然就看不到广告。而且这个过滤是**网络级别的**，不依赖任何客户端软件。

### 它能过滤什么？

- 网页中的横幅广告、弹窗广告
- 视频网站的贴片广告（部分有效，取决于广告域名是否在列表中）
- 手机 App 内的广告（大部分）
- 智能电视的开机广告（大部分）
- 追踪器和恶意域名

### 它不能做什么？

- 不能过滤已经嵌入内容中的广告（比如 YouTube 视频流内嵌的广告片段）
- 不能替代浏览器的内容过滤插件（两者是互补关系）
- 不能加密 DNS 查询本身（需要配合 DoH/DoT 使用）

---

## 二、前期准备

### 方案选择

| 方案 | 适合谁 | 优势 | 劣势 |
|------|--------|------|------|
| **树莓派方案** | 想搞一台独立设备 7×24 运行 | 稳定、低功耗（约 5W）、物理隔离 | 需要购买硬件 |
| **Docker 方案** | 已有服务器/NAS/群晖 | 零额外成本、5 分钟部署 | 依赖宿主机稳定性 |

### 树莓派方案所需

- **树莓派**：3B+ / 4B / 5 均可（推荐 4B，性价比高）
- **MicroSD 卡**：16GB 足够
- **电源**：5V 3A（4B 需要 USB-C）
- **网线**：建议有线连接，比 Wi-Fi 稳定
- **系统**：Raspberry Pi OS Lite（无桌面版，省资源）

### Docker 方案所需

- 任意 Linux 服务器 / NAS / 群晖 / Windows WSL2 + Docker Desktop
- Docker 和 Docker Compose 已安装
- 一个固定 IP 地址

### 网络环境

- 能访问路由器管理后台（需要修改 DNS 设置）
- 确认当前没有其他 DHCP/DNS 服务在运行

---

## 三、安装配置

### 3.1 方案一：树莓派安装

#### 烧录系统

1. 下载 [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. 选择 Raspberry Pi OS Lite（64-bit）
3. 在设置中配置：开启 SSH、设置用户名密码、连接 Wi-Fi（或用网线）
4. 烧录到 SD 卡，插入树莓派，通电

#### 安装 Pi-hole

SSH 连接到树莓派后：

```bash
# 确保系统最新
sudo apt update && sudo apt upgrade -y

# 一键安装 Pi-hole
curl -sSL https://install.pi-hole.net | sudo bash
```

安装过程中会进入交互式向导，关键选项：

- **Upstream DNS Provider**：选择 Custom，后面手动配置
- **Blocklists**：保持默认（StevenBlack's list）
- **Admin Web Interface**：选 Yes（方便管理）
- **Web Server (lighttpd)**：选 Yes
- **Log Queries**：选 Yes（方便排查问题）
- **Privacy Mode**：选 0（Show everything，方便调试）

安装完成后会显示：

```
  Pi-hole password: xxxxxxxx（随机生成的 Web 管理密码）
  http://192.168.x.x/admin（Web 管理地址）
```

#### 修改 Web 管理密码

```bash
pihole -a -p
# 输入两次新密码
```

#### 设置静态 IP

Pi-hole 需要一个固定的 IP 地址。编辑 `/etc/dhcpcd.conf`：

```bash
sudo nano /etc/dhcpcd.conf
```

在文件末尾添加（根据你的网络环境修改）：

```
interface eth0
static ip_address=192.168.1.10/24
static routers=192.168.1.1
static domain_name_servers=1.1.1.1 8.8.8.8
```

重启网络：

```bash
sudo systemctl restart dhcpcd
```

---

### 3.2 方案二：Docker 安装

#### 准备目录

```bash
mkdir -p ~/pihole/etc-pihole ~/pihole/etc-dnsmasq.d
```

#### Docker Compose 配置

创建 `~/pihole/docker-compose.yml`：

```yaml
version: "3"

services:
  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"       # Web 管理界面
      # - "443:443/tcp"   # 如果需要 HTTPS
    environment:
      TZ: 'Asia/Shanghai'
      # 初始 Web 密码（安装后可改）
      WEBPASSWORD: 'your_secure_password_here'
      # 上游 DNS（后面会详细配置）
      DNSMASQ_LISTENING: 'all'
    volumes:
      - './etc-pihole:/etc/pihole'
      - './etc-dnsmasq.d:/etc/dnsmasq.d'
    # 如果宿主机有其他服务占用 53 端口，需要先停掉
    # 例如：sudo systemctl stop systemd-resolved
    cap_add:
      - NET_ADMIN  # 用于处理 iptables 规则
```

启动：

```bash
cd ~/pihole
docker compose up -d

# 查看日志确认启动成功
docker compose logs -f pihole
```

访问 `http://<宿主机IP>/admin` 即可打开管理界面。

---

### 3.3 上游 DNS 配置

Pi-hole 收到请求后，如果域名不在黑名单中，需要向上游 DNS 转发查询。推荐配置：

#### 方案 A：Cloudflare + Google（推荐）

在管理界面 Settings → DNS 中设置：

- **Upstream DNS Servers**：
  - `1.1.1.1`（Cloudflare，速度快，隐私好）
  - `1.0.0.1`（Cloudflare 备用）
  - `8.8.8.8`（Google，稳定可靠）
  - `8.8.4.4`（Google 备用）

或者在 `/etc/pihole/setupVars.conf` 中：

```ini
PIHOLE_DNS_1=1.1.1.1
PIHOLE_DNS_2=1.0.0.1
PIHOLE_DNS_3=8.8.8.8
PIHOLE_DNS_4=8.8.4.4
```

#### 方案 B：国内 DNS（适合国内网络环境）

```ini
PIHOLE_DNS_1=223.5.5.5      # 阿里 DNS
PIHOLE_DNS_2=223.6.6.6      # 阿里 DNS 备用
PIHOLE_DNS_3=119.29.29.29   # 腾讯 DNS
PIHOLE_DNS_4=114.114.114.114 # 114 DNS
```

#### 方案 C：DNS-over-HTTPS（更隐私）

如果想加密 DNS 查询，可以在 Pi-hole 前面加一层 `cloudflared`：

```bash
# 安装 cloudflared
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
sudo dpkg -i cloudflared-linux-arm64.deb

# 配置
sudo nano /etc/cloudflared/config.yml
```

```yaml
proxy-dns: true
port: 5053
upstream:
  - https://1.1.1.1/dns-query
  - https://dns.google/dns-query
```

然后把 Pi-hole 的上游 DNS 指向 `127.0.0.1#5053`。

---

## 四、自定义黑白名单

### 4.1 广告拦截列表（黑名单）

Pi-hole 默认使用 StevenBlack 的列表，已经覆盖了大部分常见广告域名。你可以添加更多列表：

在管理界面 **Adlists** 中添加以下优质列表：

```
# 综合广告 + 追踪器
https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts

# 广告域名专用
https://adaway.org/hosts.txt

# 恶意软件域名
https://mirror1.malwaredomains.com/files/justdomains

# 追踪器
https://raw.githubusercontent.com/crazy-max/WindowsSpyBlocker/master/data/hosts/spy.txt

# 国内广告（可选）
https://raw.githubusercontent.com/banbendalao/ADgk/master/kill-baidu-ad.txt
```

添加后执行更新：

```bash
pihole -g
# 或在管理界面 Tools → Update Gravity → Update
```

### 4.2 白名单

有些域名被误拦截会导致网站功能异常，需要加入白名单：

```bash
# 命令行方式
pihole -w example.com analytics.example.com

# 批量添加
pihole -w domain1.com domain2.com domain3.com
```

常见需要白名单的域名（根据你的实际使用情况）：

```
# 微信相关
short.weixin.qq.com
dns.weixin.qq.com

# 支付宝/淘宝
*.alipay.com
*.taobao.com

# CDN 资源（很多网站的静态资源走 CDN，误拦会导致页面不全）
*.cloudflare.com
*.akamaized.net
*.hwcdn.net
```

### 4.3 黑名单（手动屏蔽特定域名）

```bash
pihole -b annoying-tracker.example.com
```

### 4.4 正则表达式规则

在管理界面 **Local DNS → Blocklist** 中可以使用正则：

```regex
# 屏蔽所有包含 "ads" 的子域名
(^|\.)ads\.

# 屏蔽特定模式的追踪域名
(^|\.)telemetry\.

# 屏蔽百度广告
(^|\.)pos\.baidu\.com
(^|\.)drmcmm\.baidu\.com
```

---

## 五、与路由器集成

这是最关键的一步。让家里所有设备自动使用 Pi-hole 作为 DNS 服务器。

### 5.1 方法一：修改路由器 DHCP DNS（推荐）

登录路由器管理后台（通常 `192.168.1.1` 或 `192.168.0.1`），找到 **DHCP 设置** 或 **LAN 设置**：

- **首选 DNS 服务器**：设置为 Pi-hole 的 IP（如 `192.168.1.10`）
- **备用 DNS 服务器**：可以留空，或设置为 `0.0.0.0`（强制所有查询走 Pi-hole）

修改后，所有通过 DHCP 获取 IP 的设备会自动使用 Pi-hole 作为 DNS。

**注意**：设备可能需要重新连接网络（或重启）才能获取新的 DNS 设置。

### 5.2 方法二：在 Pi-hole 上启用 DHCP

如果路由器不支持修改 DNS（有些运营商光猫不允许），可以让 Pi-hole 接管 DHCP：

1. 在管理界面 **Settings → DHCP** 中开启 DHCP 服务器
2. 设置 IP 地址范围（如 `192.168.1.100` 到 `192.168.1.200`）
3. **关闭路由器的 DHCP 功能**（重要！两个 DHCP 服务器会冲突）

```
Pi-hole DHCP 设置：
  Range: 192.168.1.100 - 192.168.1.200
  Router (Gateway): 192.168.1.1
  Pi-hole IP: 192.168.1.10
```

### 5.3 方法三：单设备手动设置

如果不想影响全网络，可以在单个设备上手动配置 DNS：

**Windows**：
```
设置 → 网络和 Internet → 更改适配器选项 → 右键网卡 → 属性
→ Internet 协议版本 4 (TCP/IPv4) → 属性
→ 使用下面的 DNS 服务器地址
  首选：192.168.1.10
  备用：留空
```

**macOS**：
```
系统偏好设置 → 网络 → 高级 → DNS
→ 添加 192.168.1.10
```

**Android**：
```
设置 → WLAN → 长按当前网络 → 修改网络 → 高级选项
→ IP 设置改为静态
→ DNS 1：192.168.1.10
```

**iOS**：
```
设置 → Wi-Fi → 点击当前网络右侧的 (i)
→ 配置 DNS → 手动 → 添加 192.168.1.10
```

---

## 六、使用方法与日常管理

### 6.1 Web 管理界面

访问 `http://<Pi-hole IP>/admin`，主要功能：

- **Dashboard**：实时查看拦截统计、查询数量、客户端活动
- **Query Log**：查看每一个 DNS 请求的详细记录
- **Whitelist / Blacklist**：管理黑白名单
- **Adlists**：管理广告列表源
- **Settings**：上游 DNS、DHCP、API 等高级设置

### 6.2 常用命令行操作

```bash
# 查看 Pi-hole 状态
pihole status

# 更新广告列表
pihole -g

# 更新 Pi-hole 本身
pihole -up

# 临时禁用（5 分钟）
pihole disable 5m

# 重新启用
pihole enable

# 查看实时查询日志
pihole tail

# 查询某个域名是否被拦截
pihole -q example-ad.com

# 查看统计摘要
pihole chronometer
```

### 6.3 监控与通知

如果你有树莓派，可以装一个 LCD 屏幕显示实时统计：

```bash
# 安装 PADD（Pi-hole Ad Detection Display）
wget -O padd.sh https://github.com/pi-hole/PADD/raw/master/padd.sh
chmod +x padd.sh
./padd.sh
```

---

## 七、故障排查

### 常见问题速查表

| 症状 | 可能原因 | 解决方案 |
|------|---------|---------|
| 安装后无法上网 | 上游 DNS 配置错误 | 检查 `/etc/resolv.conf`，确认上游 DNS 可达 |
| 某些网站打不开 | 域名被误拦截 | 查看 Query Log，将域名加入白名单 |
| 部分设备广告仍在 | 设备没有用 Pi-hole 的 DNS | 检查设备的 DNS 设置，或确认路由器 DHCP 已生效 |
| Docker 版 53 端口冲突 | systemd-resolved 占用了 53 | `sudo systemctl stop systemd-resolved` 并禁用它 |
| 管理界面打不开 | lighttpd 未运行 | `sudo systemctl restart lighttpd` |
| 拦截率突然下降 | 广告列表过期 | 执行 `pihole -g` 更新 |

### 排查命令

```bash
# 测试 DNS 解析是否正常
dig @192.168.1.10 google.com

# 测试某个域名是否被拦截
nslookup bad-ad-domain.com 192.168.1.10

# 查看 Pi-hole 日志
tail -f /var/log/pihole.log

# 检查 DNS 端口是否监听
sudo ss -ulnp | grep :53

# Docker 版日志
docker logs pihole -f --tail 100

# 检查系统 DNS 配置
cat /etc/resolv.conf
```

### systemd-resolved 端口冲突（Docker 方案常见）

Ubuntu 默认的 `systemd-resolved` 会占用 53 端口，和 Pi-hole 冲突。解决方法：

```bash
# 停止并禁用
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved

# 修改系统 DNS
sudo rm /etc/resolv.conf
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf

# 或者更优雅的方式：让 systemd-resolved 不监听 53
sudo nano /etc/systemd/resolved.conf
# 添加：
# DNSStubListener=no
sudo systemctl restart systemd-resolved
```

---

## 八、参考资源

- **Pi-hole 官方文档**：https://docs.pi-hole.net/
- **Pi-hole GitHub**：https://github.com/pi-hole/pi-hole
- **Pi-hole 论坛**：https://discourse.pi-hole.net/
- **优质广告列表合集**：https://firebog.net/（分类整理的列表源）
- **StevenBlack hosts**：https://github.com/StevenBlack/hosts
- **PADD（树莓派监控工具）**：https://github.com/pi-hole/PADD

---

> **写给曹骏的话**：Pi-hole 是一个非常适合在面试中展示"我有实际运维经验"的项目。你可以把它部署在家里的树莓派上，面试时聊聊你如何选择了上游 DNS、为什么用正则而不是通配符、怎样排查了某个设备的 DNS 泄漏问题。这种"我实际踩过坑"的故事，比背八股文有说服力得多。
