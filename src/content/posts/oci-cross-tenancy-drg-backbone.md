---
title: "用跨租户 DRG 和 NAT on DRG 组建零费用 OCI 多区域私网与 Jumbo MTU 9000 实测"
published: 2026-12-21
updated: 2026-12-21
description: "在不重建重叠 10.0.0.0/16 VCN 的前提下，通过跨租户 RPC、无状态 NAT on DRG 和宿主机双速 MTU 配置打通跨太平洋 MTU 9000 内网，并对比公网骨干、MTU 1500、内核态 WireGuard、2-Hop DRG 中转与跨区 NLB 的实测性能、CPU 拆解和 Usage API 账单。"
tags: [networking, oci, drg, mtu, wireguard, benchmark]
category: Networking
lang: zh_CN
draft: false
---

我手里有四个独立账号的 Oracle Cloud（OCI）实例，分别在圣何塞（`us-sanjose-1`）、东京（`ap-tokyo-1`）、大阪（`ap-osaka-1`）和新加坡西（`ap-singapore-2`）。前三个是升级过 PAYG 的账号，新加坡西是未升级的 Always Free 账号。这些机器之间需要互传数据、拉监控指标和跑跨区域服务，此前一直靠 WireGuard 或 Tailscale 叠在公网上组网。

在 2 核 ARM（`VM.Standard.A1.Flex`）上，跨太平洋跑 WireGuard 会吃掉一半以上的 CPU，单流吞吐也跑不满 2 Gbps 网卡。OCI 原生提供跨区域的动态路由网关（DRG）和远程对等连接（RPC），可以直接把不同 Region 的 VCN 接成三层私网，并且支持跨区域 Jumbo MTU 9000。实际落地时有两个绕不开的问题：这几个实例分布在不同的 OCI 租户下，而且建号时默认的 VCN 网段全是 `10.0.0.0/16`，互相重叠。

这篇文章记录如何在不删实例、不重建 VCN、不产生额外费用的前提下，用跨租户 RPC 和 NAT on DRG 把三个 PAYG 区域接成全互联私网，并把公网直连、DRG MTU 1500、DRG MTU 9000、内核态 WireGuard、2-Hop DRG 中转和跨区 NLB 放到同一套测试里做了对照，最后用 OCI Usage API 核对了近 30 天的实际出账。

## 跨区公网本来就走 OCI 骨干网

动手搭 DRG 之前，先确认一个经常被误解的事实：在同一个 OCI Realm 内，不同 Region 的公网 IP 之间默认就会走 Oracle 自己的全球骨干网（AS31898），不会绕到第三方国际公网。

从圣何塞（`sj`）直接 `mtr` 东京（`tyo`）、大阪（`kix`）和新加坡西（`sg`）三个独立账号的公网 IP，结果都是 3 跳直达，中间跳点全部在 Oracle 自有网段（`140.91.x.x` / `217.142.x.x`）：

```text
HOST: sj -> tyo (Public IP)       Loss%   Snt   Last   Avg  Best  Wrst
  1.|-- 140.91.234.220             0.0%     3    0.3   0.3   0.2   0.3
  2.|-- 140.91.207.52              0.0%     3  100.6 100.5 100.5 100.6
  3.|-- <tyo_public_ip>            0.0%     3  100.9 100.9 100.8 100.9
```

把公网和 DRG 私网的基础延迟摆在一起看，两者基本重合：`sj -> tyo` 都是 `100.0 ms`，`sj -> kix` 都是 `107.0 ms`，`tyo -> kix` 分别是 `8.59 ms` 和 `8.62 ms`，`sj -> sg` 跨独立免费账号公网 3 跳为 `167.0 ms`（0% 丢包）。

如果只看空载 ping 延迟，DRG 不会比 OCI 公网更快。DRG 提供的差异在数据面和控制面：跨洲端到端 MTU 9000、不经过加密隧道的原生三层私网、以及无状态地址转换与云端多跳转发。

## 跨租户互联与 NAT on DRG

圣何塞、东京和新加坡西创建时的默认 VCN 都是 `10.0.0.0/16`，只有晚一点开的大阪用了 `10.2.0.0/16`。常见做法是新建不重叠的 VCN 再迁机器，或者给实例挂第二张 VNIC（但免费 x86 Micro 形态只支持单网卡）。

