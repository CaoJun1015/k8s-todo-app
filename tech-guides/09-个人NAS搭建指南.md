# 个人NAS搭建完全指南

> **作者**: Hanako · **日期**: 2026-07-20 · **预计阅读时间**: 15分钟

---

## 为什么你需要一个NAS？

想象一下这个场景：你手机里的照片越来越多，电脑硬盘快满了，移动硬盘丢了一次数据，网盘限速还担心隐私。这时候，一个属于自己的「私人云盘」就显得格外重要。

**NAS（Network Attached Storage）** 就是一台专门用来存数据的电脑，24小时开机，接入家里网络，任何设备都能访问。它解决的核心问题：

| 需求 | 网盘方案 | NAS方案 |
|------|----------|---------|
| 存储空间 | 受限于会员等级 | 硬盘多大就有多大 |
| 传输速度 | 受限于带宽 | 局域网千兆起步 |
| 数据隐私 | 云端存储，存在泄露风险 | 数据完全在自己手里 |
| 长期成本 | 按年付费，累计很贵 | 一次性投入，长期使用 |
| 可玩性 | 只能存储文件 | Docker扩展无限可能 |

**适用人群**：
- 摄影爱好者、视频创作者（大量素材存储）
- 追剧党（Plex/Jellyfin私人影视库）
- 技术玩家（Docker、自托管服务）
- 家庭用户（照片备份、文件共享）

---

## 方案对比：买成品 vs 自建

### 成品NAS（群晖/威联通）

**群晖（Synology）**
- 优点：系统成熟稳定，软件生态好，操作傻瓜化
- 缺点：硬件性价比低（同价位能买性能更强的PC），溢价严重
- 价格：2盘位约2000-3000元，4盘位约4000-6000元

**威联通（QNAP）**
- 优点：硬件配置更高，性价比好于群晖
- 缺点：系统不如群晖易用，安全漏洞历史较多
- 价格：比群晖便宜20-30%

### 自建NAS

**优点**：
- 硬件自由定制，性价比高
- 系统完全可控，可玩性高
- 学习Linux/Docker的好机会
- 未来扩展性强

**缺点**：
- 需要一定技术基础
- 调试时间成本高
- 没有官方售后

**结论**：如果你是技术爱好者，想要学习运维知识，自建NAS是更好的选择。预算有限且怕折腾，选群晖。

---

## 硬件选择指南

### 方案一：旧电脑改造（推荐入门）

**最低配置**：
- CPU：Intel i3 或同等性能
- 内存：4GB（建议8GB以上）
- 硬盘：系统盘64GB SSD + 数据盘按需
- 网卡：千兆以太网

**成本**：0-500元（利用现有硬件）

**操作步骤**：
1. 清理旧电脑灰尘，更换硅脂
2. 安装一块SSD作为系统盘
3. 添加硬盘（机械硬盘用于存储）
4. BIOS设置来电自启

### 方案二：专用NAS设备

**推荐配置**：
- CPU：Intel N100/N305（低功耗高性能）
- 内存：16GB
- 机箱：蜗牛星际/万由等4盘位机箱
- 电源：额定200W以上

**成本**：1500-2500元（不含硬盘）

**购买建议**：
- 某宝搜索「NAS机箱」，选择带背板的
- 电源选品牌货（长城、航嘉）
- 主板选带多SATA接口的

### 方案三：树莓派（轻量级）

**适用场景**：
- 只做文件同步和轻度下载
- 对功耗敏感（5V/3A供电）
- 预算极其有限

**成本**：500-800元

**限制**：
- 性能较弱，不适合转码
- USB转SATA性能损耗
- 存储扩展受限

### 硬盘选择

| 类型 | 推荐型号 | 价格(8TB) | 适用场景 |
|------|----------|-----------|----------|
| NAS专用盘 | 希捷酷狼/西数红盘 | 1200-1500元 | 7×24运行 |
| 企业盘 | 希捷银河/西数金盘 | 1800-2500元 | 高可靠性 |
| 监控盘 | 希捷酷鹰/西数紫盘 | 1000-1200元 | 性价比高 |

**建议**：新盘买NAS盘，二手盘买企业盘（注意SMART信息）

---

## 系统选择：TrueNAS vs Unraid vs OMV

### TrueNAS（推荐）

**版本选择**：
- TrueNAS CORE：基于FreeBSD，ZFS文件系统，适合传统NAS
- TrueNAS SCALE：基于Linux，支持Docker，更推荐

