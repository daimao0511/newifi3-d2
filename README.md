# newifi3-d2 自编译固件

OpenWrt **25.12.6**（当前 stable）+ Image Builder，Newifi-D2（D-Team / MT7621AT / 32MB NAND / 512MB RAM）。
只装这台机器真正要用的东西，其余全部剔掉，把空间留给 overlay。

## 怎么出固件

仓库 Actions → `build-newifi-d2` → **Run workflow**，10–15 分钟（要下 ImageBuilder 176MB）。
产物在 run 页面的 Artifacts：`newifi-d2-sysupgrade` → `openwrt-25.12.6-ramips-mt7621-d-team_newifi-d2-squashfs-sysupgrade.bin`。

改 `files/` 下任何东西 push 到 `main` 会自动重编。

## 相比官方默认镜像做了什么

### 装上的

| 包 | 用途 |
|---|---|
| `luci-ssl` | 管理后台（含 uhttpd + HTTPS） |
| `curl` + `ca-bundle` | 手工测速 / 验证代理用（见「SQM 怎么调」「验证」）；代理二进制已内置，不靠它下载 |
| `openssh-sftp-server` | **SFTP 文件传输**（113 KB）。dropbear 只做 SSH 外壳，收到 `subsystem sftp` 请求时 exec 编译期写死的 `/usr/lib/sftp-server`，缺了它 WinSCP/MobaXterm 只能走 SCP |
| `sqm-scripts` + `luci-app-sqm` + `tc-tiny` + `kmod-sched-cake` + `kmod-ifb` | **SQM 流量整形**（cake），治 bufferbloat |
| `iptables-nft` + `iptables-mod-ipopt` | `sqm-scripts` 的硬依赖（`piece_of_cake` 本身不调 iptables，但包定义里写了） |
| `busybox ntpd`（自带） | **NTP 服务端**，监听 `123/udp`，内网机器统一向路由器校时 |
| `luci-app-openclash` 0.48.002（CI 下载 apk 编入） | **OpenClash**（LuCI → 服务 → OpenClash）。CI 从 GitHub Release 拉 `luci-app-openclash-0.48.002.apk`，校验 sha256 `f7ebbd43…0b155b` 后放进 ImageBuilder 的 `packages/` 目录再装进 squashfs。同时显式带入依赖：`bash`、`curl`、`ca-bundle`、`ip-full`、`unzip`、`ruby` + `ruby-yaml`、`luci-compat`、`dnsmasq-full`、`kmod-tun`、`kmod-inet-diag`、`kmod-nft-tproxy`。**订阅只内置在线地址，不在构建期下载订阅 yaml**（见下「OpenClash 内置订阅」） |
| OpenClash 小闪存模式（默认开） | 首启写 `openclash.config.small_flash_memory=1`。内核 `/tmp/etc/openclash/core/clash_meta`、GeoSite/GeoIP、Country.mmdb、china_ip_route、rule_provider、cache.db/history 全部走 `/tmp`（内存盘 215MB），**不占 overlay**。代价：内核重启后要重新下到 `/tmp`（压缩包约 19MB，重启后首次启动稍慢） |

### 剔掉的（约省 0.55 MB）

| 剔除 | 体积 | 为什么 |
|---|---|---|
| `kmod-usb3` `kmod-usb-ledtrig-usbport` | ~35 KB | 不接 USB |
| `ppp` `ppp-mod-pppoe` | ~370 KB | WAN1/WAN2 都是静态 IP，不拨号 |
| `odhcpd-ipv6only` | ~140 KB | 不做 IPv6 服务端（`odhcp6c` 客户端保留） |
| `dnsmasq` → `dnsmasq-full` | 净增 ~0.2 MB | OpenClash 需要支持 nftset 的 `dnsmasq-full`；PKGS 用 `-dnsmasq dnsmasq-full` 保证默认版被替换而不是共存 |

### 保留的 wifi