OCI DRG v2 支持 **NAT on DRG**，可以在 VCN 挂载到 DRG 的 Attachment 上直接配置无状态 1:1 整段映射（`/16 -> /16`），免费且在云端转发面线速执行。配置后，圣何塞对外呈现为 `10.3.0.0/16`，东京呈现为 `10.4.0.0/16`，大阪保持 `10.2.0.0/16` 不变，机器内部的真实私网 IP（`10.0.0.x`）和正在跑的服务完全不用改动。

![OCI 跨租户多区域 DRG + NAT on DRG 拓扑](/blog/images/oci-drg-topology.svg)

跨租户建立 RPC 需要在双方根 Compartment 写一组对称的 IAM Policy。发起方（Requestor）要声明对端租户并用 `Endorse` 授权：

```text
Define tenancy AccOsaka as <acceptor_tenancy_ocid>
Allow group Administrators to manage remote-peering-from in tenancy
Endorse group Administrators to manage remote-peering-to in tenancy AccOsaka
```

接收方（Acceptor）用 `Admit` 放行发起方的管理组：

```text
Define tenancy ReqSJ as <requestor_tenancy_ocid>
Define group ReqAdminSJ as <requestor_admin_group_ocid>
Admit group ReqAdminSJ of tenancy ReqSJ to manage remote-peering-to in tenancy
```

这里有一个很省事的机制：跨租户配对时，只需要 Requestor 订阅 Acceptor 所在的 Region（并等待 Default Identity Domain 复制状态变为 `REPLICATION_ENABLED`），Acceptor 本身不需要跨区订阅。我的大阪账号只订阅了 `ap-osaka-1` 一个区，依然和圣何塞、东京建立了双边 RPC。

DRG 路由表方面，各区域的 VCN Attachment 绑定一张静态路由表，将对端影子网段指向对应的 RPC Attachment；RPC Attachment 绑定一张静态路由表，将本端影子网段指向 VCN Attachment。最后在各 VCN 子网路由表中把对端影子 `/16` 指向本地 DRG 即可。

## 宿主机双速 MTU 9000 配置

OCI 的虚拟网卡和 DRG 跨区私网都支持 MTU 9000，但直接执行 `ip link set dev enp0s6 mtu 9000` 会立刻导致公网流量出现 PMTU 黑洞（公网出口仍然是 MTU 1500）。

安全的做法是按顺序下发路由，先把公网默认路由和 IPv6 锁在 1500，再拉高接口 MTU，只对内网汇总路由 `10.0.0.0/8` 放行 9000：

```bash
# 1. 先把 IPv4 默认路由钳制在 MTU 1500（metric 50 覆盖 DHCP 续租的默认路由）
ip -4 route replace default via 10.0.0.1 dev enp0s6 src <local_ip> metric 50 mtu 1500

# 2. 提升物理 VNIC 到 MTU 9000，并刷新 fq qdisc 让 quantum 同步更新到 18028 B
ip link set dev enp0s6 mtu 9000
tc qdisc replace dev enp0s6 root fq

# 3. 锁定 IPv6 接口 MTU 为 1500，避免公网 IPv6 黑洞
echo 1500 > /proc/sys/net/ipv6/conf/enp0s6/mtu

# 4. 仅对 OCI 私网 10.0.0.0/8 开启 MTU 9000
ip -4 route replace 10.0.0.0/8 via 10.0.0.1 dev enp0s6 src <local_ip> metric 50 mtu 9000
```

配置完成后，从圣何塞直接发 8972 字节不分片 ICMP 包到东京的影子 IP `10.4.0.78` 和大阪的 `10.2.0.211`（加上 28 字节 IP+ICMP 头正好 9000 字节），跨太平洋全程 0% 丢包：

```text
$ ping -M do -s 8972 -c 20 10.4.0.78
20 packets transmitted, 20 received, 0% packet loss
rtt min/avg/max/mdev = 100.401/100.416/100.431/0.015 ms
```

## 吞吐、重传与 UDP 实测