**优点**：
- ZFS文件系统，数据安全性最高
- 完全免费，社区活跃
- 性能优秀，支持SMB/NFS/iSCSI

**缺点**：
- 学习曲线较陡
- ZFS对内存要求高（建议1GB/TB存储）

**适用场景**：数据安全要求高，愿意学习

### Unraid

**优点**：
- 操作简单，Web界面友好
- 支持混合硬盘（不同容量）
- Docker和虚拟机支持好

**缺点**：
- 需要付费（$59起）
- 性能不如ZFS
- 校验盘机制有单点故障风险

**适用场景**：家庭用户，追求易用性

### OpenMediaVault (OMV)

**优点**：
- 基于Debian，完全免费
- 轻量级，资源占用少
- 插件丰富

**缺点**：
- 功能不如前两者完善
- 需要更多手动配置

**适用场景**：轻度使用，资源有限

### 我的选择建议

```
数据安全第一 → TrueNAS SCALE
易用性第一   → Unraid
轻度使用     → OMV
```

---

## 系统安装（以TrueNAS SCALE为例）

### 1. 下载镜像

```bash
# 官网下载
https://www.truenas.com/truenas-scale/

# 选择最新稳定版
TrueNAS-SCALE-24.04.2.iso
```

### 2. 制作启动盘

```bash
# Windows下使用Rufus
# 1. 下载Rufus: https://rufus.ie
# 2. 插入U盘（至少8GB）
# 3. 选择下载的ISO文件
# 4. 分区类型选择GPT
# 5. 点击开始
```

### 3. 安装系统

1. 从U盘启动，选择「Install/Upgrade」
2. 选择系统盘（SSD，至少16GB）
3. 设置root密码
4. 选择「Boot via BIOS」或「Boot via UEFI」
5. 等待安装完成，重启

### 4. 初始配置

```bash
# 首次访问Web界面
# 浏览器打开: http://<NAS的IP地址>
# 默认用户名: root
# 密码: 安装时设置的密码

# 如果不知道IP，可以在路由器后台查看
# 或在NAS终端执行:
ip addr show
```

---

## RAID配置指南

### RAID级别对比

| RAID级别 | 最少硬盘 | 容量利用率 | 安全性 | 性能 |
|----------|----------|------------|--------|------|
| RAID 0 | 2块 | 100% | 无冗余 | 最高 |
| RAID 1 | 2块 | 50% | 高 | 读快写慢 |
| RAID 5 | 3块 | (N-1)/N | 中等 | 读写均衡 |
| RAID 6 | 4块 | (N-2)/N | 高 | 读快写慢 |
| RAID 10 | 4块 | 50% | 最高 | 最高 |

### 推荐配置

**2块硬盘**：
- RAID 1（镜像）：数据安全，容量减半
- 单盘独立：容量最大，无冗余

**4块硬盘**：
- RAID 5：性价比最高，允许坏1块盘
- RAID 10：性能和安全兼顾，容量减半

**我的建议**：
- 重要数据用RAID 1或RAID 10
- 影音资料用RAID 5或单盘
- 系统盘不需要RAID

### 在TrueNAS中创建存储池

```bash
# 1. 登录Web界面
# 2. 进入「存储」→「存储池」→「创建」
# 3. 选择硬盘
# 4. 选择布局：
#    - Stripe（条带）：相当于RAID 0
#    - Mirror（镜像）：相当于RAID 1
#    - RAIDZ1：相当于RAID 5
#    - RAIDZ2：相当于RAID 6
# 5. 点击「创建」
```

---

## 远程访问方案

### 方案一：内网穿透（推荐）

**FRP（Fast Reverse Proxy）**

```bash
# 服务端配置（需要一台公网服务器）
# frps.toml
bindPort = 7000
auth.method = "token"
auth.token = "your_token_here"

# 客户端配置（NAS上运行）
# frpc.toml
serverAddr = "your_server_ip"
serverPort = 7000
auth.method = "token"
auth.token = "your_token_here"

[[proxies]]
name = "nas-web"
type = "tcp"
localIP = "127.0.0.1"
localPort = 80
remotePort = 8080

[[proxies]]
name = "nas-ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 2222
```

**成本**：云服务器约50-100元/月

### 方案二：Tailscale（零配置）

```bash
# 安装Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# 启动并登录
tailscale up

# 查看分配的IP
tailscale ip -4
```