| 包 | 体积 | 为什么 |
|---|---|---|
| `wpad-basic-mbedtls` | ~950 KB | hostapd，AP 模式必须 |
| `kmod-mt7603` `kmod-mt76x2` | ~1.4 MB | MT7621 板载 MT7603E(2.4G) + MT7612E(5G) 双频驱动 |

留着 wifi 是手机/笔记本直接连路由器用。首启脚本配成双频 AP，按 TP-LINK 惯例分频段：SSID `TP-LINK_3F7G`（2.4G）/ `TP-LINK_3F7G_5G`（5G，原名后加 `_5G`），统一密码 `19980511`。CI 硬校验：`hostapd` 和 `mt7603e`/`mt76x2e` 两个驱动模块必须在镜像里，缺了直接构建失败；`ppp` 必须不在（`wpa_supplicant` 随 wpad 一起在，属正常）。

### 预置的配置

`files/etc/uci-defaults/99-newifi-custom` 只在**首启执行一次**，跑完 OpenWrt 自己把它删掉，不会每次开机重跑。

| 项 | 值 |
|---|---|
| LAN | `172.20.0.1/24`。DHCP 地址池 `172.20.0.150–200`（`start=150`、`limit=51`），**顺序分配**（`sequential_ip='1'` → `--dhcp-sequential-ip`）。固定租约（`config host`）：`00:e0:4c:b3:01:29` → `172.20.0.123`（本机 `PC-20261221BWNH`）、`04:0e:3c:30:57:0e` → `172.20.0.124`，都在地址池之外，自动分配不会占用 |
| WAN1（`wan` / port4） | `static 172.100.22.69/24`，网关 `172.100.22.1`，DNS `114.114.114.114`（外网固定 IP） |
| WAN2（`wan2` / `lan1`） | `static 192.168.116.253/24`，从 `br-lan` 里摘出来 |
| 4 条静态路由 | 见下，全部经 `192.168.116.250` |
| 防火墙 | `wan` 区纳入 `wan2`；放行 `tcp/1089`、`udp/123`，`src_ip 192.168.0.0/16`；**关掉 flow offloading**（它和 SQM 互斥） |
| 代理服务 | `/etc/init.d/proxy-mipsle`，二进制内置在 `/usr/bin/proxy-mipsle`（只读 squashfs），开机直接跑 `0.0.0.0:1089`，不下载；固件里缺这个二进制就报错退出 |
| OpenClash | `small_flash_memory='1'`（内核 / 规则集 / 缓存都走 `/tmp`）+ `enable='1'`，开机由镜像自带的 `/etc/rc.d/S99openclash` 在 S20network 之后自动拉起。**内核拉取默认走加速**：`github_address_mod='https://cdn.jsdelivr.net/'`（版本检查 + `clash-linux-mipsle-softfloat.tar.gz` 都走 jsDelivr CDN，不直连 GitHub），`core_version='linux-mipsle-softfloat'` 写死防下错架构。订阅在线地址内置在 `config_subscribe`：name `clash_daimao_qzz`、address `https://clash.daimao.qzz.io:8890/s/d9dbfa78a7f7b2bb307b983e.yaml`、UA `clash-verge/v2.4.5`、`sub_convert=0`；`config_path` 指 `/etc/openclash/config/clash_daimao_qzz.yaml`。**固件里没有订阅 yaml（CI 不拉订阅内容）**：OpenClash 启动时 `config_choose` 发现该 yaml 不存在，会按内置地址在线拉取（约 12 KB，落到 overlay）后自动重启生效。首次启动还会把 Mihomo mipsle 内核下到 `/tmp/etc/openclash/core/clash_meta`（约 19 MB），不要手动把内核放 `/etc/openclash/core/`（那是闪存路径，会顶爆 overlay） |
| SQM 整形 | `wan` 上跑 cake，下行 `100000` / 上行 `100000` kbit/s（激进模式，按线路上限 100M 设），进出双向 |
| NTP 服务端 | `enable_server=1`，上游换 `ntp.aliyun.com` / `ntp.tencent.com` / `ntp.ntsc.ac.cn` |
| wifi | 双频 AP：`TP-LINK_3F7G`（2.4G）+ `TP-LINK_3F7G_5G`（5G），统一密码 `19980511`，`country=CN` |
| root 密码 | 空密码时设成 `password`（已有密码不覆盖），dropbear 显式开密码认证 |
| 软件源 | `downloads.openwrt.org` → `mirrors.ustc.edu.cn/openwrt` |