为了把变量尽量收紧，四台实测机器全部是 `VM.Standard.A1.Flex`（2 OCPU / 12 GB RAM）、Debian 13、内核开启 `bbr + fq`。对比 DRG MTU 9000（P1）和 DRG MTU 1500（P2）时，不改网卡 MTU，只通过 `iperf3 -M 8948` / `-M 1460` 和 `ping -M do -s 8972` / `-s 1472` 切换；公网直连（P3）走默认 MTU 1500；WireGuard（P4）在双端公网 IP 上临时建内核态 `wg-bench` 接口（MTU 1420）。每组节点对按随机顺序跑 3 轮 ICMP（累计 300 个样本），在 50 GiB 总流量预算内完成各路径 TCP/UDP 对照；所有 `iperf3` 均跳过慢启动前几秒并统计双端 `/proc/stat`。

### TCP 吞吐、重传与延迟

| 节点对 | 路径 | RTT P50 / P95 / P99 (ms) | Jitter (ms) | DF-MTU 验证 | TCP 单流 中位 [范围] (Mbps) | TCP 4 流 中位 [范围] (Mbps) | TCP 4 流重传 (中位) | 双端总 CPU 源/宿 (%) |
|---|---|---:|---:|---:|---|---|---:|---:|
| `sj-tyo` | DRG MTU 9000 | 100.0 / 101.0 / 101.0 | 0.02 | 8972 B 0% 丢包 | **2034.27** [1891.3–2041.1] | **2032.53** [1975.2–2118.9] | **22,040** | 31.5 / 19.2 |
| `sj-tyo` | DRG MTU 1500 | 101.0 / 101.0 / 101.0 | 0.00 | 1472 B 0% 丢包 | 2004.94 [2004.6–2005.0] | 1963.09 [1949.1–2049.8] | 77,112 | 30.2 / 22.4 |
| `sj-tyo` | 公网骨干 (1500) | 100.0 / 100.0 / 101.0 | 0.03 | — | 2004.89 [1975.8–2004.9] | 2025.22 [1982.3–2039.1] | 49,016 | 31.4 / 21.0 |
| `sj-tyo` | 内核 WireGuard (1420) | 101.0 / 101.0 / 102.0 | 0.18 | — | 548.11 [374.7–649.0] | 1239.41 [351.3–1255.0] | 63,553 | 50.3 / 49.5 |
| `sj-kix` | DRG MTU 9000 | 107.0 / 108.0 / 108.0 | 0.02 | 8972 B 0% 丢包 | 1801.04 [1750.4–1851.7] | 1955.46 [1888.8–2022.1] | **14,855** | 25.7 / 9.2 |
| `sj-kix` | DRG MTU 1500 | 107.0 / 108.0 / 108.0 | 0.00 | 1472 B 0% 丢包 | 1911.74 [1818.7–2004.8] | 1966.15 [1948.8–1983.5] | 88,863 | 27.7 / 11.2 |
| `sj-kix` | 公网骨干 (1500) | 107.0 / 107.0 / 108.0 | 0.02 | — | 1952.29 [1900.5–2004.1] | 1998.10 [1946.0–2050.2] | 85,423 | 26.7 / 14.8 |
| `sj-kix` | 内核 WireGuard (1420) | 108.0 / 108.0 / 109.0 | 0.13 | — | 701.80 [461.1–942.6] | 1303.45 [1296.9–1310.1] | 19,099 | 35.7 / 24.1 |
| `tyo-kix` | DRG MTU 9000 | 8.62 / 8.87 / 8.95 | 0.07 | 8972 B 0% 丢包 | **2081.09** | **2080.81** | **0** | 21.5 / 21.0 |
| `tyo-kix` | DRG MTU 1500 | 8.95 / 9.20 / 9.31 | 0.08 | 1472 B 0% 丢包 | 2005.21 | 2005.27 | 0 | 25.2 / 23.1 |
| `tyo-kix` | 公网骨干 (1500) | 8.59 / 8.72 / 8.77 | 0.07 | — | 2005.17 | 2005.03 | 16 | 20.9 / 18.7 |
| `tyo-kix` | 内核 WireGuard (1420) | 8.59 / 8.80 / 9.82 | 0.24 | — | 1826.83 | 1907.48 | 24,856 | 60.2 / 54.4 |

