# 网络配置 /etc/config/network

另请参阅：

- [IPv4 配置](https://openwrt.org/docs/guide-user/network/ipv4/configuration)
- [IPv6 配置](https://openwrt.org/docs/guide-user/network/ipv6/configuration)
- [静态路由](https://openwrt.org/docs/guide-user/network/routing/routes_configuration)
- [WAN 接口协议](https://openwrt.org/docs/guide-user/network/wan/wan_interface_protocols)
- [网络脚本](https://openwrt.org/docs/guide-developer/network-scripting#examples)
- [DHCP 客户端脚本](https://openwrt.org/docs/guide-user/network/protocol.dhcp)

## 概述

一台典型的家庭网关，如果同时启用了上网（纯 IPv4+IPv6，不使用 PPP 或隧道）、ISP 单独 VLAN 上的 IPTV（或 VoIP）、主 LAN，以及第二个供访客（或 IoT）使用的专用有线 VLAN 与无线 SSID，其 OpenWrt 网络配置栈大致如下：

- **Firewall**：区域之间的流量规则。示例：Forwarding Rules、Traffic Rules、Custom Rules
- **Firewall / Interfaces**：网络区域（zone）配置。示例：`wan` / `iptv` / `lan` / `guests`
- **Interfaces -> Interfaces**：IP 配置。示例：`wan` / `wan6` / `iptv` / `lan` / `guests`
- **Interfaces -> Devices**：为各子 SSID 提供的有线 VLAN 与无线虚拟 AP。示例：`-` / `wan.2` / `-` / `br-guests`（`br-lan.42` + `wl0_1` + `wl1_1`）
- **Interfaces -> Devices**：桥接设备（即软件交换机）。示例：`-` / `-` / `br-lan`（`lan1`/`lan2`/`lan3`/`lan4` + `wl0` + `wl1`）
- **Interfaces -> Devices**：网络设备（即网卡，或映射出来的 DSA 交换机端口）。示例：`wan` / `lan1`、`lan2`、`lan3`、`lan4` / `wl0` / `wl1`
- **Interfaces -> Devices**：交换机设备（即硬件交换机）。示例：`-` / `eth0` / `-`
- **Wireless**：无线射频（即 2.4GHz、5GHz……）。示例：`-` / `radio0` / `radio1`
- **（无 LuCI 菜单）**：机身上的网口标签与射频标签。示例：`WAN` / `LAN 1` / `LAN 2` / `LAN 3` / `LAN 4`
- **（无 LuCI 菜单）**：设备背面常见标签，或对外广播的无线网络名称。示例："Internet" / "1" / "2" / "3" / "4" / "Home Wi-Fi 2.4GHz" + "Guests Wi-Fi 2.4GHz" / "Home Wi-Fi 5GHz" + "Guests Wi-Fi 5GHz"

不同设备在功能或编号方式上可能略有差异。路由器的最小网络配置通常至少包含两个*接口*（`lan` 与 `wan`）及其关联的*设备*（`br-lan` 与 `eth0`），如果适用还包括一个 `switch` 段。

注意 WAN 与 LAN 这两个标签在不同语境下含义可能不同。

## 配置管理

核心网络配置由 UCI 的 **network** 子系统处理，保存在文件 `/etc/config/network` 中。该 UCI 子系统负责定义*交换机 VLAN*、*接口配置*与*网络路由*。修改网络配置后，需要重载或重启 `network` 服务才能生效。

`network` 服务分别通过 [netifid](https://openwrt.org/docs/guide-developer/netifid) 与 [wifi](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/wifi) 管理有线与无线网络。

单个接口可以用 `ifup 名称` 启动、用 `ifdown 名称` 关闭，其中*名称*对应相应 `config interface` 段的*逻辑接口名*。请记住，`ifup` 通常足以重载某个接口，因为它内部已包含 `ifdown`。

注意无线接口由外部机制管理，`ifup` 可能破坏它与现有网桥的关联。这种情况下需要在 `ifup` 之后执行 `wifi up`，以重新建立网桥连接。

```bash
# Soft network reload
service network reload

# Hard network restart
service network restart

# Reconnect interface
ifdown wan6
ifup wan6

# Wireless reload
wifi down
wifi up

# List interfaces
ubus list network.interface.*

# Status information
ifstatus wan6
```

## 配置示例

下面是一台使用 [DSA](https://openwrt.org/docs/guide-user/network/dsa/dsa-mini-tutorial) 的设备（例如 GL-MT6000）上、采用默认设置的 network UCI 子系统示例。
注意，OpenWrt 25.12 中默认使用 [无类别域间路由（CIDR）](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) 表示法：

```bash
config interface 'loopback'
        option device 'lo'
        option proto 'static'
        list ipaddr '127.0.0.1/8'

config globals 'globals'
        option dhcp_default_duid '0004redacted'
        option ula_prefix 'fd9f:acbd:1234::/48'
        option packet_steering '2'

config device
        option name 'br-lan'
        option type 'bridge'
        list ports 'lan1'
        list ports 'lan2'
        list ports 'lan3'
        list ports 'lan4'
        list ports 'lan5'

config interface 'lan'
        option device 'br-lan'
        option proto 'static'
        list ipaddr '192.168.1.1/24'
        option ip6assign '60'

config interface 'wan'
        option device 'eth1'
        option proto 'dhcp'

config interface 'wan6'
        option device 'eth1'
        option proto 'dhcpv6'
```

下面是一台使用 [swconfig](https://openwrt.org/docs/techref/swconfig) 的设备（例如 TL-WR1043ND）上、采用默认设置的 network UCI 子系统示例。
注意，在 OpenWrt 25.12 之前，这份配置把 ipaddr 与 netmask 分写在两行：

```bash
config interface 'loopback'
	option device 'lo'
	option proto 'static'
	option ipaddr '127.0.0.1'
	option netmask '255.0.0.0'

config globals 'globals'
	option ula_prefix 'fd27:70fa:5c1d::/48'

config device 'lan_br'
	option name 'br-lan'
	option type 'bridge'
	list ports 'eth0.1'

config interface 'lan'
	option device 'br-lan'
	option proto 'static'
	option netmask '255.255.255.0'
	option ip6assign '60'
	option ipaddr '192.168.1.1'

config interface 'wan'
	option device 'eth0.2'
	option proto 'dhcp'

config interface 'wan6'
	option device 'eth0.2'
	option proto 'dhcpv6'

config switch
	option name 'switch0'
	option reset '1'
	option enable_vlan '1'

config switch_vlan
	option device 'switch0'
	option vlan '1'
	option ports '1 2 3 4 5t'

config switch_vlan
	option device 'switch0'
	option vlan '2'
	option ports '0 5t'
```

## “globals” 小节

`globals` 小节包含与具体接口无关、从整体上影响网络配置的选项。

```bash
config globals 'globals'
	option ula_prefix 'fd27:70fa:5c1d::/48'
```

| 名称                | 类型               | 必填 | 默认值                | 说明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------- | ------------------ | ---- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ula_prefix`        | IPv6 前缀或 `auto` | 否   | _(无)_                | 本设备使用的 IPv6 [ULA](https://en.wikipedia.org/wiki/Unique_local_address) 前缀：`auto` 表示自动生成一个新的 ULA 前缀                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `packet_steering`   | 数字               | 否   | 0                     | 使用所有 CPU 处理数据包流量。`0` 禁用，`1` 启用，`2` 对所有 CPU 启用                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `dhcp_default_duid` | 十六进制字符串     | 否   | _DUID-UUID_（type 4） | 本系统的默认 DUID，在充当 DHCPv4/DHCPv6 服务器或客户端时使用。首次启动时随机生成。某些不合规的 ISP 可能不接受 [type 4 DUID](https://datatracker.ietf.org/doc/html/rfc6355)，此时可以删除该值，系统会退回使用 [type 3 DUID](https://datatracker.ietf.org/doc/html/rfc8415#section-11.4)（基于 MAC 地址）。你也可以在 [DHCPv4](https://openwrt.org/docs/guide-user/network/ipv4/configuration#protocol_dhcp) 与 [DHCPv6](https://openwrt.org/docs/guide-user/network/ipv6/configuration#protocol_dhcpv6) 中按接口覆盖客户端标识符 `clientid`。从 25.12.6 起，可以用 [DHCPv4](https://openwrt.org/docs/guide-user/network/ipv4/configuration#protocol_dhcp) 与 [DHCPv6](https://openwrt.org/docs/guide-user/network/ipv6/configuration#protocol_dhcpv6) 中的 `sendclientid` 选项选择其行为；如果 ISP 有要求，也可以完全省略 DHCPv4 的 ID。如果该值为空，可运行 `sh /rom/etc/uci-defaults/14_network-generate-duid` 生成新的 type 4 DUID。[更多信息](https://github.com/openwrt/openwrt/commit/7dee632beedbee923c0f993d8e332a8bb3677cc8) |
| `tcp_l3mdev`        | 布尔值             | 否   | 0                     | 切换 net.ipv4.tcp_l3mdev_accept 标志（用于 VRF）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `udp_l3mdev`        | 布尔值             | 否   | 0                     | 切换 net.ipv4.udp_l3mdev_accept 标志（用于 VRF）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `netifd_loglevel`   | 数字               | 否   | 2                     | 配置 netifd 的日志级别                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

## “device” 小节

当 L2 与 L3 是同一个设备（即 MAC 与 IP 位于同一物理接口）时，`device` 小节是可选的。

```bash
config device 'lan_br'
	option name 'br-lan'
	option type 'bridge'
	list ports 'eth0.1'
```

另一个示例：为 eth2 接口**启用流控**：

```
config device
        option name 'eth2'
        option rxpause '1'
        option txpause '1'
```

| 名称      | 类型   | 必填  | 默认值 | 说明                                                                                                                                                                                                 |
| --------- | ------ | ----- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`    | 字符串 | 是    | _(无)_ | L3 设备名。<br>需要与对应 `interface` 小节的 `device` 选项一致                                                                                                                                       |
| `macaddr` | 字符串 | 否    | _(无)_ | 覆盖该设备默认 MAC 地址的 MAC 地址，例如 `62:11:22:aa:bb:cc`                                                                                                                                         |
| `type`    | 字符串 | 否    | _(无)_ | 若设为 `bridge`，则使用 `ports` 中列出的 L2 设备，以及通过[无线配置](https://openwrt.org/docs/guide-user/network/wifi/basic#wi-fi_interfaces)的 `network` 选项指派的无线接口，创建名为 `name` 的网桥 |
| `ifname`  | 字符串 | 否(*) | _(无)_ | 使用 `macvlan` 设备类型时所需的基础 L2 设备。如有需要请安装 [kmod-macvlan](https://openwrt.org/packages/pkgdata/kmod-macvlan) 软件包。                                                               |
| `ports`   | 列表   | 否    | _(无)_ | L2 设备名列表。                                                                                                                                                                                      |
| `rxpause` | 字符串 | 否    | _(无)_ | 控制接收（RX）方向的流控。设为 `1` 会启用 RX 暂停帧，使接口在收到过多数据时通知发送方暂停发送。                                                                                                      |
| `txpause` | 字符串 | 否    | _(无)_ | 控制发送（TX）方向的流控。设为 `1` 会启用 TX 暂停帧，使接口在接收方表示过载时暂时停止发送数据。                                                                                                      |
| `autoneg` | 字符串 | 否    | _(无)_ | 设为 `1` 时启用自动协商，由接口与对端设备自动协商最佳链路参数（如速率、双工模式）。                                                                                                                  |
| `speed`   | 字符串 | 否    | _(无)_ | 配置该设备的速率。                                                                                                                                                                                   |
| `duplex`  | 字符串 | 否    | _(无)_ | 设为 `1` 为全双工，设为 `0` 为半双工。                                                                                                                                                               |
| `table`   | 字符串 | 否    | 10     | 当 `type` 设为 `vrf` 时，在此设置路由表名称或编号                                                                                                                                                    |

_待办：把与网桥和二层相关的全部内容整理到此处。_

## “interface” 小节

`interface` 类型的小节用于声明逻辑网络，它们充当 IP 地址设置、[别名](https://openwrt.org/docs/guide-user/network/network_interface_alias)、[路由](https://openwrt.org/docs/guide-user/network/routing/routes_configuration)、物理接口名以及[防火墙规则](https://openwrt.org/docs/guide-user/firewall/start)的容器——在 OpenWrt 的配置理念中处于核心地位。

最小的接口声明由以下几行组成：

```bash
config 'interface' 'wan'
	option 'proto' 'dhcp'
	option 'device' 'eth0.2'
```

- `wan` 是唯一的*逻辑接口名*
- `dhcp` 指定*接口协议*，本例中为 DHCP
- `eth0.2` 是与本小节关联的*物理接口*

> **重要提示**
>
> Linux 内核把*物理接口名*的长度限制在最多 14 个可用字符以内，这一长度已包含某些协议自动添加的前缀（例如 `6in4`、`pppoa-`、`pppoe-`、`gre4t-`），或网桥的 `br-` 前缀。
>
> 因此，视协议类型不同，*逻辑接口名*可能只能有 8 个字符。例如 `abcde6789` 对于使用 dhcp 的普通接口是合法名称，但在 pppoe 接口上就不行——最终名称会是 `pppoe-abcde6789`，超过 14 个字符。
>
> 如果使用 .VLAN 表示法，可能还要再占 5 个字符，对于 GRE 之类的协议，这意味着「父」接口名只能有 3 个字符。`abcd.NNNN` => `gre4t-abc.NNNN`，正好 14 个字符。
>
> 使用过长的名称会导致静默错误：接口创建或修改不会成功。使用 br- 以及不同长度 .VLAN 表示法时出现这种静默错误的示例，可参见[论坛帖子](https://forum.openwrt.org/t/network-interface-warning-has-a-issue/182420/14)。

*接口协议*可以是以下之一：

| 协议                | 说明                                                                                                                               | 程序                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `static`            | 使用固定地址与掩码的静态配置                                                                                                       | `ip`/`ifconfig`                    |
| `dhcp`              | 地址与掩码由 DHCP 分配                                                                                                             | `udhcpc`（Busybox）                |
| `dhcpv6`            | 地址与掩码由 DHCPv6 分配                                                                                                           | `odhcpc6c`                         |
| `ppp`               | PPP 协议——拨号调制解调器连接                                                                                                       | `pppd`                             |
| `pppoe`             | PPP over Ethernet——DSL 宽带连接                                                                                                    | `pppd` + `plugin rp-pppoe.so`      |
| `pppoa`             | PPP over ATM——使用内置调制解调器的 DSL 连接                                                                                        | `pppd` + plugin ...                |
| `3g`                | 使用 AT 风格 3G 调制解调器的 CDMA、UMTS 或 GPRS 连接                                                                               | `comgt`                            |
| `qmi`               | 使用 QMI 协议的 USB 调制解调器                                                                                                     | `uqmi`                             |
| `ncm`               | 使用 NCM 协议的 USB 调制解调器                                                                                                     | `comgt-ncm` + ?                    |
| `wwan`              | 可自动识别协议的 USB 调制解调器                                                                                                    | `wwan`                             |
| `hnet`              | 自管理家庭网络（HNCP）                                                                                                             | `hnet-full`                        |
| `pptp`              | 通过 PPtP VPN 连接                                                                                                                 | ?                                  |
| `6in4`              | 用于 HE.net 等隧道代理的 IPv6-in-IPv4 隧道                                                                                         | ?                                  |
| `aiccu`             | 任意协议套任意协议的隧道                                                                                                           | `aiccu`                            |
| `6to4`              | 无状态的 IPv6 over IPv4 传输                                                                                                       | ?                                  |
| `6rd`               | IPv6 快速部署                                                                                                                      | `6rd`                              |
| `dslite`            | 双栈精简（Dual-Stack Lite）                                                                                                        | `ds-lite`                          |
| `l2tp`              | L2TP 伪线隧道上的 PPP                                                                                                              | `xl2tpd`                           |
| `relay`             | relayd 伪网桥                                                                                                                      | `relayd`                           |
| `gre`、`gretap`     | IPv4 上的 GRE                                                                                                                      | `gre` + `kmod-gre`                 |
| `grev6`、`grev6tap` | IPv6 上的 GRE                                                                                                                      | `gre` + `kmod-gre6`                |
| `vti`               | IPv4 上的 VTI                                                                                                                      | `vti` + `kmod-ip_vti`              |
| `vtiv6`             | IPv6 上的 VTI                                                                                                                      | `vti` + `kmod-ip6_vti`             |
| `vxlan`             | 用于二层虚拟化的 VXLAN 协议，更多信息与配置示例见[此处](https://openwrt.org/docs/guide-user/network/tunneling_interface_protocols) | `vxlan` + `kmod-vxlan` + `ip-full` |
| `none`              | 未指定协议，因此接口的其他所有设置都会被忽略（相当于禁用该配置）                                                                   | -                                  |

根据所用的*接口协议*，完整的接口声明可能还需要若干其他选项。各协议对应的选项列在下面。如果使用了相应协议，那么「必填」列中标为「是」的选项**必须**在接口小节中定义；标为「否」的选项**可以**定义，也可以省略。

**注意：** 如果接口小节没有定义协议（连 `none` 都没有写），其他设置将被完全忽略。结果是：如果该接口小节提到了某个物理网络接口（例如 eth0），那么即使插着网线，它也会处于 down 状态（而 proto 为 'none' 时接口是 up 的）。

### 通用选项

适用于所有协议类型的通用选项。

| 名称         | 类型   | 必填  | 默认值                           | 说明                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------ | ------ | ----- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `device`     | 字符串 | 是(*) | _(无)_                           | L3 设备名，例如 `eth0.1`、`eth2`、`tun0`、`br-lan` 等。<br>需要与对应 `device` 小节的 `name` 选项一致。<br>**注意：** 不要在此指定无线接口，因为其名称与行为可能动态且不可预测；应通过[无线配置](https://openwrt.org/docs/guide-user/network/wifi/basic#wi-fi_interfaces)中的 `network` 选项把无线接口指派给网桥。<br>如果只有无线接口引用该网络，或协议为 `pptp`、`pppoa`、`6in4` 等，该选项可以为空或省略。 |
| `mtu`        | 数字   | 否    | _(无)_                           | 覆盖该接口的默认 MTU                                                                                                                                                                                                                                                                                                                                                                                          |
| `auto`       | 布尔值 | 否    | proto 为 `none` 时 `0`，否则 `1` | 指定是否在开机时启用该接口                                                                                                                                                                                                                                                                                                                                                                                    |
| `ipv6`       | 布尔值 | 否    | `1`                              | 指定该接口是启用（1）还是禁用（0）IPv6（仅 Barrier Breaker 及以后版本）                                                                                                                                                                                                                                                                                                                                       |
| `force_link` | 布尔值 | 否    | 协议为 `static` 时 `1`，否则 `0` | 指定是无论链路是否活跃都为接口分配 IP 地址、路由以及可选的网关（'1'），还是仅在链路活跃之后才分配（'0'）；设为 '1' 时，载波检测事件不会触发 hotplug 处理程序                                                                                                                                                                                                                                                  |
| `disabled`   | 布尔值 | 否    | `0`                              | 启用或禁用该接口小节                                                                                                                                                                                                                                                                                                                                                                                          |
| `ip4table`   | 字符串 | 否    | _(无)_                           | 该接口路由所使用的 IPv4 路由表，参见：`ip rule show; ip route show table <ip4table>`                                                                                                                                                                                                                                                                                                                          |
| `ip6table`   | 字符串 | 否    | _(无)_                           | 该接口路由所使用的 IPv6 路由表，参见：`ip -6 rule show; ip -6 route show table <ip6table>`                                                                                                                                                                                                                                                                                                                    |

### 网桥选项

**注意：** 所有网桥设置都是可选的。

| 名称                      | 类型   | 默认值                        | 范围                      | 说明                                                                                                                                                                                                                                               |
| ------------------------- | ------ | ----------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bridge_empty`            | 布尔值 | `0`                           | `0`、`1`                  | 允许创建空网桥                                                                                                                                                                                                                                     |
| `vlan_filtering`          | 布尔值 | `0`                           | `0`、`1`                  | 启用 **VLAN** 感知的网桥模式                                                                                                                                                                                                                       |
| `igmp_snooping`           | 布尔值 | `0`                           | `0`、`1`                  | 在网桥上启用 **IGMP** snooping，这是一项优化，只把组播流量发送到存在组播客户端或路由器的端口                                                                                                                                                       |
| `multicast_querier`       | 布尔值 | （跟随 `igmp_snooping` 设置） | `0`、`1`                  | **IGMP** 把网桥设为组播查询器（querier），使组播组与端口的映射保持最新。每个子网只选举一个查询器                                                                                                                                                   |
| `query_interval`          | 数字   | `12500`                       | -                         | **IGMP** 查询器两次通用查询之间的间隔，单位为 1/100 秒（因此默认值为 125 秒）                                                                                                                                                                      |
| `query_response_interval` | 数字   | `1000`                        | （小于 `query_interval`） | **IGMP** 发送查询响应的最长等待时间，单位为 1/100 秒（调大该值可使 IGMP 流量不那么突发）                                                                                                                                                           |
| `last_member_interval`    | 数字   | `100`                         | -                         | **IGMP** 收到「离开组」消息后等待查询响应的最长时间，单位为 1/100 秒（即离开延迟）                                                                                                                                                                 |
| `hash_max`                | 数字   | `512`                         | -                         | **IGMP** 内核组播哈希表的大小（调大以避免冲突导致 snooping 失效）                                                                                                                                                                                  |
| `robustness`              | 数字   | `2`                           | -                         | **IGMP** 设置启动查询次数与最后成员次数。还会与 `query_interval`、`query_response_interval` 结合，计算出组成员关系间隔与「其他查询器」超时（后两者必须同时设置）                                                                                   |
| `stp`                     | 布尔值 | `0`                           | `0`、`1`                  | 启用生成树协议（**STP**），用于防止网络环路（以及由此产生的广播风暴）                                                                                                                                                                              |
| `forward_delay`           | 数字   | `2` ⚠️                        | `2` - `30`                | **STP** 端口状态从 Listening -> Learning -> Forwarding 转换之间的延迟秒数（即端口启用时会被阻塞 2 倍该值的时间）。⚠️ **注意** 默认值 `2` 低于 802.1D 标准要求的 `4`，符合标准的交换机会忽略 STP。若要与非 OpenWrt 交换机协同工作，请至少设为 `4`！ |
| `hello_time`              | 数字   | `2`                           | `1` - `10`                | **STP** STP 报文的发送间隔（秒）                                                                                                                                                                                                                   |
| `priority`                | 数字   | `32767`                       | `0` - `65535`             | **STP** 网桥优先级。优先级数值最低的网桥成为生成树的根；多数交换机默认值为 `32768`                                                                                                                                                                 |
| `ageing_time`             | 数字   | `300`                         | `10` - `1000000`          | **STP** 过滤数据库中动态 MAC 条目的老化时间（秒）                                                                                                                                                                                                  |
| `max_age`                 | 数字   | `20`                          | `6` - `40`                | **STP** 当前根网桥消失超过这么多秒后，尝试成为根网桥（影响识别失效网桥的速度）                                                                                                                                                                     |

## 交换机配置（DSA / bridge-vlan）

> **说明**
>
> 仅适用于 OpenWrt 21.02 及以后版本，且仅适用于已切换到 DSA 驱动的目标设备。

参见 [DSA 网络](https://openwrt.org/docs/guide-user/network/dsa/start)。

## 交换机配置（旧版 swconfig）

> **说明**
>
> 本节适用于 OpenWrt 21.02 之前的所有版本，以及该版本之后仍使用非 DSA 的目标设备。
>
> 从 OpenWrt 21.02 起，swconfig 正逐步淘汰，由 DSA 取代。

对许多用户而言，默认的交换机配置已经够用。如果用户需要以不同方式配置交换机，可以通过 LuCI、UCI 或直接编辑 `/etc/config/network` 来实现不同的配置。在重新配置交换机之前，先弄清默认配置很重要。例如，有些设备只有一个连接到交换机的接口，另一些则有两个或更多。

另请参阅：

- [swconfig](https://openwrt.org/docs/techref/swconfig)
- [VLAN](https://openwrt.org/docs/guide-user/network/vlan/switch_configuration)
- [交换机文档](https://openwrt.org/docs/guide-user/network/vlan/switch)（内容较旧，但确实讨论了单接口配置）

可以用以下命令获取交换机的标识符：

```bash
# swconfig list
Found: switch0 - ag71xx-mdio.0
```

知道标识符后，就可以查看配置：

```bash
# swconfig dev switch0 show
Global attributes:
	enable_vlan: 1
	enable_mirror_rx: 0
	enable_mirror_tx: 0
	mirror_monitor_port: 0
	mirror_source_port: 0
	arl_age_time: 300
	arl_table: address resolution table
[...]
```

与交换机相关的配置段共有三类：`switch`、`switch_vlan` 和 `switch_port`。

并非所有选项在所有硬件上都可用。可以用 `swconfig dev <dev> help` 查看一些限制。修改之后，检查 `swconfig` 的输出，判断配置是否已被交换机硬件接受。注意这份选项列表可能并不完整。

### “switch” 小节

| 选项名                | 类型   | 必填 | 默认值 | 作用                                                               | 备注                                                            |
| --------------------- | ------ | ---- | ------ | ------------------------------------------------------------------ | --------------------------------------------------------------- |
| `name`                | 字符串 | 是   | (无)   | 指定要配置哪个交换机                                               |                                                                 |
| `reset`               | 布尔值 |      | 1      |                                                                    |                                                                 |
| `enable_vlan`         | 布尔值 |      | 1      |                                                                    | 默认值可能因硬件而异                                            |
| `enable_mirror_rx`    | 布尔值 | 否   | 0      | 把从 `mirror_source_port` 收到的数据包镜像到 `mirror_monitor_port` |                                                                 |
| `enable_mirror_tx`    | 布尔值 | 否   | 0      | 把从 `mirror_source_port` 发出的数据包镜像到 `mirror_monitor_port` |                                                                 |
| `mirror_monitor_port` | 整数   | 否   | 0      | 数据包被镜像到的目标交换机端口                                     |                                                                 |
| `mirror_source_port`  | 整数   | 否   | 0      | 数据包被镜像的源交换机端口                                         |                                                                 |
| `arl_age_time`        | 整数   | 否   | 300    | 调整地址解析（MAC）表的老化时间（秒）                              | 默认值可能因硬件而异                                            |
| `igmp_snooping`       | 布尔值 | 否   | 0      | 启用 IGMP snooping                                                 | 能否设置尚未确认。与接口级或端口级 IGMP snooping 如何交互未知。 |
| `igmp_v3`             | 布尔值 | 否   | 0      |                                                                    | 能否设置尚未确认。与接口级或端口级 IGMP snooping 如何交互未知。 |

### “switch_vlan” 小节

| 选项名        | 类型   | 必填 | 默认值 | 作用                                                                                                                        | 备注                                                                                                                                                              |
| ------------- | ------ | ---- | ------ | --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `description` | 字符串 | 否   | (无)   | VLAN 配置的可读描述                                                                                                         |                                                                                                                                                                   |
| `device`      | 字符串 | 是   | (无)   | 指定要配置哪个交换机                                                                                                        |                                                                                                                                                                   |
| `vlan`        | 整数   | 是   | (无)   | 要配置的 vlan「表索引」                                                                                                     | 可能限制为 127 或其他数值。限制见 `swconfig dev <dev> help` 的输出。会为 VLAN 标签与 PVID 设定默认值。                                                            |
| `vid`         | 整数   | 否   | `vlan` | 要使用的 VLAN 标签号                                                                                                        | 限制见 `swconfig dev <dev> help` 的输出。VLAN 0 与 4095 常被视为「特殊用途」。                                                                                    |
| `ports`       | 字符串 | 是   | (无)   | 以空格分隔的端口索引字符串，表示应关联到该 VLAN 的端口。给端口加上后缀 `t` 表示出方向的数据包应打标签，例如 **`0 1 3t 5t`** | 后缀 `*` 与 `u` 在 [docs:guide-user:network:switch](https://openwrt.org/docs/guide-user/network/vlan/switch) 中提到过，涉及较早版本语境下的某些 Broadcom 交换机。 |

### “switch_port” 小节

| 选项名          | 类型   | 必填 | 默认值 | 作用                                              | 备注                                                                                                                                                                                             |
| --------------- | ------ | ---- | ------ | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `device`        | 字符串 | 是   | (无)   | 指定要配置哪个交换机                              |                                                                                                                                                                                                  |
| `port`          | 整数   | 是   | (无)   | 要配置的端口索引                                  |                                                                                                                                                                                                  |
| `pvid`          | 整数   | 否   | †      | 端口 PVID；为无标签的入向数据包分配的 VLAN 标签†† | †通常默认为与该端口关联的某个 VLAN 标签。当一个端口上有多个 VLAN 时，其中的逻辑尚不清楚。可能出现 '0'。某些取值会被拒绝，具体限制逻辑不明。††*可能*指 VLAN「索引」而非 VLAN 标签本身（未确认）。 |
| `enable_eee`    | 布尔值 | 否   | 0      | 启用「节能」特性                                  |                                                                                                                                                                                                  |
| `igmp_snooping` | 布尔值 | 否   | 0      | 启用 IGMP snooping                                | 能否设置尚未确认。与接口级或交换机级 IGMP snooping 如何交互未知。                                                                                                                                |
| `igmp_v3`       | 布尔值 | 否   | 0      |                                                   | 能否设置尚未确认。与接口级或交换机级 IGMP snooping 如何交互未知。                                                                                                                                |