4 条路由：

```
192.168.0.0/16      192.168.116.250
59.227.152.125/32   192.168.116.250
10.85.200.100/32    192.168.116.250
10.85.200.99/32     192.168.116.250
```

**route target 必须写 CIDR**，老写法（`target` + 单独 `netmask`）会被静默丢弃，`ip route` 里连报错都看不到。

## 25.12 是 DSA，不是 swconfig

官方 24.10 起 ramips/mt7621 就是 DSA，网口直接叫 `lan1~lan4` / `wan`，**不需要** VLAN 那套 swconfig 操作。
设备树里 `port@3 = lan1` —— 就是原来 swconfig 固件上的 switch port 3，插 WAN2 的线还是那根口。

物理口标号仍然只能拔插实测：

```sh
for p in lan1 lan2 lan3 lan4 wan; do
	printf '%s: ' $p; cat /sys/class/net/$p/carrier 2>/dev/null || echo -
done
```

## 刷完要做的事

1. **改 root 密码。** 首启时如果密码为空，`99-newifi-custom` 已经自动设成 `password`（已有密码则不覆盖），SSH 和 LuCI 都能进；但这是公开的弱密码，**刷完请立刻改**：LuCI → 系统 → 管理权，或 `passwd root`。
2. **确认 WAN2 那根网线在 `lan1` 上。** 上面那条 `carrier` 命令能看出来；不在就改 `files/etc/uci-defaults/99-newifi-custom` 里的 `network.wan2.device`，重编。

## SQM 怎么调

`sqm-scripts` 只是执行器，真正起作用的是 cake 和那两个数字。**数字填错是这套东西唯一会翻车的地方**：

| 填法 | 后果 |
|---|---|
| **大于**真实带宽 | 整形器不触发，等于没开，延迟该炸还是炸 |
| **小于**真实带宽 | 不丢包但峰值被压住，延迟确实变好 |

出厂预设 `download=100000` / `upload=100000`（kbit/s）——**激进模式**：直接按 WAN
百兆协商的上限设，等于让 cake 平时只挂名、基本不介入，峰值带宽完全跑满。
代价是 bufferbloat 治理效果打折：满速下载时延迟压不到十几毫秒那个水平了。

这台机器的实测基线（调回保守值时用）：

| 项 | 实测 | 依据 |
|---|---|---|
| 下行 | 9.38 MB/s ≈ **75 Mbit/s** | 停掉整形后从阿里 / 清华源拉大文件，稳态一致 |
| 上行 | 6 路并发 7.6 MB/s ≈ **61 Mbit/s** | 单连接只能测出 6.7 M，是 TCP 窗口限制，不是带宽 |
| 物理口 | 100 Mbps 全双工 | `ethtool wan` 协商结果，与 75/61 吻合 |

两种填法的取舍：

| 填法 | 峰值带宽 | 满速时延迟 |
|---|---|---|
| `100000 / 100000`（当前，激进） | 完全跑满 | bufferbloat 回来，延迟涨明显 |
| `70000 / 56000`（实测 × 0.92，保守） | 峰值被压到 ~92% | ping 只涨 1~2ms，远程桌面/游戏丝滑 |

延迟敏感（远程桌面 UU / 游戏）就把值调回 70000/56000；只要吞吐就是现在的 100000/100000。