单看 TCP 吞吐，DRG MTU 1500 和公网骨干在三条 PAYG 链路上都能跑到 2 Gbps 左右。干净对照下，`tyo-kix` 的 MTU 9000 与 MTU 1500 吞吐比正好是 `2081.09 / 2005.21 = 1.0378`（+3.78%），与 L2 帧头效率比 `(8948/9014) / (1448/1514) = 1.0379` 完全吻合，两边反推出的都是同一个 `2000 Mibit/s`（约 `2.097 Gbps`）的 OCI L2 限速器。`sj-tyo` 和 `sj-kix` 开到 MTU 9000 后，4 流 TCP 重传段数从 `77,112` 和 `88,863` 降到 `22,040` 和 `14,855`，不过由于单段载荷大 6.18 倍，按重传字节量算 P1（约 197 MB，占发送量 15.1%）反而高于 P2（约 112 MB，8.9%）；真正导致 P2 单流 0 重传以及跨洋 WireGuard 掉到 `548-702 Mbps` 的原因，在下面一节用 `ss -tin` 和 `ethtool -S` 单独做了对照排查。

### 高 PPS 下的 1 Gbps UDP 对比

换成 UDP 定速压测时，MTU 9000 与 MTU 1500 的差距就很直观了。同等 1 Gbps 速率下，`8900 B` 载荷的包率约为 `14k pps`，而 `1400 B` 载荷约为 `90k pps`（高出 6.35 倍）：

| 节点对 | DRG MTU 9000 (`-l 8900`) 500M / 1G | DRG MTU 1500 (`-l 1400`) 500M / 1G | 公网骨干 (`-l 1400`) 500M / 1G |
|---|---|---|---|
| `sj-tyo` (100 ms) | **475.89 (0.01%)** / **949.65 (0.23%)** | 329.21 (0.14%) / 510.74 (2.92%) | 321.66 (0.11%) / 631.64 (4.82%) |
| `sj-kix` (107 ms) | **474.32 (0.02%)** / **947.69 (0.13%)** | 308.43 (0.03%) / 336.21 (0.38%) | 293.52 (0.02%) / 782.02 (9.72%) |
| `tyo-kix` (8.6 ms) | **497.61 (0.01%)** / **995.28 (0.01%)** | 425.96 (0.69%) / 377.48 (0.31%) | 430.05 (0.00%) / 967.44 (2.75%) |

在 `1400 B` 小包下，单线程 `iperf3 -u` 频繁掉进发送端低效状态，吞吐漂移在 `303-999 Mbps`，并且 `iperf3 -b` 按累计平均速率补发会在后一秒打出 `1.5-1.7 Gbps` 的突发，把接收端默认的 `212 KB` 缓冲打爆（公网丢包 `4.8%-9.7%`）。切到 DRG MTU 9000 后，三条跨洋与短距链路仅需 `14k pps` 就稳定交付 `948-995 Mbps`，丢包维持在 `0.01%-0.23%`。

## CPU 占用拆解：内核态 vs 用户态

前面表格里，`tyo-kix` 跑满时 WireGuard 的总 CPU 比 DRG 高出近 3 倍。我专门在 `tyo -> kix`（4 流 TCP）上把 `/proc/stat` 拆成 `user / sys / softirq / steal` 几个分项，并同步抓取了 `ps -eLo pcpu,comm` 线程排行：

| 方案（`tyo -> kix` 4 流 TCP） | 吞吐 (Mbps) | 节点 | 总 CPU | `user` | `sys` | `softirq` | 内核合计 (`sys+softirq`) | `steal` |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| DRG MTU 9000 | 2,080.99 | `tyo` (源) | 26.58% | 5.33% | 4.82% | 11.83% | **16.66%** | 4.60% |
| DRG MTU 9000 | 2,080.99 | `kix` (宿) | 25.48% | 0.43% | 4.94% | 13.95% | **18.88%** | 6.17% |
| 内核 WireGuard (MTU 1420) | 1,868.34 | `tyo` (源) | 69.99% | 2.50% | 34.94% | 16.60% | **51.54%** | 15.96% |
| 内核 WireGuard (MTU 1420) | 1,868.34 | `kix` (宿) | 66.71% | 0.64% | 29.61% | 23.99% | **53.60%** | 12.46% |