**优点**：
- 零配置，开箱即用
- WireGuard加密，安全可靠
- 免费版支持20台设备

### 方案三：WireGuard

```bash
# 安装
sudo apt install wireguard

# 生成密钥
wg genkey | tee privatekey | wg pubkey > publickey

# 配置文件 /etc/wireguard/wg0.conf
[Interface]
PrivateKey = <NAS私钥>
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
PublicKey = <客户端公钥>
AllowedIPs = 10.0.0.2/32

# 启动
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

**我的推荐**：
- 懒人方案：Tailscale
- 极客方案：WireGuard
- 稳定方案：FRP

---

## Docker扩展应用

### 安装Docker（TrueNAS SCALE）

TrueNAS SCALE自带Docker支持，直接在「应用」中启用即可。

### Nextcloud（私人云盘）

```yaml
# docker-compose.yml
version: '3.8'

services:
  nextcloud:
    image: nextcloud:latest
    container_name: nextcloud
    restart: unless-stopped
    ports:
      - 8080:80
    volumes:
      - ./nextcloud/html:/var/www/html
      - ./nextcloud/data:/var/www/html/data
    environment:
      - MYSQL_HOST=db
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_PASSWORD=your_password
      - NEXTCLOUD_ADMIN_USER=admin
      - NEXTCLOUD_ADMIN_PASSWORD=your_admin_password
    depends_on:
      - db

  db:
    image: mariadb:10
    container_name: nextcloud-db
    restart: unless-stopped
    volumes:
      - ./nextcloud/db:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_PASSWORD=your_password
```

```bash
# 启动服务
docker-compose up -d

# 访问：http://<NAS_IP>:8080
```

### Plex（媒体服务器）

```yaml
# docker-compose.yml
version: '3.8'

services:
  plex:
    image: plexinc/pms-docker
    container_name: plex
    restart: unless-stopped
    ports:
      - 32400:32400
    volumes:
      - ./plex/config:/config
      - ./plex/transcode:/transcode
      - /path/to/media:/data/media
    environment:
      - PLEX_CLAIM=your_claim_token  # https://plex.tv/claim 获取
      - TZ=Asia/Shanghai
```

### Syncthing（文件同步）

```yaml
# docker-compose.yml
version: '3.8'

services:
  syncthing:
    image: syncthing/syncthing
    container_name: syncthing
    restart: unless-stopped
    ports:
      - 8384:8384
      - 22000:22000/tcp
      - 22000:22000/udp
      - 21027:21027/udp
    volumes:
      - ./syncthing/config:/var/syncthing/config
      - ./syncthing/data:/var/syncthing/data
    environment:
      - PUID=1000
      - PGID=1000
```

### 更多推荐应用

| 应用 | 用途 | 端口 |
|------|------|------|
| Jellyfin | 开源媒体服务器 | 8096 |
| qBittorrent | 下载工具 | 8080 |
| Vaultwarden | 密码管理器 | 8081 |
| Pi-hole | DNS广告过滤 | 80 |
| Home Assistant | 智能家居 | 8123 |

---

## 数据备份策略：3-2-1原则

### 什么是3-2-1原则？

```
3份数据副本
├── 1份生产数据（NAS上的原始数据）
├── 1份本地备份（外置硬盘/另一台NAS）
└── 1份异地备份（云存储/父母家的硬盘）

2种不同介质
├── 机械硬盘
└── 固态硬盘/磁带/光盘

1份异地存储
└── 防止火灾、盗窃等物理灾害
```

### 备份方案实施

**本地备份（rsync）**

```bash
#!/bin/bash
# backup.sh - 每天凌晨3点执行

# 源目录
SRC="/mnt/pool/data/"
# 备份目标（外置硬盘）
DEST="/mnt/backup/"

# 执行增量备份
rsync -avz --delete "$SRC" "$DEST"

# 记录日志
echo "$(date): Backup completed" >> /var/log/backup.log
```

```bash
# 设置定时任务
crontab -e
# 添加：
0 3 * * * /path/to/backup.sh
```

**异地备份（rclone + 云存储）**

```bash
# 安装rclone
curl https://rclone.org/install.sh | sudo bash

# 配置云存储（以阿里云OSS为例）
rclone config

# 同步到云端
rclone sync /mnt/pool/data aliyun:my-backup-bucket \
  --transfers 4 \
  --checkers 8 \
  --bwlimit "08:00,5M"  # 白天限速5MB/s