**这一条踩过坑，必须记住**：曾经沿用更早一次「12 Mbps」的旧测量填 `10500 / 3000`，等于把 75M 的下行压到 1/7、上行压到 1/20 —— 出口队列 4 小时丢 9.7 万包、`pk_delay` 峰值 64ms、cake 内存用满 4.3MB/4MB，表现就是远程桌面（UU）卡成幻灯片。改成 70000/56000 后：下载 1.14 → 7.69 MB/s，满速下载 ping 只涨 1.4ms，丢包 97327 → 3。

**换线路 / 换套餐后必须重测，别沿用文档里的数字：**

```sh
# 1) 先停整形，测裸带宽（不停的话测出来的就是设定值）
uci set sqm.@queue[0].enabled='0'; uci commit sqm; /etc/init.d/sqm restart
# 下行：拉一个大文件，看稳态 MB/s
curl -o /dev/null https://mirrors.ustc.edu.cn/openwrt/releases/25.12.6/targets/ramips/mt7621/openwrt-25.12.6-ramips-mt7621-rootfs.tar.gz
# 上行：单连接测不准，用 6 路并发（mwan3 / 多线程工具都行），总计就是真实上行
# 2) 满速下载时 ping 一下网关外，确认 bufferbloat：+5ms 以内算好
ping -c 30 223.5.5.5
# 3) 恢复整形并填新值（吞吐优先填 100000/100000，延迟优先填 70000/56000）
uci set sqm.@queue[0].enabled='1'
uci set sqm.@queue[0].download='100000'
uci set sqm.@queue[0].upload='100000'
uci commit sqm && /etc/init.d/sqm restart
```

改起来**不用重编固件**，LuCI → 网络 → SQM QoS 里也能改，点「应用」立即生效。

确认真的在整形：

```sh
tc -s qdisc show dev wan        # 有 cake，Sent 字节在涨
tc -s qdisc show dev ifb4wan    # 下行整形跑在 ifb 上
logread -e sqm | tail
```

跑一次测速，看 `tc -s qdisc show dev wan` 里 `Sent` 的增速 ≈ 设定的 upload，说明整形在工作。`tc -s qdisc show dev wan` 里 `dropped` 应该是**个位数或零**；如果几小时就上万，说明 download/upload 填大了，或者上游本来就在丢。

不想用了：LuCI 里取消「Enable this SQM instance」，或 `uci set sqm.@queue[0].enabled='0'; uci commit sqm`。

因为 cake 会接管 qdisc，**flow offloading 必须关着**（`99-newifi-custom` 里已显式写 0）。哪天手动打开 offloading，SQM 会立刻变成摆设。

## NTP 服务端

`enable_server=1` 之后 busybox ntpd 带 `-l` 启动，监听 `0.0.0.0:123/udp`。
客户端指到 `172.20.0.1` 即可；办公网那侧用 `192.168.116.253`，防火墙已放行 `udp/123`。

```bat
:: Windows（管理员）
w32tm /config /manualpeerlist:"172.20.0.1" /syncfromflags:manual /update
w32tm /resync
w32tm /stripchart /computer:172.20.0.1 /samples:3
```

```ini
# Linux systemd-timesyncd: /etc/systemd/timesyncd.conf
[Time]
NTP=172.20.0.1
```

路由器上验证：

```sh
pgrep -a ntpd                 # 应该能看到 -l 参数
netstat -lnup | grep :123
```

内网机器统一向路由器校时，比各自去连公网 NTP 稳，也省得每台机器各自解析公网域名。

## SFTP 传文件

`openssh-sftp-server` 已编进固件。dropbear 收到 `subsystem sftp` 请求时会 exec `/usr/lib/sftp-server`，装了这个包就直接能用，**不需要装整套 openssh-server，也不用改 dropbear 配置**。

客户端（端口 22、密码就是 root 密码）：

| 客户端 | 地址栏 |
|---|---|
| WinSCP / FileZilla | `sftp://root@172.20.0.1` |
| MobaXterm | 新建 SFTP session → 172.20.0.1 / root |
| Windows 资源管理器 | `\\172.20.0.1` 不行，SFTP 不是 SMB；用 `sftp 172.20.0.1` 或下面的一行命令 |
| 命令行（Windows 自带 OpenSSH） | `sftp root@172.20.0.1`，然后 `put 本地文件 /tmp/` |