多出来的 CPU 几乎全在内核态和虚拟化层，用户态不到 3%：

- `sys` 从 `4.8%-4.9%` 跳到 `29.6%-34.9%`。线程列表里排在最前面的就是 `kworker/0:4+wg-crypt-wg-bench`（24.7%）、`kworker/0:2-wg-crypt-wg-bench`（17.3%）和 `kworker/0:1+wg-crypt-wg-bench`（18.9%），全是内核态 ChaCha20-Poly1305 加解密开销。
- `softirq` 从 `11.8%-14.0%` 升到 `16.6%-24.0%`，对应 MTU 1420 带来的 6 倍包率与 UDP 封解包处理。
- `steal` 从 `4.6%-6.2%` 升到 `12.5%-16.0%`，高 PPS 和高频 vCPU 抢占放大了宿主机 Hypervisor 调度开销。

如果用的是用户态隧道（例如 `tailscaled` 或 `wireguard-go`），还会叠加一层 TUN 设备的内核与用户态拷贝和上下文切换。在 2 核 ARM 机器上同时跑业务进程和跨区流量时，直接走 DRG 省出的内核算力很实在。

## 复测深挖：`rwnd` 限窗、BBR pacing 与 `virtio-net` 逐包 VM Exit

文章发到社区后，有读者指出纯 MTU 封包头开销不过几个百分点，怀疑跨洋 WireGuard 的大幅掉速与拥塞控制有关。我回头翻了全部 105 份原始 `iperf3` 逐秒 JSON，并在 `sj -> tyo` 上补跑了一轮控制变量复测（每 100 ms 采集 `ss -tin`，前后对比 `tc -s qdisc`、`ethtool -S enp0s6`、`vmstat` 与 `/proc/net/snmp`），把此前表格里的三个反常现象全部用硬计数器钉死了：

| 控制变量实验（`sj -> tyo`） | 吞吐 / 形态 | 重传 / 丢包 | `tx_kicks / tx_pkts` | 关键计数器观测 |
|---|---|---|---|---|
| DRG MSS 1448 BBR (`tyo` `rmem=64 MB`) | 稳态 2,005M | **0** | `10,577 / 11,156` (TSO) | `rwnd_limited=50.7%`，`max_rtt=175.5 ms` |
| DRG MSS 1448 BBR (`tyo` `rmem=128 MB`) | 峰值 2,552M | **51,034** | `15,574 / 16,952` (TSO) | `rwnd_limited=10.1%`，`max_rtt=202.4 ms` |
| DRG MSS 8948 BBR vs CUBIC (`-n 500M`) | 1,243M vs 1,351M | **2,857 vs 854** | TSO 64 KB | 同为 202 ms 队列顶，CUBIC 重传少 3.3 倍 |
| UDP 1400B 默认缓冲（慢态 vs 快态） | 305.6M vs 820.5M | 0.06% vs 10.17% | **0.98** vs **0.36** | 快态 `tyo` `UdpRcvbufErrors=13,178` |
| UDP 1400B `-w 4M` (`r2`) | 288M -> 2,692M -> 297M | **0.12%** | **0.36** | `UdpRcvbufErrors=0`，慢态平台依然出现 |
| WG BBR 4 流 10s (`flow_limit=100` / `1000`) | **231M** / **230M** | **0** / **0** | **0.96** / **0.94** | `flows_plimit=0`，`pacing_gain=1.25`，`steal=20%` |
| WG BBR 单流 12s (`flow_limit=1000`) | 275M -> **1,105M** -> 265M | 3,376 | **0.22** | 高速段 `steal=13.9%`，回落后重陷慢态 |
| **WG CUBIC 单流 10s** | 260M -> **1,198M** | **16** | **0.15** | `t=4.0s` 突发冲出慢态，`steal` 降到 `14.5%` |

