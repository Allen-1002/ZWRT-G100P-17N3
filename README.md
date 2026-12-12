# ZWRT / iStoreOS for ZTE G100P-17N3（256M NAND）

本仓库是 **中兴 ZXEN G100P-17N3（256 MiB SPI-NAND，`vid=10`）** 的 iStoreOS 25.12.6 固件源码。

- 基于 [Heroicus/ZWRT-G100S-17N3](https://github.com/Heroicus/ZWRT-G100S-17N3)，以及它的上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)。
- 平台为 ZX279133，内核 Linux 7.3.8。
- 在上游基础上，补了 **2.5G 口 NPU 硬件卸载** 和 **Wi-Fi 转发（软件快速通道 + D-15 硬件快速路径）** 的修复。
- 所有改动都在这台光猫上实测过，作为主路由（PPPoE 拨号）长期使用。

> 上游原版 README（同时介绍 G100S 512M 和 G100P 256M）保存在 [docs/UPSTREAM_README_ZH.md](docs/UPSTREAM_README_ZH.md)。
> 256M 版的移植细节、刷机步骤和救砖方法见 [docs/G100P_256M_PORT_ZH.md](docs/G100P_256M_PORT_ZH.md)。

---

## 一、适用机型与分区

| 项目 | 内容 |
| --- | --- |
| 机型 | ZTE ZXEN **G100P-17N3**（`vid=10`） |
| 设备标识 | `zte,g100p-17n3-256m`（`compat_version = 1.0`） |
| SoC / 内存 | ZX279133（2× Cortex-A53），内存 512 MiB（系统可见约 405 MiB） |
| 闪存 | Winbond W25N02GV **256 MiB SPI-NAND** |
| 分区布局 | 前 23 MiB 原厂引导和校准区不动；`mtd7` kernel 16 MiB @ `0x1700000`；`mtd8` ubi **213 MiB** @ `0x2700000`（可写 overlay 约 150–170 MiB）；末尾 4 MiB 保留 |
| 网口 | `lan1` 是 ZX279201 伴生 **2.5G** 口；另有若干千兆口；内置 XG-PON |
| Wi-Fi | MT7996（2.4G + 5G，Wi-Fi 7）。**没有 WED，WOE 硬件卸载也用不了** |

**不能刷到 G100S-17N3（512M，compat 2.0）或其他 ZX279133 机型上。** 两种分区布局不通用。

---

## 二、相对上游做了什么

### 1. 2.5G 口（lan1）NPU 硬件卸载

已通过 [Heroicus/ZWRT-G100S-17N3 PR #2](https://github.com/Heroicus/ZWRT-G100S-17N3/pull/2) 合入上游。

| 补丁 | 问题 | 修复 |
| --- | --- | --- |
| `735-net-zx279133-companion-flow-offload-gate` | 伴生 2.5G 口的流不允许进入硬件流表 | 放开 UNI57 的流表卸载门控 |
| `736-net-zx279133-companion-uni57-vlan-member` | SDT0 VLAN 表里没有 port 57 这个出口成员，PPU 微码因此走 VLAN 丢弃分支（原因码 31），WAN→lan1 下行在硬件里被丢 | 把 UNI57 加进 VID0 和 CPU 准入行的出口成员 |

实测（2000M PPPoE，2.5G 口）：软件转发 0.5–1.2 Gbit/s，softirq 占 78–90%；开硬件卸载后 **1.86–2.08 Gbit/s**，CPU 空闲 90% 以上。

### 2. Wi-Fi 能走 flowtable 软件快速通道

| 补丁 | 问题 | 修复 |
| --- | --- | --- |
| `package/kernel/mac80211/patches/subsys/990-wifi-mac80211-sw-forward-path-without-wed` | 没有 WED 时，`mt7996_net_fill_forward_path()` 返回 `-ENODEV`。mac80211 把错误原样上抛，7.3 的 `nft_dev_forward_path()` 就拒绝建流，Wi-Fi 流量永远进不了 flowtable，每个包都要走完整的 netfilter | 没有硬件路径时，把转发路径终止在 VAP，当作普通以太网一跳 |
| `737-net-zx279133-wifi-flowtable-sw-fallback` | D-15 关闭时，mac80211 的 VAP 没有 NPU vport，绑定 flowtable 被拒（`-EOPNOTSUPP`），firewall4 把 `phy*-ap*` 从 offload flowtable 里删掉 | 允许 VAP 绑定 flowtable；逐流硬件下发仍然会失败，所以这些流留在软件快速通道 |

实测：D-15 关闭时，Wi-Fi 多线程下载从约 500 Mbit/s 提到 **870–1100 Mbit/s**，连接显示 `[OFFLOAD]`。

### 3. Wi-Fi D-15 硬件快速路径

D-15 是 PPU 微码里的 Wi-Fi 快速路径：上行 D-15b，下行 D-15a。修复前，开启 `wifi_d15_en=Y` 后 Wi-Fi 终端没网，修完后的版本会死机重启。三个补丁修完后可以正常使用：

| 补丁 | 问题 | 修复 |
| --- | --- | --- |
| `738-net-zx279133-wifi-d15-uplink-meta4` | 驱动把 `WIFI_UP \| vport` 写进 TX 描述符 `metadata[1]`，`metadata[4]` 留成 `0x08000000`。PPU 只读 `metadata[4]`（进 SPR[9]），D-15b 在 PC 7196 检查 `SPR[9][31:28]==5`，永远不成立，于是上行包全部死在原厂 CPU-TX 路径（PC 1937→2008） | 把标记写进 `metadata[4]`，和 USB WAN vport 的做法一致 |
| `739-net-zx279133-wifi-d15a-egress-meta3-vport` | D-15a（PC 7176）给下行帧打 `meta3 = 0x57468000 \| da_port`。RX 路径要求 `(meta3 & 0x3f) == source_port`，但 `source_port` 是**入口**端口（PON 为 0），所以 WAN→Wi-Fi 的硬件流回包全被交给 PON 网卡，当作 `PACKET_OTHERHOST` 悄悄丢掉 | 只要有 WF 魔数、vport 在范围内，就按 meta3 里的 vport 转给 Wi-Fi |
| `740-net-zx279133-wifi-egress-no-double-xmit` | `net_xmit_eval(dev_queue_xmit(skb))`：`net_xmit_eval` 是会把参数求值两次的宏，大部分 skb 被发送、释放两次，造成 slab 损坏（ramoops 抓到 IDM NAPI GRO 里的 `list_add corruption`），随后 panic 重启 | 先把返回值存起来再判断 |

实测：手机 5G，149 信道 80MHz，2000M 宽带。
- D-15 开启：测速 **854 / 860 / 889 Mbit/s**，CPU 65–78%；连续传了 275 万帧（3.9 GB），`dn_drops=0`，没有重启。
- D-15 关闭（只走软件快速通道）：约 500 Mbit/s，双核跑满。
- 有线 2.5G 口不受影响：1883 Mbit/s。

这三个补丁（以及 990）已提交上游：[Heroicus/ZWRT-G100S-17N3 PR #3](https://github.com/Heroicus/ZWRT-G100S-17N3/pull/3)。上游已经用自己的补丁实现了 737 的功能，所以 PR 里的编号顺延为 741–743。

### 4. 其他

- `configs/g100p-17n3-256m-istoreos-25.12.defconfig`：
  - 把 `kmod-dummy` 编进固件。透明代理 Nikki 需要它；`kmod-inet-diag` 上游已经内置。
  - 把 Docker 需要的 `kmod-veth`、`kmod-br-netfilter`、`kmod-nf-ipvs`、`kmod-ipt-nat`、`kmod-ipt-nat6`、`kmod-ipt-physdev` 编进固件。

---

## 三、推荐的运行时设置（不在固件里，需要手动加）

下面这些是实测得出的最佳设置，都写在 `/etc/rc.local` 或 `/etc/config/wireless` 里。升级时选"保留配置"就会保留。

### 1. 开启 D-15（`/etc/rc.local`）

```sh
echo Y > /sys/module/npu/parameters/wifi_d15_en
```

运行中切换 D-15 后，需要 `fw4 reload`，并让终端重新连一次 Wi-Fi（重写 WLTBL 表项）。

### 2. 关闭 AQL（`/etc/rc.local`）

MT7996 上报给 mac80211 的发送速率恒为 6 Mbit/s，`station dump` 里的信号和速率也不可信。AQL 按这个假速率估算空口时间，会过度限流。D-15 下行流量来得又快又集中，TID0 队列里 CoDel 大量丢包（约 2 万 / 224 万包），TCP 降速，测速跑到一半就掉到 70–80 Mbit/s。

关掉 AQL 后，丢包降到 415 / 280 万包，掉速消失：

```sh
for i in 1 2 3 4 5 6 7 8 9 10; do
  [ -w /sys/kernel/debug/ieee80211/phy0/aql_enable ] && { echo 0 > /sys/kernel/debug/ieee80211/phy0/aql_enable; break; }
  sleep 2
done
```

根本的修法是让驱动上报真实速率，目前还没有做。

### 3. DSCP → Wi-Fi 优先级映射（`/etc/config/wireless`）

部分运营商（实测中国移动）给所有下行流量打 TOS `0x04`（DSCP 1 / LE）。OpenWrt 默认的 `qos_map` 把 DSCP 1 映射到 UP1，于是 **所有 Wi-Fi 下行都进了 BK（背景）队列**。把 UP1 那一段改成 `255,255`，流量就回到 BE 队列：

```sh
uci set wireless.default_radio0.iw_qos_map_set='0,0,2,16,255,255,255,255,18,22,24,38,40,40,44,46,48,56'
uci set wireless.default_radio1.iw_qos_map_set='0,0,2,16,255,255,255,255,18,22,24,38,40,40,44,46,48,56'
uci commit wireless
```

### 4. 5G 信道

- 推荐 **149 信道、80MHz**：国内 149–165 允许较高发射功率，非 DFS，实测稳定。
- **149–165 不支持 160MHz**。在这一段选 160MHz 时，hostapd 报 `channel is disabled`，5G 起不来，手机搜不到。
- 160MHz 只能用 36–64，其中 52–64 是 DFS。实测不如 149/80MHz 稳定。
- 改完 Wi-Fi 设置，偶尔会出现 `Failed to create phy0.1-ap0 ... Operation not permitted`，5G 起不来。重启光猫就能恢复。

---

## 四、已知限制

- **Wi-Fi CPU 占用**：mac80211 + mt76 软件栈每帧大约要 2 万 CPU 周期。D-15 省掉了转发这一段，但 Wi-Fi 驱动本身的开销还在，约每 100 Mbit/s 占 8–10% CPU。原厂固件用联发科私有栈加 WOE 硬件环，开销低得多。WOE 在这个固件里还没打通。
- **AQL**：见上文，需要手动关闭。
- **Docker**：上游 kmod 源没有打包 Docker 需要的内核模块，本仓库已把 `kmod-veth`、`kmod-br-netfilter`、`kmod-nf-ipvs`、`kmod-ipt-nat`、`kmod-ipt-nat6`、`kmod-ipt-physdev` 编进固件（`bridge-nf-call-*` 默认仍为 0，不影响桥接转发）。`dockerd`、`docker`、`luci-app-dockerman` 可以从 OpenWrt 官方源用 `apk add` 安装；建议把 `data_root` 指到外接硬盘。内存只有约 405 MiB，只适合跑一两个轻量容器。
- **后装的软件**：sysupgrade 只保留配置，不保留后装的软件（Nikki、mihomo、tcpdump 等），升级后要重装。
- **外接硬盘**：USB 3.0 正常（约 270–290 MB/s）。控制器不支持 UAS streams，会自动退回 usb-storage 模式。

---

## 五、编译

在 Linux 服务器上：

```bash
git clone https://github.com/Allen-1002/ZWRT-G100P-17N3.git
cd ZWRT-G100P-17N3
./tools/g100s-17n3/build-g100p-256m.sh --deps   # 首次：安装依赖和 Go bootstrap
./tools/g100s-17n3/build-g100p-256m.sh          # 之后：-j 自动；--no-feeds-update 可以跳过更新 feeds
```

产物在 `out-g100p-256m/`：
- `istoreos-zte-zx279133-zte_g100p-17n3-256m-squashfs-sysupgrade.bin`：正式固件，网页升级用
- `*-transit-initramfs.itb`：内存过渡镜像，从原厂固件迁移时的第一阶段用
- `g100p-migrate-256m.sh`、`g100s_mk_env.py`、`tftp_recv.py`、`mtd_write_strict`、`mtd_erase_strict`：刷机工具
- `SHA256SUMS.txt`

注意：
- 不要开 `CONFIG_ALL_KMODS=y`，它会改变 `struct net_device` 的布局。改了内核或 kmod 选项后，先清理 `build_dir/target-aarch64_cortex-a53_musl/linux-zte_zx279133`，再完整编译一次。
- 本仓库的内核和上游 kmod 源编译出来的不是同一个内核。**OpenWrt 官方源的 `kmod-*` 装不上**，需要的内核模块请编进固件。

---

## 六、刷机

- **从原厂中兴固件迁移**：按 [docs/G100P_256M_PORT_ZH.md](docs/G100P_256M_PORT_ZH.md) 操作。流程是：整片备份 → 阶段一（原厂 Telnet）→ 阶段二（内存过渡系统）。每一步都会回读校验，失败会自动回到原厂系统。
- **已经刷了本固件或上游 256M 固件**：在网页的"系统 → 备份与升级"里上传 `*-256m-squashfs-sysupgrade.bin`，勾选"保留配置"。
- 刷完后首次进入：`http://192.168.100.1/`，默认密码 `password`。如果保留了旧配置，就用你原来的 LAN 地址。

---

## 七、提交记录（在上游基础上新增的部分）

| 提交 | 内容 |
| --- | --- |
| `zx279133: enable NPU hardware offload on the ZX279201 companion 2.5G port` | 2.5G 口硬件卸载（已合入上游 PR #2） |
| `wifi: let routed Wi-Fi flows use the flowtable on WED-less zx279133` | 990 + 737 + `kmod-dummy` |
| `net: zx279133: put the D-15 Wi-Fi uplink tag in IDM TX metadata[4]` | 738 |
| `net: zx279133: steer D-15a Wi-Fi egress on the meta3 vport` | 739 |
| `net: zx279133: do not transmit D-15 Wi-Fi egress skbs twice` | 740 |
| `g100p: build Docker kernel modules into the image` | Docker 所需内核模块编进固件 |

---

## 致谢与许可

- 基于 [iStoreOS](https://github.com/istoreos/istoreos)（`istoreos-25.12`）和 [OpenWrt](https://openwrt.org/)。
- ZX279133 平台适配来自 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)；G100S/G100P 固件来自 [Heroicus/ZWRT-G100S-17N3](https://github.com/Heroicus/ZWRT-G100S-17N3)。
- 许可沿用上游：OpenWrt 主体为 **GPL-2.0-only**（见 [COPYING](COPYING)），各组件的许可见 [LICENSES/](LICENSES/) 和各软件包自己的声明。本仓库新增的补丁同样以 GPL-2.0-only 发布。