```

### 备份验证

```bash
# 每月检查备份完整性
#!/bin/bash
# verify_backup.sh

# 检查文件数量
src_count=$(find /mnt/pool/data -type f | wc -l)
backup_count=$(find /mnt/backup -type f | wc -l)

if [ "$src_count" -ne "$backup_count" ]; then
    echo "WARNING: File count mismatch!" | mail -s "Backup Alert" you@email.com
fi

# 随机恢复测试
test_file=$(find /mnt/backup -type f | shuf -n 1)
cp "$test_file" /tmp/test_restore
echo "Restore test: $test_file - OK"
```

---

## 成本估算

### 入门方案（2000-3000元）

| 项目 | 型号 | 价格 |
|------|------|------|
| 主机 | 旧电脑改造 | 0元 |
| 系统盘 | 120GB SSD | 80元 |
| 数据盘 | 2×4TB NAS盘 | 1200元 |
| UPS | 山特TG-BOX 600 | 300元 |
| **合计** | | **1580元** |

### 进阶方案（5000-8000元）

| 项目 | 型号 | 价格 |
|------|------|------|
| 主机 | N100 4盘位 | 1500元 |
| 内存 | 16GB DDR4 | 200元 |
| 系统盘 | 256GB NVMe | 150元 |
| 数据盘 | 4×4TB NAS盘 | 2400元 |
| UPS | APC BK650M2 | 500元 |
| **合计** | | **4750元** |

### 年度运维成本

- 电费：约200-400元/年（24小时运行）
- 硬盘更换：预留500元/年
- 云备份：100-300元/年（看容量）

---

## 学习曲线评估

```
入门级（1-2周）
├── 系统安装
├── 基础配置（用户、共享、权限）
└── 简单Docker部署

进阶级（1-2月）
├── RAID配置与管理
├── 网络配置（VLAN、防火墙）
├── 复杂Docker应用
└── 备份策略实施

高级（3-6月）
├── ZFS深入调优
├── 性能优化
├── 高可用方案
└── 自动化运维
```

---

## 故障排查

### 常见问题

**问题1：无法访问Web界面**
```bash
# 检查NAS是否在线
ping <NAS_IP>

# 检查服务状态
ssh root@<NAS_IP>
systemctl status nginx

# 检查端口
netstat -tlnp | grep :80
```

**问题2：硬盘识别异常**
```bash
# 查看硬盘信息
lsblk
fdisk -l

# 检查SMART状态
smartctl -a /dev/sda

# 查看内核日志
dmesg | grep -i error
```

**问题3：Docker容器无法启动**
```bash
# 查看容器状态
docker ps -a

# 查看日志
docker logs <container_name>

# 检查资源使用
docker stats

# 重建容器
docker-compose down
docker-compose up -d
```

**问题4：传输速度慢**
```bash
# 检查网络带宽
iperf3 -s  # NAS端
iperf3 -c <NAS_IP>  # 客户端

# 检查硬盘性能
hdparm -Tt /dev/sda

# 检查SMB配置
testparm -s
```

---

## 参考资源

### 官方文档
- TrueNAS: https://www.truenas.com/docs/
- Unraid: https://wiki.unraid.net/
- OMV: https://docs.openmediavault.org/

### 社区论坛
- 恩山论坛: https://www.right.com.cn/forum/
- NAS玩家论坛: https://www.chiphell.com/
- Reddit r/homelab: https://www.reddit.com/r/homelab/

### 推荐视频
- B站搜索「NAS搭建」
- YouTube: Techno Tim, Wolfgang's Channel

### 书籍
- 《鸟哥的Linux私房菜》
- 《Docker技术入门与实战》

---

## 总结

搭建个人NAS是一个非常有价值的项目。它不仅能解决你的存储需求，还能让你学到很多运维知识。记住：

1. **从简单开始**：先用旧电脑+单盘，熟悉后再升级
2. **数据安全第一**：RAID不是备份，一定要有异地备份
3. **善用Docker**：NAS的可玩性80%来自Docker
4. **持续学习**：NAS只是一个起点，云原生才是终点

如果你在搭建过程中遇到问题，欢迎随时找我讨论。毕竟，折腾的过程本身就是一种乐趣。

---

*下一篇：[K3s轻量Kubernetes指南](10-K3s轻量Kubernetes指南.md)*