第一，**P2/P3 单流 0 重传并不是 1500 MTU 更稳，而是接收端 `tcp_rmem` 上限误打误撞挡住了 BBRv1 溢出**。原始数据里，P2 单流在 `sj-tyo`（100 ms）和 `sj-kix`（107 ms）两条不同基础时延链路上，满载 RTT 都恰好停在 `177.6 ms`：因为接收端 `tcp_rmem` 上限 `64 MB` 给小包算出的 `rwnd` 只有约 `44.5 MB`（`44.5 MB × 8 / 2.005 Gbps ≈ 177.6 ms`）。复测中把 `tyo` `rmem` 临时拉到 `128 MB` 后，`rwnd_limited` 立刻从 `50.7%` 跌到 `10.1%`，RTT 冲上 `202.4 ms`，重传从 `0` 暴涨到 `51,034`，和 P1 表现完全一致。

第二，**跨洋 WireGuard 卡在 ~230–370 Mbps 和 1400B UDP 掉到 ~300 Mbps 是同一个硬件层根因：OCI `virtio-net` 的逐包 TX Kick（VM Exit）风暴**。`ethtool -k enp0s6` 显示 OCI 虚拟网卡固定关闭了 `tx-udp-segmentation` 和 `tx-udp_tnl-segmentation`，RX/TX 环只有 256 槽。普通 TCP 靠 64 KB TSO 把约 45 个小包合并成一次 `tx_kick`，500 MB 数据总共只触发 `10,577` 次 VM Exit；而 UDP 和 WireGuard 吃不到 TSO，每个 1400 B 数据报单独进网卡。

当发送端按平稳节奏逐包吐出数据时（BBR 的 `fq` 平滑 pacing，或 `iperf3 -u` 的定速发包），`virtio_net` 几乎每包触发一次 `tx0_kicks`（`tx_kicks / tx_pkts = 0.94-0.98`），单次 VM Exit 加内核开销把宿主机 `steal` 顶到 `~20%`，发包上限卡死在 `21k-28k kicks/s`，折算成 1400 B 包正好是 `230-305 Mbps`。`ss -tin` 清楚显示 `e1a` / `e1b` 中 BBR 的 `pacing_gain` 一直在 `1.25` 尝试往上探，`fq` 的 `flows_plimit` 也是 `0`，说明并不是 BBR 估错带宽或 `fq` 丢包，而是平滑 pacing 恰恰让 `virtio-net` 一直停在「每包一脚」的慢态吸引子里。

换成不做逐包 pacing 的 **CUBIC** 后，前 3.5 秒同样短暂卡在 `260 Mbps`，一旦窗口攒出突发队列触发 virtio 通知合并，`tx_kicks / tx_pkts` 从 `0.96` 骤降到 **`0.15`**（每 6.7 个包才一次 VM Exit），`steal` 跌到 `14.5%`，WireGuard 单流随即飙到 **`1,198 Mbps`**（全程仅 16 次重传）。同样地，UDP 1400B 加上 `-w 4M` 后 `tyo` 端 `UdpRcvbufErrors` 从 `13,178` 清零到 `0`，但只要发包均匀仍会落回 `290 Mbps` 慢态，只有 `iperf3 -b` 落后补发形成密集突发时才把 kick 比压到 `0.32-0.36` 冲出慢态。Jumbo MTU 9000 对 UDP 的真实价值，正是在于用 `14k pps` 彻底待在 `~28k kicks/s` 阈值之下，无需依赖突发合并就能稳跑 1 Gbps。

## 跨三租户 2-Hop 硬件中转

超过三个区域以后，Full Mesh 的对等连接数按 $N(N-1)/2$ 增长，维护起来比较繁琐。OCI DRG v2 原生支持 RPC 之间的 Transit Routing（链式传播上限 4 个 DRG），可以把某个中心区域当成纯硬件 Hub 来转发。

为了在不改动生产 `/16` 路由的前提下验证 2-Hop 中转开销，我在 `kix` 和 `sj` 主网卡上各自临时分配了一个免费的辅助私网 IP（`10.2.0.250` 和 `10.0.0.250`，后者经 `nat-sj-10-3` 自动映射为 `10.3.0.250`），只在 DRG 静态路由表里插入两条 `/32` 路由，把流量强制导向 `sj -> tyo DRG -> kix -> tyo DRG -> sj`（东京不经过任何计算实例），同时后台持续 `ping` 生产 IP `10.2.0.211`（全程 200/200 包 0% 丢包）。

`mtr -a 10.0.0.250 10.2.0.250` 明确走到了东京中转跳：