Shell 里一行推/拉（Windows 10+ 自带 `scp`，用的是同一套 SSH）：

```powershell
scp .\openwrt-25.12.6-...-sysupgrade.bin root@172.20.0.1:/tmp/
scp root@172.20.0.1:/etc/config/network .
```

注意两点：
- 默认落在 `/root`（overlay），**大文件放 `/tmp`**（内存盘，重启没）。别把固件往 `/root` 里塞，25MB 的 overlay 顶不住。
- `/usr/lib/sftp-server` 只在 overlay 占 113 KB；刷了带这个包的固件后它就在 squashfs 里，不占。

## 界面：中文 + argon 主题

语言固定 `zh_cn`（不依赖浏览器 Accept-Language），主题用 argon（左侧竖排菜单）。整套文件都在 `files/` 里，直接进 squashfs。

**argon 3.x 是「四件套」，只搬一层就会挂，而且编译期看不出来：**

| 层 | 文件 | 缺了会怎样 |
|---|---|---|
| 模板 | `usr/share/ucode/luci/template/themes/argon/*.ut` | 主题不生效，回落默认样式 |
| ucode 模块 | `usr/share/ucode/luci/argon-palette.uc`、`argon-branding.uc` | **整个 web 500**：`Unable to compile head.ut: Unable to resolve path for module 'luci.argon-palette'` |
| 前端 JS | `www/luci-static/resources/menu-argon.js` / `argon-compat.js` / `argon-appearance.js` / `argon-overview.js` / `argon-sshkeys.js` / `argon-graphs.js` | 首页 200 但**左侧菜单整块空白**（菜单是 JS 填进 `#mainmenu` 的，js 404 就永远 `display:none`） |
| rpcd 后端 | `usr/libexec/rpcd/luci.argon*` + `usr/share/rpcd/acl.d/luci-theme-argon.json` | 主题设置页读不到参数 |

这两个坑都是真踩过的。现在 CI 有静态闸：扫所有 `.ut` 里的 `from 'luci.xxx'` 和 `L.require('argon-*' | 'menu-argon')`，对应文件不在 `files/` 里就直接构建失败。

**万一还是开不了页面**（SSH 还能进的情况下），切回官方主题救急：

```sh
uci set luci.main.mediaurlbase='/luci-static/bootstrap'
uci delete luci.themes.Argon
uci commit luci && /etc/init.d/uhttpd restart
```

刷完机 root 是空密码时，`99-newifi-custom` 会自动设成 `password`（已有密码不动），并显式打开 dropbear 的密码认证——否则空密码 + 主题报错会同时堵死 SSH 和 LuCI 两个入口。

## OpenClash 内置订阅

`99-newifi-custom` 首启把订阅**在线地址**直接写进 uci，**不下载订阅内容**：

| 项 | 值 |
|---|---|
| 订阅名 | `clash_daimao_qzz` |
| 在线地址 | `https://clash.daimao.qzz.io:8890/s/d9dbfa78a7f7b2bb307b983e.yaml` |
| UA | `clash-verge/v2.4.5`（`sub_convert=0`，直连，不过订阅转换） |
| `config_path` | `/etc/openclash/config/clash_daimao_qzz.yaml` |