```text
HOST: sj -> 10.2.0.250 (2-Hop via TYO DRG)
  1.|-- ???                        100.0     5    0.0   0.0   0.0   0.0
  2.|-- 140.91.206.252              0.0%     5  100.1 100.2 100.1 100.2
  3.|-- ???                        100.0     5    0.0   0.0   0.0   0.0
  4.|-- 10.2.0.250                  0.0%     5  108.7 108.4 108.3 108.7
```

具体测得的数据如下：

| 测试项 | 实测结果 | 对照基准 |
|---|---|---|
| 对称 2-Hop RTT (`n=150`) | 平均 **108.99 ms**（P50/P95/P99 均为 109.0 ms，0% 丢包） | `sj-tyo` (`100.22`) + `tyo-kix` (`8.62`) = `108.84 ms`（DRG 硬件转发增耗约 `0.15 ms`） |
| 非对称 2-Hop RTT (`n=100`) | 平均 **108.08 ms**（0% 丢包） | 去程绕东京，回程走 `kix -> sj` 直连（`107.18 ms`） |
| Jumbo MTU 9000 透传 | `ping -M do -s 8972` **30/30（0% 丢包）** | 跨三租户、2 个 RPC 与 NAT on DRG 仍保留 9000 B 帧 |
| TCP 吞吐 (`MSS 8948`) | 单流 **1,990.31 Mbps**（重传 1,293）/ 4 流 **1,969.87 Mbps** | 贴近 2 Gbps 网卡上限 |
| UDP 1 Gbps (`-l 8900`) | **999.91 Mbps** / 抖动 **0.017 ms** / 丢包 **0.078%** | 与直连同级 |

测完后逆序删除 `/32` 路由与两个辅助 IP，导出路由表与变更前逐字段 diff 完全一致。如果后续再接入第四、第五个 PAYG 区域，完全可以直接挂到东京或圣何塞 DRG 上做 Hub-and-Spoke。

## 顺带测了跨区 NLB，以及为什么我没在生产上用它

最近社区讨论最多的是「入口区建一个免费 Flexible NLB + DRG 跨区转发到落地机」，不需要在入口区开计算实例。我顺手在东京账号临时建了一台免费的 Flexible NLB（关闭源 IP 保留 `is_preserve_source=False`），后端直接填圣何塞账号经 NAT on DRG 翻译后的影子 IP `10.3.0.43:5209`，测完随即删除。

先说协议面验证的结果：这种跨租户 + 双端 NAT on DRG 的组合是能通的。后端健康检查 23 秒转 `OK`，在圣何塞抓包可以看到来自东京 NLB 私网地址（`10.0.0.183`）的连接经过东京 `nat-tokyo-10-4` 变成了 `10.4.0.183`，再穿过 RPC 和圣何塞 `nat-sj-10-3` 送到 `10.0.0.43:5209`：

```text
19:15:25.312706 IP 10.4.0.183.3603 > 10.0.0.43.5209: Flags [S], options [mss 1460,sackOK,...]
19:15:25.312758 IP 10.0.0.43.5209 > 10.4.0.183.3603: Flags [S.], options [mss 8960,sackOK,...]
19:15:25.413411 IP 10.4.0.183.3603 > 10.0.0.43.5209: Flags [.], ack 1
```

在晚高峰（19:16–19:26 CST）从本地客户端做 5 轮交替对照（每路径 200 次长连接应用层 `PING` + 15 次 32 MiB 连续下载），经东京 NLB 进 DRG 到圣何塞的长连接 P99 从 `555.41 ms` 降到 `171.72 ms`，抖动从 `27.48 ms` 降到 `6.28 ms`，32 MiB 下载失败次数从 `2/15` 降到 `0/15`。

不过我自己的生产基础设施没有部署 NLB，原因从上面那行 `tcpdump` 里就能看出来：

- 经过 NLB 后 MSS 会被钳回 1460：即使两端 VCN 和 DRG 都是 MTU 9000，NLB 发给后端的 SYN 固定带 `mss 1460`，巨型帧的低重传和高 PPS 优势就用不上了。
- 跨 DRG 按 IP 添加后端必须关闭 `is_preserve_source`，Full NAT 会把真实来源全部改写成 NLB 的私网 IP（`10.4.0.183`），主机级防火墙和观测都拿不到原始源地址。
- Flexible NLB 的定位是给公网客户端提供一个零实例四层入口；自有服务器之间的内网流量直接走 DRG + NAT on DRG + MTU 9000，链路更短，也少一层中间盒。

## Always Free 限额与 Usage API 账单

测试期间顺手摸清了未升级 Always Free 账号（`sg`）与 PAYG 升级号在网络侧的实际差异：

| 配额 / 指标 | PAYG 升级号 (`sj`/`tyo`/`kix`) | Always Free 未升级 (`sg`) |
|---|---:|---:|
| `vcn/vcn-count` | 50 | 2 |
| `vcn/nat-gateway-count` | 1 | 0 |
| `max-nlb-flexible-count` | 10 | 1 |
| `remote-peering-connection-count` | 可用（已 Peer 2 条） | **0（API 返回 `400 LimitExceeded`）** |
| 同规格 A1 (2 OCPU / 12 GB) 实测带宽 | **~2,081 Mbps** | **~50 Mbps**（`sj->sg` 51.8 Mbps，`tyo->sg` 50.0 Mbps） |

在未升级账号上，DRG、NAT Policy 和跨租户 IAM Policy 都能正常创建，但到了 `create_remote_peering_connection` 这一步会直接被 `remote-peering-connection-count` 配额拦下，即便只当接收方也不行。同时，未升级账号的 A1 实例网络带宽被限在 50 Mbps 左右，和升级号的 2 Gbps 相差 40 倍。

至于很多人担心的 DRG 跨区流量计费问题，我直接通过 `oci.usage_api.UsageapiClient` 拉取了四个账号近 30 天（UTC 2026-11-21 至 2026-12-21）按 SKU 汇总的出账记录：

| 租户 | 账户类型 | 区域 | 公网出站 SKU / 用量 | DRG 跨区出站 SKU / 用量 | 网络出站实付 |
|---|---|---|---|---|---:|
| `sj` | PAYG | `us-sanjose-1` (Zone 1) | `B88327` / 120.74 GB | `B88327` / **57.10 GB** | **0.00 CAD** |
| `tyo` | PAYG | `ap-tokyo-1` (Zone 2) | `B93455` / 16.39 GB | `B93455` / **13.04 GB** | **0.00 CAD** |
| `kix` | PAYG | `ap-osaka-1` (Zone 2) | `B93455` / 7.63 GB | `B93455` / **10.35 GB** | **0.00 CAD** |
| `sg` | Always Free | `ap-singapore-2` (Zone 2) | `B93455` / 27.20 GB | `B93455` / 0.00 GB | **0.00** |

从 SKU 明细看，DRG 跨区域出站直接归入对应地理分区的出站传输 SKU（`B88327` `DRG Outbound Data Transfer Zone 1` 和 `B93455` `DRG Outbound Data Transfer Zone 2`）。三个 PAYG 账号累计已出账 80.49 GB 的 DRG 跨区流量，实付全部为 `0.00 CAD`，与每租户每月 10 TB 的免费出站额度共用配额池。由于这里用的是跨租户互联，两端账号的 10 TB 免费额度各自独立计算，不会出现单租户跨区转发把 10 TB 对半消耗的问题。

## 后续

把跨租户 DRG、NAT on DRG 和 2-Hop 中转配齐之后，跨洲节点之间就有了多条零费用的底层 Underlay 路径（直连 DRG、经中心 DRG 中转、以及公网骨干）。静态路由只能固定走其中一条；当某个方向出现单向抖动或拥塞时，如何在不依赖外部时钟同步（PTP/NTP）、也不引入中心控制器的情况下，把去程和回程分别动态切到最优路径，我在同站的另一篇文章里用 Rust + Linux 内核 SRv6 做了专门的实现和实测：[《内核 SRv6 加密中继与零时钟同步单向选路：veer 对比 EtherGuard-VPN 原版与 KexiChan Fork 实测》](/blog/posts/veer-vs-etherguard-benchmark/)，代码仓库在 [WilliamLi0623/veer](https://github.com/WilliamLi0623/veer)。