- **构建期不拉订阅**：固件里没有订阅 yaml；CI 预检 grep 首启脚本里的地址，根文件系统校验反过来断言 `$ROOT/etc/openclash/config/clash_daimao_qzz.yaml` 不存在。
- **首启在线拉**：首启脚本在 S10boot 阶段写上述 uci（含 `enable=1`），OpenClash 安装包本就自带 `/etc/rc.d/S99openclash`，所以本轮 rcS 走到 S99（S20network 之后、WAN 已通）就会自动拉起 OpenClash，脚本里不用手动 start。OpenClash init 的 `config_choose` 发现 `config_path` 的 yaml 不存在，会按内置地址在线拉取（约 12 KB，写 `/etc/openclash/config/clash_daimao_qzz.yaml`），成功后自动重启内核生效。`/etc/openclash/config` 目录在镜像里不存在（包不带），由首启脚本先 `mkdir -p`（下载是 `/tmp/x.yaml -> /etc/openclash/config/x.yaml` 的 mv，缺目录会静默失败）。
- **换订阅只改一处**：改 `files/etc/uci-defaults/99-newifi-custom` 里的 `clash_daimao_qzz.address`；`name` 和 `config_path` 的文件名保持 `clash_daimao_qzz` 一致即可，push 重编。
- 首次启动还要在线下 Mihomo mipsle 内核（约 19 MB）和 GeoSite/GeoIP，全走 `/tmp` 内存盘（小闪存模式）；内核与版本检查默认走 jsDelivr CDN（`github_address_mod='https://cdn.jsdelivr.net/'`，同当前路由器），开机后第一次跑 OpenClash 头几十秒 DNS 可能要等内核就绪。

## 验证

```sh
ip -4 -o addr show | grep -v 127.0.0.1     # 三个地址对不对
ip route get 10.85.200.99                  # 是否走 wan2
ls /lib/modules/*/ | grep -E 'mt7603e|mt76x2e'  # 两个无线驱动都在
iw dev                                    # 两个 SSID 都起来了
uci show wireless | grep -E 'ssid|disabled'     # disabled=0，SSID 是 TP-LINK_*
logread -e proxy-mipsle | tail             # 内置二进制启动日志
uci show openclash | grep -E 'small_flash|config_path|enable='  # 小闪存=1、config_path 指向订阅、enable=1
uci show openclash | grep -A3 config_subscribe              # 内置订阅在线地址（刷完就有，不用手填）
ls -l /etc/openclash/config/clash_daimao_qzz.yaml           # 首启按内置地址在线拉下来的订阅（固件里没有）
ls -l /tmp/etc/openclash/core/clash_meta   # 内核在内存盘（启动后才有）
pgrep -af clash                            # OpenClash 内核在跑（配置并启动后）
ls /lib/modules/*/nft_tproxy.ko            # nftables TPROXY 模块
ls /lib/modules/*/inet_diag.ko             # PROCESS-NAME 规则用的诊断模块
netstat -lnup | grep :123                  # NTP 服务端在听
tc -s qdisc show dev wan | head -3         # SQM 的 cake 挂上了
ls -l /usr/lib/sftp-server                 # SFTP 子进程在（WinSCP 用得上）
curl -x http://cl:cl@172.20.0.1:1089 -sI https://www.baidu.com | head -1
```

## 目录

```
.github/workflows/build.yml               ImageBuilder 出固件 → 内容校验
files/etc/uci-defaults/99-newifi-custom   首启一次性配置
files/etc/init.d/proxy-mipsle             代理服务（直接用内置二进制）
files/usr/bin/proxy-mipsle                代理二进制（CI 编进固件，~17MB）
# OpenClash apk 不入库：CI 按 build.yml 钉死的 0.48.002 + sha256 从 Release 下载后装进镜像
files/usr/share/ucode/luci/*.uc           argon 主题的 ucode 模块（palette / branding）
files/www/luci-static/resources/*.js      argon 主题的前端（菜单渲染、明暗模式、状态页卡片）
files/usr/libexec/rpcd/luci.argon*        argon 主题的 rpcd 后端
```

`.gitattributes` 强制 LF。**shell 脚本被 checkout 成 CRLF 会直接跑挂**，别改成 `core.autocrlf=true` 那一套。
`99-newifi-custom` / `proxy-mipsle` 两个脚本必须保持 `100755`。内置二进制只有 `proxy-mipsle`，在 `.gitattributes` 里标了 `binary`，绝不能被 LF 转换——CI 预检和根文件系统校验都会核对 sha256（`d71ffeb7…ff201ff`）和 ELF 魔数，坏了直接构建失败。
