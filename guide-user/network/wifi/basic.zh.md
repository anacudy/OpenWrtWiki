# Wi-Fi /etc/config/wireless
无线配置由 UCI 管理，文件位于 `/etc/config/wireless`。请注意，如果设备带有以太网口，无线默认是**关闭**的；通过 LuCI -> Network -> Wireless 所做的修改同样会写入这个文件。

另请参阅：[如何启用 Wi-Fi？](https://openwrt.org/faq/how_do_i_enable_wifi)

## 配置小节
典型的无线配置文件至少包含这样一对小节：

- *wifi-device* —— 指定该射频的通用属性，如信道、驱动类型与发射功率（txpower）
- *wifi-iface* —— 在 *wifi-device* 之上定义一个无线网络

## Wi-Fi 设备
*wifi-device* 指系统中实际存在的物理射频设备。
该小节中的选项描述的是这个射频设备上所有无线接口共有的属性，例如信道或天线选择。

最小的 *wifi-device* 声明如下例所示。
注意，不同芯片组类型或驱动的标识符与选项可能有所不同。

```bash
config	wifi-device	'wl0'
	option	type	'broadcom'
	option	channel	'6'
```

- *wl0* 是无线适配器的 *内部标识符*
- *broadcom* 指定 *芯片组/驱动类型*
- *6* 是设备工作所在的 [无线信道](https://en.wikipedia.org/wiki/List_of_WLAN_channels)

设备小节可用的选项列在下表中。
注意，并非所有选项都适用于所有芯片组/驱动类型，详情请参考各条备注。

### 通用选项

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *type* | 字符串 | 是 | *(自动探测)* | *type* 在首次启动时由初始射频设备探测确定——通常不需要修改。brcm47xx 平台使用 *broadcom*，其他所有平台使用 *mac80211* |
| *phy* | 字符串 | 否/是 | *(自动探测)* | 指定与本小节关联的射频 phy。若出现该选项，通常是自动探测得到的，不应修改。 |
| *radio* | 字符串 | 否/是 | *(自动探测)* | 对在单个物理 wiphy 上支持多频段工作的芯片组，指定与本小节关联的 radio。若出现该选项，通常是自动探测得到的，不应修改。 |
| *macaddr* | MAC 地址 | 是/否 | *(自动探测)* | 指定与本小节关联的射频适配器；它*不*用于修改设备 MAC，而是用于识别底层接口。 |
| *disabled* | 布尔值 | 否 | *0* | 设为 *1* 时禁用射频适配器。删除该选项或设为 *0* 则启用适配器 |
| *channel* | 整数或 "auto" | 是 | *auto* | 指定无线信道。"auto" 表示默认取可用的最低信道，或在硬件/驱动支持时[使用 ACS 算法](https://forum.openwrt.org/t/wi-fi-channel-auto-selection/47776/8)。 |
| *channels* | 列表 | 否 | *(取决于监管域)* | 当 channel 处于 "auto" 模式时，限定可用的具体信道。该选项让 hostapd 在需要自动选信道时，从给定的信道中挑选一个。信道可以用连字符（'-'）给出范围，也可以用空格分隔多个具体信道。 |
| *hwmode* | 字符串 | 否 | *(驱动默认值)* | 指定硬件模式，可选值：*11b* 表示 2.4 GHz（仅用于传统 802.11b），*11g* 表示 2.4 GHz（用于 802.11b、802.11g 与 802.11n），*11a* 表示 5 GHz（用于 802.11a、802.11n 与 802.11ac）。注意 11ng、11na、11n、11ac 都是无效取值，这个设置基本可视为控制频段。（自 21.02.2 起**已弃用**，由 *band* 取代） |
| *band* | 字符串 | 否 | *(驱动默认值)* | 指定频段，可选值：*2g* 表示 2.4 GHz，*5g* 表示 5 GHz，*6g* 表示 6 GHz，*60g* 表示 60 GHz。（自 21.02.2 起**新增**，取代 *hwmode*） |
| *htmode* | 字符串 | 否 | *(驱动默认值)* | 指定高吞吐模式，用于控制 802.11n（HT）、802.11ac（VHT）与 802.11ax（HE）。这些模式使用的信道宽度取决于此配置。详见[这一节](#htmodewi-fi-channel-width)。可选值：*HT20*、*HT40-*、*HT40+*、*HT40*，或 *VHT20*、*VHT40*、*VHT80*、*VHT160*，*NOHT* 禁用 11n 与 11ac，以及 HE20、HE40、HE80、HE160 |
| *chanbw* | 整数 | 否 | 20 | 以 MHz 为单位指定窄信道宽度，可选值：*5*、*10*、*20* |
| *ht_capab* | 字符串 | 否 | *(驱动默认值)* | 指定射频可用的能力集。其取值是自动探测的。可选参数见[此处](http://w1.fi/cgit/hostap/tree/hostapd/hostapd.conf)（请用其中的 "refs" 链接核对路由器上安装的 hostapd 版本） |
| *txpower* | 整数 | 否 | *(驱动默认值)* | 以 dBm 为单位指定期望的*最大发射功率*。实际使用的发射功率取决于监管要求。 |
| *diversity* | 布尔值 | 否 | *1* | 启用或禁用由驱动自动选择天线 |
| *rxantenna* | 整数 | 否 | *(驱动默认值)* | 指定*接收天线*，取值可能与驱动相关，通常是 *1* 表示第一天线、*2* 表示第二天线。指定 *0* 表示在支持时由驱动自动选择。若已启用 diversity，该选项无效 |
| *txantenna* | 整数 | 否 | *(驱动默认值)* | 指定*发射天线*，取值与 *rxantenna* 相同 |
| *country* | 视情况而定 | 否 | *(驱动默认值)* | 指定国家代码，会影响可用信道与发射功率。对 *mac80211* 与 *broadcom* 类型，使用两位 ISO 国家代码（例如 *JP* 或 *DE*）。*madwifi* 驱动则要求数字代码。 |
| *country_ie* | 布尔值 | 否 | 设置了 *country* 时为 1，否则为 0 | 在 beacon 与 probe response 帧中启用 IEEE 802.11d 国家信息元素（IE）通告。该 IE 包含国家代码与信道/功率表。需要同时设置 *country*。 |
| *distance* | 字符串 | 否 | *(驱动默认值)* | AP 与最远客户端之间的距离，单位为米。 |
| *beacon_int* | 整数 | 否 | *100（hostapd 默认值）* | 设置 beacon 间隔，即 beacon 帧之间的时间间隔，单位为 1.024 ms。hostapd 允许将其设为 15 到 65535。该选项对 *sta* 类型的 wifi-iface 无效 |
| *legacy_rates* | 布尔值 | 否 | *19.07 为 1，21.02 为 0* | 0 = 禁用传统 802.11b 数据速率，1 = 允许传统 802.11b 数据速率。老旧设备或行为不佳的设备可能需要传统 802.11b 速率才能互通。使用这些速率时，空口时间效率可能明显下降。建议尽可能不允许 802.11b 速率。basic_rate 与 supported_rates 选项会覆盖此选项。 |
| *require_mode* | 字符串 | 否 | *none* | 设置客户端接入所需的最低能力等级。该选项会覆盖 legacy_rates 并将其置为 0，以禁用传统 802.11b 数据速率。支持的取值：n = 802.11n，ac = 802.11ac <br> ⚠️ 警告：将该值设为 "ac" 会导致 Apple 设备出现可靠性问题，即使它们本身支持 802.11ac 或更好。 |
| *cell_density* | 整数 | 否 | *0，21.02 起支持* | 根据覆盖小区密度配置数据速率。Normal：若 legacy_rates 为 0，基础速率设为 6、12、24 Mbps，否则设为 5.5、11 Mbps。High：若 legacy_rates 为 0，基础速率设为 12、24 Mbps，否则设为 11 Mbps。Very High：以 24 Mbps 作为基础速率。低于最低基础速率的受支持速率不再提供。basic_rate 与 supported_rates 选项会覆盖此选项。0 = 禁用，1 = Normal，2 = High，3 = Very High |
| *basic_rate* | 列表 | 否 | *(hostapd/驱动默认值)* | 设置基础数据速率，每个 basic_rate 以 kb/s 计。该选项仅对 *ap* 与 *adhoc* 类型的 wifi-iface 生效。建议改用 cell_density 选项。 |
| *supported_rates* | 列表 | 否 | *(hostapd/驱动默认值)* | 设置受支持的数据速率，每个速率以 kb/s 计。该选项仅对 *ap* 与 *adhoc* 类型的 wifi-iface 生效。它必须是 basic_rate 中所设速率的超集，最低基础速率也应当是最低受支持速率。建议改用 cell_density 选项。 |
| *log_level* | 整数 | 否 | 2 | 设置日志级别。支持的级别：0 = 详细调试，1 = 调试，2 = 信息消息，3 = 通知，4 = 警告 |
| *hostapd_options* | 列表 | 否 | *none* | 把任意自定义选项传给 `hostapd-*.conf`，取值按*原样*传递。例如用于设置厂商特定信息元素，让 [Windows 客户端把 Wi-Fi 识别为按流量计费的连接](https://openwrt.org/docs/guide-user/network/wifi/ms-meteredconnection) |

### MAC80211 选项
以下选项专用于 mac80211 框架，OpenWrt 支持的大多数硬件都使用该框架。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *path* | 字符串 | 否 | *(无)* | 与 phy 等效的另一种设备识别方式，基于 /sys/devices 中的路径 |
| *htmode* | 字符串 | 否 | *(驱动默认值)* | 指定 802.11n 与 802.11ac 模式下的信道宽度，可选值：<br> HT20（单个 20MHz 信道），<br> HT40-（2 个 20MHz 信道，主/控制信道在上、辅信道在下），<br> HT40+（2 个 20MHz 信道，主/控制信道在下、辅信道在上），<br> HT40（2 个 20MHz 信道，14.07 及以后版本会自动选择上或下辅信道），<br> NONE（禁用 802.11n 速率，强制使用传统 802.11 b/g/a 速率）<br> VHT20 / VHT40 / VHT80 / VHT160（802.11ac 下的信道宽度，额外信道按规范选取）<br> HE20 / HE40 / HE80 / HE160（802.11ax 下的信道宽度）<br> 另请参阅：[为什么信道 11 不能用 HT40+？](https://forum.archive.openwrt.org/viewtopic.php?id=22742&p=48#p156165)<br> ⚠️ 关于定制高吞吐模式的其他选项，参见下文 HT（高吞吐）能力一节 |
| *chanbw* | 整数 | 否 | 20 | 指定窄信道宽度，可选值：5（5MHz 信道）、10（10MHz 信道）或 20（20MHz 信道）。<br> ⚠️ 仅 ath9k/ath5k 驱动支持 |
| *noscan* | 布尔值 | 否 | 0 | 在 2.4GHz 频段的 HT40+/- 或 HE40 模式下，不扫描重叠的 BSS。<br> 频段拥塞时进行这种扫描是一种礼貌做法，若检测到重叠则回退到 20 MHz。这并非监管强制要求。 |
| *beacon_int* | 整数 | 否 | 100 *(hostapd 默认值)* | 设置 beacon 间隔，即 beacon 帧之间的时间间隔，单位为 1.024 ms。hostapd 允许将其设为 15 到 65535。该选项对 *sta* 类型的 wifi-iface 无效。 |
| *basic_rate* | 列表 | 否 | *(hostapd/驱动默认值)* | 设置受支持的基础速率，每个 basic_rate 以 kb/s 计。该选项仅对 ap 与 adhoc 类型的 wifi-iface 生效。 |
| *supported_rates* | 列表 | 否 | *(hostapd/驱动默认值)* | 设置受支持的速率，每个 supported_rates 以 kb/s 计。该选项仅对 ap 类型的 wifi-iface 生效。 |
| *ht_coex* | 整数 | 否 | 0 | 不再遵循站点共存标志中的 40 MHz 不兼容指示。启用后，即使从其他 AP 或站点收到 40 MHz 不兼容指示，射频也*不会*停止使用 40 MHz 信道。 |
| *frag* | 整数 | 否 | *(无)* | 分片阈值 |
| *rts* | 整数 | 否 | *(驱动默认值)* | 覆盖 RTS/CTS 阈值 |
| *antenna_gain* | 整数 | 否 | 0 | 相对监管上限的天线增益削减量，单位为 dBi |

### Broadcom 选项
⚠️ 以下选项仅供 Broadcom 专有驱动使用（类型为 *broadcom*）。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *frameburst* | 布尔值 | 否 | *0* | 如硬件支持，启用 Broadcom 帧突发（Xpress Technology） |
| *maxassoc* | 整数 | 否 | *(驱动默认值)* | 限制允许关联的客户端数量上限 |
| *slottime* | 整数 | 否 | *(驱动默认值)* | 时隙时间，单位为毫秒 |

### Ubiquiti Nanostation 选项
⚠️ 以下选项仅供 Ubiquiti Nanostation 系列设备使用。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *antenna* | 字符串 | 否 | *(驱动默认值)* | 指定天线，可选值：*vertical* 使用内置垂直极化天线，*horizontal* 使用内置水平极化天线，*external* 使用外置天线接口 |

## Wi-Fi 接口
完整的无线配置中，每个适配器至少包含一个 *wifi-iface* 小节，用于在硬件之上定义一个无线网络。
部分驱动支持在单个设备上运行多个无线网络：

- *broadcom*：核心版本大于或等于 *9* 时支持（参见 *dmesg | grep corerev*）
- *mac80211*：支持

下面是一个最小的 *wifi-iface* 声明示例。

```bash
config	wifi-iface
	option	device		'wl0'
	option	network		'lan'
	option	mode		'ap'
	option	ssid		'MyWifiAP'
	option	encryption	'psk2'
	option	key		'secret passphrase'
```

- *wl0* 是底层射频硬件的标识符
- *lan* 指定该 Wi-Fi 接入的网络接口。
- *ap* 是工作模式，本例中为 *接入点（Access Point）*
- *MyWifiAP* 是广播的 SSID
- *psk2* 指定无线加密方式，此处为 WPA2 PSK
- *secret passphrase* 是 WPA 密钥短语，至少 8 个字符

### 通用选项
*wifi-iface* 小节的常用配置选项列在下表中。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *ifname* | 字符串 | 否 | *(驱动默认值)* | 为 Wi-Fi 接口指定自定义名称（否则自动命名）。最大长度 15 个字符。注意，[DSA 支持](https://openwrt.org/docs/guide-user/network/dsa/start)不影响无线配置，因此该选项依然有效。 |
| *device* | 字符串或字符串数组 | 是 | *(第一个设备 id)* | 指定所用的无线适配器，必须引用一个或多个已定义的 *wifi-device* 小节。 |
| *network* | 字符串数组 | 是 | *lan* | 指定网络配置中声明的一个或多个逻辑网络接口；每个都应是 L3 网桥，才能挂接这个 L2 无线接口。 |
| *mode* | 字符串 | 是 | *ap* | 指定无线网络接口控制器的工作模式。可选值：*ap*、*sta*、*adhoc*、*monitor*、*mesh*。注意：wds 模式需要在 `option mode 'ap`' 或 `option mode 'sta`' 的基础上再加上 `option wds 1`。 |
| *disabled* | 布尔值 | 否 | *0* | 设为 1 时禁用该无线网络。 |
| *ssid* | 字符串 | 是 | OpenWrt | 无线网络广播的 SSID；在受管（managed）模式下则是你要连接的目标网络的 SSID。 |
| *bssid* | BSSID 地址 | 否 | *(驱动默认值)* | 覆盖网络的 BSSID，仅适用于 *adhoc* 或 *sta* 模式。在 *wds* 模式下用于指定与之建立 WDS 的另一个 AP 的 BSSID。 |
| *mesh_id* | Mesh ID | 否 | none | IEEE 802.11s 中定义的 Mesh ID。若已设置，接口启用时会加入该 mesh 网络；若未设置，则需要在接口启用后执行 *iw <iface> mesh join <mesh_id>* 才能加入 mesh。 |
| *hidden* | 布尔值 | 否 | *0* | 设为 *1* 时停止广播 beacon 帧，从而隐藏 ESSID。在 ESSID 被隐藏的情况下，客户端可能无法漫游，空口时间效率也可能明显下降。 |
| *isolate* | 布尔值 | 否 | *0* | 使无线客户端彼此隔离，仅适用于 *ap* 模式。详情见[这篇](https://forum.openwrt.org/t/clients-in-same-wlan-cant-reach-each-other/2501/22)帖子。 |
| *bridge_isolate* | 布尔值 | 否 | *0* | 在 AP 的网桥层面隔离无线客户端（即同一 AP 上的 2.4GHz 与 5GHz 射频之间）。 |
| *doth* | 布尔值 | 否 | *0* | 启用 802.11h 支持。 |
| *wmm* | 布尔值 | 否 | *1* | 启用 WMM。关闭 Wi-Fi 多媒体（WMM）QoS 后，客户端可能只能使用 802.11a/802.11g 速率。802.11n/802.11ac/802.11ax 需要启用此项。 |
| *encryption* | 字符串 | 否 | *none* | 无线加密方式。可选值列在紧随本表之后的[加密方式](https://openwrt.org/docs/guide-user/network/wifi/basic#encryption_modes)表中。 |
| *key* | 整数或字符串 | 否 | *(无)* | 在任意 **WPA-PSK** 模式下，这是一个字符串，指定用于派生预共享密钥的密钥短语，明文长度必须为 8-63 个字符。如果提供的是 64 个字符的十六进制字符串，则直接把它当作预共享密钥使用。在 **WEP** 模式下，它可以是整数，指定使用哪一组密钥（*key1*、*key2*、*key3* 或 *key4*）；也可以是字符串，直接指定密钥短语或密钥，效果同 *key1*。在任意 **WPA-Enterprise AP** 模式下，该选项的含义不同。 |
| *key1* | 字符串 | 否 | *(无)* | WEP 密钥短语或密钥 #1（由 *key* 中的索引选择）。该字符串被当作密钥短语，用于派生 WEP 密钥；如果提供的是 10 或 26 个字符的十六进制字符串，则直接作为 WEP 密钥使用。 |
| *key2* | 字符串 | 否 | *(无)* | WEP 密钥短语或密钥 #2（由 *key* 中的索引选择），用法同 *key1*。 |
| *key3* | 字符串 | 否 | *(无)* | WEP 密钥短语或密钥 #3（由 *key* 中的索引选择），用法同 *key1*。 |
| *key4* | 字符串 | 否 | *(无)* | WEP 密钥短语或密钥 #4（由 *key* 中的索引选择），用法同 *key1*。 |
| *macfilter* | 字符串 | 否 | *disable* | 指定 *MAC 过滤策略*：*disable* 关闭过滤，*allow* 视为白名单，*deny* 视为黑名单。 |
| *maclist* | MAC 地址列表 | 否 | *(无)* | 放入 MAC 过滤列表的 MAC 地址（以空格分隔）。 |
| *iapp_interface* | 字符串 | 否 | *(无)* | 指定用于 802.11f（IAPP）的网络接口——只有定义后才会启用。 |
| *rsn_preauth* | 布尔值 | 否 | *0* | 允许 WPA2-EAP 网络使用预认证（并在 WLAN beacon 中通告）。仅当指定的网络接口是网桥时才有效。 |
| *ieee80211w* | 整数 | 否 | *0* | 启用 MFP（802.11w）支持（0 = 禁用，1 = 可选，2 = 必需）。 |
| *ieee80211w_max_timeout* | 整数 | 否 | *(hostapd 默认值)* | 指定 802.11w 关联 SA Query 的最大超时时间。 |
| *ieee80211w_retry_timeout* | 整数 | 否 | *(hostapd 默认值)* | 指定 802.11w 关联 SA Query 的重试超时时间。 |
| *sae_require_mfp* | 布尔值 | 否 | 1 | 对所有使用 SAE 的关联强制要求 MFP。在 WPA2/WPA3 混合模式下把 802.11w 设为可选时，这个选项很有用。 |
| *maxassoc* | 整数 | 否 | *(hostapd/驱动默认值)* | 指定允许连接的客户端数量上限。 |
| *macaddr* | MAC 地址或字符串 | 否 | *(hostapd/驱动默认值)* | 覆盖该 Wi-Fi 接口使用的 MAC 地址。警告：如果指定的 MAC 地址是多播地址，该覆盖会静默失败。为避免此问题，请确保指定的是合法的单播 MAC 地址。<br> 设为 `random` 时，每次该接口被（重新）配置都会生成一个新的本地管理单播 MAC 地址并赋予该接口。 |
| *dtim_period* | 整数 | 否 | *2（hostapd 默认值）* | 设置 DTIM（投递流量指示消息）周期，每这么多 beacon 帧出现一个 DTIM。可设为 1 到 255。该选项对 *sta* 类型的 wifi-iface 无效。 <br> ⚠️ 有用户反馈需要将其设为 3，才能避免 Apple 设备出现可靠性问题。 |
| *short_preamble* | 布尔值 | 否 | *1* | 设置是否可选使用短前导码 |
| *max_listen_int* | 整数 | 否 | *65535（hostapd 默认值）* | 设置允许的 STA（客户端）最大侦听间隔。若 STA 尝试以大于该值的侦听间隔关联，关联将被拒绝。该选项仅对 *ap* 类型的 wifi-iface 生效。 |
| *mcast_rate* | 整数 | 否 | *(驱动默认值)* | 设置固定的组播速率，单位为 kb/s。**仅 adhoc 与 mesh 模式支持** |
| *wds* | 布尔值 | 否 | *0* | 此选项设置 [4 地址模式](https://wireless.wiki.kernel.org/en/users/documentation/iw#using_4-address_for_ap_and_client_mode) |
| *owe_transition_ssid* | 字符串 | 否 | *none* | 机会性无线加密（OWE）过渡 SSID（仅用于开放与 OWE 网络） |
| *owe_transition_bssid* | BSSID 地址 | 否 | *none* | 机会性无线加密（OWE）过渡 BSSID（仅用于开放与 OWE 网络） |
| *sae_pwe* | 整数 | 否 | *0（hostapd 默认值）* | 设置 PWE 派生所用的 SAE 机制（0 = 仅 hunting-and-pecking，1 = 仅 hash-to-element，2 = 两者皆可） |
| *ocv* | 整数 | 否 | *0（hostapd/wpa_supplicant 默认值）* | 工作信道验证（OCV）的配置选项。作为接入点运行时可选：0 = 禁用，1 = 启用，2 = 以兼容模式启用——允许声称支持 OCV 的 STA 在未发送 OCI 或未协商 PMF 的情况下连接。<br> <br> 作为客户端运行时可选：0 = 禁用，1 = 在 wpa_supplicant 使用 SME 时启用，否则仅在驱动表明支持工作信道验证时启用。 |
| *mlo* | 布尔值 | 否 | *0* | 启用 MLO（多链路操作） |
| *start_disabled* | 布尔值 | 否 | *0* | 对 AP 而言，默认以禁用 beacon 的方式启动（参见 hostapd.conf 中的 *start_disabled*）。注意，如果同一射频上还定义了 *sta* 模式的接口，无论 AP 上该选项设为何值，hostapd 配置中都会加入 *start_disabled*。 |
| *default_disabled* | 布尔值 | 否 | *0* | 对 STA 而言，在默认的 wpa_supplicant 网络块中加入 *disabled*（使其默认不进行扫描）。该网络块仍可被启用，例如通过 *wpa_cli*（参见 wpa_supplicant.conf 中的 *disabled*）。 |
| *hostapd_bss_options* | 列表 | 否 | *none* | 把任意自定义选项传给 `hostapd-*.conf`，取值按*原样*传递。 |

### 加密方式
除加密模式外，*encryption* 选项还指定了要使用的组密码与单播密码。
若要覆盖密码算法，*encryption* 的取值必须写成 *模式+密码* 的形式。
可用的组合见下表。

自 [OpenWrt 21.02](https://openwrt.org/releases/21.02/notes-21.02.0#wpa3_support_included_by_default) 起，默认支持 WPA3 各模式。

| 取值 | 类型 | 加密算法 | 起始支持版本 |
| --- | --- | --- | --- |
| *none* | 不认证 | none |   |
| *sae* | WPA3 个人版（SAE） | CCMP | 19.07 |
| *sae-mixed* | WPA2/WPA3 个人版（PSK/SAE）混合模式 | CCMP | 19.07 |
| *psk2+tkip+ccmp* | WPA2 个人版（PSK） | TKIP, CCMP |   |
| *psk2+tkip+aes* | WPA2 个人版（PSK） | TKIP, CCMP |   |
| *psk2+tkip* | WPA2 个人版（PSK） | TKIP |   |
| *psk2+ccmp* | WPA2 个人版（PSK） | CCMP |   |
| *psk2+aes* | WPA2 个人版（PSK） | CCMP |   |
| *psk2* | WPA2 个人版（PSK） | CCMP |   |
| *psk+tkip+ccmp* | WPA 个人版（PSK） | TKIP, CCMP |   |
| *psk+tkip+aes* | WPA 个人版（PSK） | TKIP, CCMP |   |
| *psk+tkip* | WPA 个人版（PSK） | TKIP |   |
| *psk+ccmp* | WPA 个人版（PSK） | CCMP |   |
| *psk+aes* | WPA 个人版（PSK） | CCMP |   |
| *psk* | WPA 个人版（PSK） | CCMP |   |
| *psk-mixed+tkip+ccmp* | WPA/WPA2 个人版（PSK）混合模式 | TKIP, CCMP |   |
| *psk-mixed+tkip+aes* | WPA/WPA2 个人版（PSK）混合模式 | TKIP, CCMP |   |
| *psk-mixed+tkip* | WPA/WPA2 个人版（PSK）混合模式 | TKIP |   |
| *psk-mixed+ccmp* | WPA/WPA2 个人版（PSK）混合模式 | CCMP |   |
| *psk-mixed+aes* | WPA/WPA2 个人版（PSK）混合模式 | CCMP |   |
| *psk-mixed* | WPA/WPA2 个人版（PSK）混合模式 | CCMP |   |
| *wep* | 默认采用「开放系统」认证，即 **wep+open** | RC4 |   |
| *wep+open* | 「开放系统」认证 | RC4 |   |
| *wep+shared* | 「共享密钥」认证 | RC4 |   |
| *wpa3* | WPA3 企业版 | CCMP | 19.07 |
| *wpa3-mixed* | WPA3/WPA2 企业版 | CCMP | 19.07 |
| *wpa2+tkip+ccmp* | WPA2 企业版 | TKIP, CCMP |   |
| *wpa2+tkip+aes* | WPA2 企业版 | TKIP, CCMP |   |
| *wpa2+ccmp* | WPA2 企业版 | CCMP |   |
| *wpa2+aes*' | WPA2 企业版 | CCMP |   |
| *wpa2* | WPA2 企业版 | CCMP |   |
| *wpa2+tkip* | WPA2 企业版 | TKIP |   |
| *wpa+tkip+ccmp* | WPA 企业版 | TKIP, CCMP |   |
| *wpa+tkip+aes* | WPA 企业版 | TKIP, AES |   |
| *wpa+ccmp* | WPA 企业版 | CCMP |   |
| *wpa+aes* | WPA 企业版 | CCMP |   |
| *wpa+tkip* | WPA 企业版 | TKIP |   |
| *wpa* | WPA 企业版 | CCMP |   |
| *wpa-mixed+tkip+ccmp* | WPA/WPA2 企业版混合模式 | TKIP, CCMP |   |
| *wpa-mixed+tkip+aes* | WPA/WPA2 企业版混合模式 | TKIP, CCMP |   |
| *wpa-mixed+tkip* | WPA/WPA2 企业版混合模式 | TKIP |   |
| *wpa-mixed+ccmp* | WPA/WPA2 企业版混合模式 | CCMP |   |
| *wpa-mixed+aes* | WPA/WPA2 企业版混合模式 | CCMP |   |
| *wpa-mixed* | WPA/WPA2 企业版混合模式 | CCMP |   |
| *owe* | 机会性无线加密（OWE） | CCMP | 19.07 |


### WPA 企业版（接入点）
WPA 企业版在接入点模式下的选项。

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| *server* | *(无)* | 负责客户端认证的 RADIUS 服务器 |
| *port* | *1812* | RADIUS 端口 |
| *key* | *(无)* | RADIUS 共享密钥 |
| *wpa_group_rekey* | *600* | WPA 组密钥重协商间隔，单位为秒 |
| *auth_server* | *(无)* | 负责客户端认证的 RADIUS 认证服务器 |
| *auth_port* | *1812* | RADIUS 认证端口 |
| *auth_secret* | *(无)* | RADIUS 认证共享密钥 |
| *auth_cache* | *0* | 禁用或启用 PMKSA 与机会性密钥缓存（OKC） |
| *acct_server* | *(无)* | 负责客户端认证计费的 RADIUS 计费服务器 |
| *acct_port* | *1813* | RADIUS 计费端口 |
| *acct_secret* | *(无)* | RADIUS 计费共享密钥 |
| *nasid* | *(无)* | RADIUS 认证请求中使用的 NAS ID |
| *ownip* | *(无)* | RADIUS 认证请求中使用的 NAS IP 地址 |
| *dae_client* | *(无)* | 动态授权扩展（DAE）客户端。该客户端可以发送 "Disconnect-Request" 或 "CoA-Request" 报文，强制断开客户端或更改连接参数。 |
| *dae_port* | *3799* | 动态授权扩展服务器监听的端口。 |
| *dae_secret* | *(无)* | DAE 共享密钥。 |
| *dynamic_vlan* | *0* | 动态 VLAN 分配 |
| *vlan_naming* | *1* | VLAN 命名方式 |
| *vlan_tagged_interface* | *(无)* | VLAN 带标签接口 |
| *vlan_bridge* | *(无)* | VLAN 网桥命名方案——由 [hostapd: improve 802.1x dynamic vlan support with bridge names](https://git.openwrt.org/?p=openwrt/openwrt.git;a=commitdiff;h=d40842d1801e65156d27d727d4fba4735728a844) 引入 |
| *radius_client_addr* | *(无)* | RADIUS 请求使用的源 IP。 |

### WPA 企业版（客户端）
WPA 企业版在客户端模式下的相关选项。

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| *eap_type* | *(无)* | 定义 EAP 协议，可选值：*tls* 表示 EAP-TLS，*peap* 或 *ttls* 用于 EAP-PEAP |
| *auth* | *MSCHAPV2* | "auth=PAP"/PAP/MSCHAPV2——定义第二阶段（内层）认证方式，仅当 *eap_type* 为 *peap* 或 *ttls* 时适用 |
| *identity* | *(无)* | 认证时发送的 EAP 身份标识 |
| *password* | *(无)* | EAP 认证时发送的密码 |
| *ca_cert* | *(无)* | 指定认证所用的 CA 证书路径 |
| *client_cert* | *(无)* | 指定认证所用的客户端证书 |
| *priv_key* | *(无)* | 指定认证所用私钥文件的路径，仅当 *eap_type* 为 *tls* 时适用 |
| *priv_key_pwd* | *(无)* | 解锁私钥文件的密码，需与 *priv_key* 配合使用 |

⚠️ 在使用 PEAP 类型 WPA 企业版并连接 Active Directory 服务器时，"auth" 选项必须设为 "auth=MSCHAPV2" 或 "auth=PAP"。

```bash
option auth 'auth=MSCHAPV2'
```

或

```bash
option auth 'auth=PAP'
```

### wpa_psk_file

*wpa_psk_file* 选项指定一个外部文件，其中包含 MAC 地址与 PSK/密钥短语的对应列表，从而支持多组 PSK/密钥短语。

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| *wpa_psk_file* | (无) | wpa_psk 文件的位置（常见位置是 /etc/hostapd.wpa_psk） |

wpa_psk 文件示例：

```
00:00:00:00:00:00 secret_passphrase
00:00:00:00:00:00 another_passphrase
00:11:22:33:44:55 passphrase_for_a_specific_mac_only
00:22:33:44:55:66 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
vlanid=3 00:00:00:00:00:00 passphrase_for_vlan_id_3
```

上例最后一行使用了 "vlanid=<id>" 参数：客户端可以根据其 PSK/密钥短语被分配到带 VLAN 标签的接口上。这需要额外配置，复用了一些原本用于 RADIUS 的 VLAN 映射参数：

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| *dynamic_vlan* | *0* | 动态 VLAN 模式：0 = 禁用，1 = 可选（未使用 VLAN ID 时使用默认接口），2 = 必需 |
| *vlan_file* | (无) | 包含 VLAN ID 与网络接口映射关系的文件的绝对路径（常见位置是 /etc/hostapd.vlan） |
| *vlan_tagged_interface* | *(无)* | VLAN 带标签接口的前缀（见 vlan_naming 选项） |
| *vlan_naming* | *1* | 新建接口的 VLAN 命名方案前缀：0 = "vlan<id>"，1 = "<vlan_tagged_interface>.<id>"（见 vlan_tagged_interface 选项） |
| *vlan_bridge* | *(无)* | 网桥前缀，该网桥用于加入 wifi 接口与带标签接口；若未指定带标签接口，默认为 "brvlan<id>"，若指定了带标签接口，默认为 "br<vlan_tagged_interface>.<id>"（见 vlan_tagged_interface 选项） |

注意：上述与 VLAN 相关的选项会被默认的精简版 wpad-basic/hostapd-basic 二进制忽略或拒绝。与基于 RADIUS 的方案一样，这些功能需要完整版 wpad/hostapd。

vlan 文件示例：

```
# VLAN ID to network interface mapping
1	vlan1
2	vlan2
3	vlan3
100	guest
# Optional wildcard entry matching all VLAN IDs. The first "#" in the interface name will be replaced with the VLAN ID.
# The network interfaces are created and removed dynamically when necessary.
*	vlan#
# Optional third parameter to override the bridge name
101	vlan100	bridge_name
```

### WPA 密钥重装攻击的规避措施

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| *wpa_disable_eapol_key_retries* | *0* | 密钥重装攻击的规避措施（需要 LEDE 17.01.4 或更高版本） |

以下完整说明摘自上游 hostapd.conf 示例：

```bash
# Workaround for key reinstallation attacks
#
# This parameter can be used to disable retransmission of EAPOL-Key frames that
# are used to install keys (EAPOL-Key message 3/4 and group message 1/2). This
# is similar to setting wpa_group_update_count=1 and
# wpa_pairwise_update_count=1, but with no impact to message 1/4 and with
# extended timeout on the response to avoid causing issues with stations that
# may use aggressive power saving have very long time in replying to the
# EAPOL-Key messages.
#
# This option can be used to work around key reinstallation attacks on the
# station (supplicant) side in cases those station devices cannot be updated
# for some reason. By removing the retransmissions the attacker cannot cause
# key reinstallation with a delayed frame transmission. This is related to the
# station side vulnerabilities CVE-2017-13077, CVE-2017-13078, CVE-2017-13079,
# CVE-2017-13080, and CVE-2017-13081.
#
# This workaround might cause interoperability issues and reduced robustness of
# key negotiation especially in environments with heavy traffic load due to the
# number of attempts to perform the key exchange is reduced significantly. As
# such, this workaround is disabled by default (unless overridden in build
# configuration). To enable this, set the parameter to 1.
#wpa_disable_eapol_key_retries=1
```

**请注意**，该规避措施无法阻止针对隧道直连设置（TDLS）的攻击。
你还可以加上 *tdls_prohibit=1* 选项，让这类攻击更难实施：

| 名称 | 默认值 | 说明 |
| --- | --- | --- |
| *tdls_prohibit* | *0* | 禁止在该网络上使用 TDLS（使针对 TDLS 的密钥重装攻击更困难）（需要 hostapd/wpad 2016-12-19-ad02e79d-7 或更高版本） |

### WPS 选项
与 [Wi-Fi 保护设置（WPS）](http://en.wikipedia.org/wiki/Wi-Fi_Protected_Setup)相关的选项。

⚠️ WPS 支持由 *wpad* 与 *hostapd-utils* 软件包提供。
默认的 *wpad-mini* 软件包不够用。

⚠️ 只有选择 PSK/PSK2 加密时才可能使用 WPS。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *wps_config* | 列表 | 否 | *(无)* | 配置方式列表。目前支持的方式：*push_button*。 |
| *wps_device_name* | 字符串 | 否 | *LEDE AP* | 便于用户识别的设备描述；最多 32 个八位组，UTF-8 编码。 |
| *wps_device_type* | 字符串 | 否 | *6-0050F204-1* | 主设备类型。例如：*1-0050F204-1*（计算机 / PC）、*1-0050F204-2*（计算机 / 服务器）、*5-0050F204-1*（存储 / NAS）、*6-0050F204-1*（网络基础设施 / AP） |
| *wps_label* | 布尔值 | 否 | *0* | 启用 *label* 配置方式。 |
| *wps_manufacturer* | 字符串 | 否 | *lede-project.org* | 设备制造商（最多 64 个 ASCII 字符）。 |
| *wps_pushbutton* | 布尔值 | 否 | *0* | 启用 *按键* 配置方式。 |
| *wps_pin* | 字符串 | 否 | none | WPS-PIN 使用的 PIN（仅外部注册器模式？） |

让 WPS 运行起来所需的最少步骤：

- 在 /etc/config/wireless 中，为已配置成 WPA2-PSK 的 *config wifi-iface* 小节添加 *option wps_pushbutton '1'*
- opkg update
- opkg remove wpad-mini
- opkg install wpad hostapd-utils
- reboot

重启之后，除了按 WPS 按钮，你也可以手动发起 WPS 流程（如果该按钮同时兼作复位按钮，手动发起比按按钮更安全）：

```bash
hostapd_cli wps_pbc
```

使用 WPS-PIN 时：

- 在 /etc/config/wireless 中，为已配置成 WPA2-PSK 的 *config wifi-iface* 小节添加 *option wps_label '1'*
- opkg update
- opkg remove wpad-mini
- opkg install wpad hostapd-utils
- reboot

重启之后，每当有站点尝试连接，都需要把 WPS PIN 交给 hostapd。
该 PIN **不能**重复使用，因为主动攻击者每次尝试都能恢复出其中一半。
"any" 关键字可以替换为具体站点的 EUUID（可在 hostapd 日志中看到）。

```bash
hostapd_cli wps_pin any $PIN
```

示例：

```bash
# /etc/config/wireless
...
config wifi-iface
	option device 'radio0'
	option mode 'ap'
	option ssid 'My-WiFi-Home'
	option network 'lan'
	option encryption 'psk2'
	option key 'WiFipassword'
	option ieee80211w '0'
	option wps_pushbutton '1'
```


### 邻居报告选项（802.11k）
要启用邻居报告，必须安装 hostapd 或 wpad 的 "full" 版本，**并且**安装与配置额外的软件，用于在各接入点之间分发邻居报告（包括同一物理设备上的双频接入点）。另请参阅 [Wi-Fi 漫游](https://openwrt.org/docs/guide-user/network/wifi/roaming)。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *ieee80211k* | 布尔值 | 否 | *0* | 启用无线资源测量（802.11k）支持。 |
| *rrm_neighbor_report* | 布尔值 | 否 | 与 *ieee80211k* 相同 | 允许通过无线测量上报邻居报告。 |
| *rrm_beacon_report* | 布尔值 | 否 | 与 *ieee80211k* 相同 | 允许通过无线测量上报 beacon 报告。 |

### BSS 过渡管理帧选项（802.11v）
该功能需要 hostapd 或 wpad 的完整版本。另请参阅 [Wi-Fi 漫游](https://openwrt.org/docs/guide-user/network/wifi/roaming)。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *ieee80211v（已移除）* | 布尔值 | 否 | *0* | 启用 BSS 过渡（802.11v）支持。该选项已在 [这次](https://github.com/openwrt/openwrt/commit/b518f07d4b8ae144453c606c9ec4ecef7d39f968)提交中被移除。 |
| *time_advertisement* | 整数 | 否 | *0* | 时间通告。0 为禁用，2 为启用（参见 hostapd 的 [time_advertisement](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) 设置）。 |
| *time_zone* | 字符串 | 否 | (无) | 本地时区，按 IEEE Std 1003.1-2004 第 8.3 节的规定给出。 |
| *wnm_sleep_mode* | 布尔值 | 否 | *0* | WNM 休眠模式（为站点提供的扩展休眠模式）。 |
| *bss_transition* | 布尔值 | 否 | *0* | BSS 过渡管理。 |

### 快速 BSS 过渡选项（802.11r）

首先要说明，[漫游](https://openwrt.org/docs/guide-user/network/wifi/roaming)未必需要 802.11r，因为大多数 Wi-Fi 客户端（手机、平板、笔记本等）无论接入点是否支持相关特性都会漫游，区别只在于没有 802.11r 时漫游更慢。不使用 802.11r 时，PSK 网络的漫游可能耗时 150ms，使用 EAP 时则要 500ms 以上；启用 802.11r 后，漫游时间可缩短到 15-75ms，参见[论坛讨论](https://forum.openwrt.org/t/fast-seamless-roaming-through-ethernet-with-openwrt/182458/7)。因此，只有在你漫游的同时正进行对时延敏感的网络流量（例如 VoIP、视频会议、在线游戏等）时，才可能察觉到差别。建议在启用 802.11r 之前，先阅读[漫游指南中关于 802.11r 的一节](https://openwrt.org/docs/guide-user/network/wifi/roaming#r_fast_transition)，其中详细说明了限制与兼容性问题。

要检查 802.11r 是否正常工作，可把 log_level 设为 1（参见[通用选项](https://openwrt.org/docs/guide-user/network/wifi/basic#common_options1)），然后在漫游后的系统日志中查找消息「*FT authentication already completed - do not start 4-way handshake*」。

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *ieee80211r* | 布尔值 | 否 | *0* | 启用快速 BSS 过渡（802.11r）支持。 |
| *nasid* | 字符串 | 否 | *(不带冒号的 BSSID)* | PMK-R0 密钥持有者标识（dot11FTR0KeyHolderID），长度 1 到 48 个八位组。 |
| *mobility_domain* | 字符串 | 否 | *(SSID 的 `md5sum` 前 4 个字节)* | 移动域标识（dot11FTMobilityDomainID，MDID）。MDID 用于标明一组 AP（同一 ESS 内，即共享同一 SSID），STA 可以在它们之间使用快速 BSS 过渡。以十六进制字符串表示的 2 八位组标识。 |
| *r0_key_lifetime* | 整数 | 否 | *10000* | PMK-RO 的默认生存期，单位为分钟 [1-65535]。 |
| *r1_key_holder* | 字符串 | 否 | *(BSSID)（hostapd 默认值）* | PMK-R1 密钥持有者标识（dot11FTR1KeyHolderID），以十六进制字符串表示的 6 八位组标识。 |
| *reassociation_deadline* | 整数 | 否 | *1000* | 重新关联的时限，单位为时间单位（TU / 1.024 ms，1000-65535）。  <br> ⚠️ 警告：某些设备在默认值 *1000* 下无法正常工作。改用 *20000*（Cisco 设备的默认值）似乎能解决这些问题，这也将成为 OpenWRT 25.12 系列中的默认值。 |
| *r0kh* | 字符串 | 否 | ff:ff:ff:ff:ff:ff,*,$key | 同一移动域内的 R0KH 列表。有效格式：<MAC 地址>,<NAS 标识>,<以十六进制字符串表示的 256 位密钥>。当 STA 在初始移动域关联中使用了某个 R0KH 时，该列表用于把 R0KH-ID（NAS 标识）映射到目标 MAC 地址，以便向该 R0KH 请求 PMK-R1 密钥。密钥由 auth_secret 生成，因此所有 AP 上应保持一致。 |
| *r1kh* | 字符串 | 否 | 00:00:00:00:00:00,00:00:00:00:00:00,$key | 同一移动域内的 R1KH 列表。有效格式：<MAC 地址>,<R1KH-ID>,<以十六进制字符串表示的 256 位密钥>。该列表用于在 R0KH 下发 PMK-R1 密钥时把 R1KH-ID 映射到目标 MAC 地址，它同时也是移动域内有权请求 PMK-R1 密钥的 R1KH 白名单。 |
| *pmk_r1_push* | 布尔值 | 否 | *0* | R0KH 上是否启用 PMK-R1 推送。 <br> ⚠️ 警告：若启用了 WPA3（SAE），开启此项会破坏快速 BSS 过渡（802.11r）。 |
| *ft_over_ds* | 布尔值 | 否 | *0* | 是否启用 FT-over-DS。 <br> ⚠️ 警告：此前 "FT over the DS" 的默认值 1 已知会在 Apple 设备上引发问题。将其设为 0（改用 "FT over the Air"）已知可以修复这些问题，并且自 openwrt [23.05.0](https://github.com/openwrt/openwrt/commit/2984a0420649733662ff95b0aff720b8c2c19f8a) 起成为默认值。 |
| *ft_psk_generate_local* | 布尔值 | 否 | *auto* | 是否为 PSK 网络在本地生成 FT 响应。这样在 FT-PSK 网络中可避免向其他 AP 推送/拉取 PMK-R1，因为所需信息（PSK 及其他会话数据）在本地已有。 <br> ⚠️ 警告：不要为 WPA2/3 混合模式或纯 WPA3（SAE）启用此项，否则会破坏快速 BSS 过渡（802.11r）。注意快速过渡仍会工作，因为默认会自动生成 r0kh 与 r1kh，你也可以手动设置 r0kh 和 r1kh。 |

### 空闲超时选项

| 名称 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| *disassoc_low_ack* | 布尔值 | 否 | *1* | 根据过多的传输失败或其他连接丢失迹象解除站点关联。这取决于驱动能力，并非所有驱动都支持。 |
| *max_inactivity* | 整数 | 否 | *300* | 站点空闲时限，单位为秒：如果站点在 ap_max_inactivity 秒内没有发送任何数据，hostapd 会向它发送一个空数据帧，以确认它是否仍在覆盖范围内。若该帧未被确认，该站点将被解除关联，随后被解除认证。 |
| *skip_inactivity_poll* | 布尔值 | 否 | *0* | 可以禁用空闲轮询，改为按空闲超时直接断开站点，这样处于空闲状态、即使仍在 AP 覆盖范围内的站点也更可能被断开。 |
| *max_listen_interval* | 整数 | 否 | *65535* | 允许的最大侦听间隔（即 STA 允许保持休眠多少个 beacon 周期）。 |


## 动态 VLAN 相关小节
动态 VLAN 涉及的小节是 wifi-vlan 与 wifi-station。若需要更详细的信息，可阅读[动态 VLAN](https://openwrt.org/docs/guide-user/network/wifi/dynamic-vlan)。

### Wi-Fi VLAN
*wifi-vlan* 小节用于在 hostapd 接口的 VLAN 标签与其对应的网络之间建立映射。

⚠️ 如果底层接口是 DSA 接口（硬件交换机），务必相应地配置 VLAN，以确保数据包能继续转发。

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| *iface* | 列表 | 否 | 该 VLAN 所匹配的无线接口（留空则匹配所有接口） |
| *vid* | 整数 | 是 | 要匹配的 VLAN ID |
| *network* | 字符串 | 是 | 该 VLAN ID 要分配到的网络接口 |
| *name* | 字符串 | 是 | VLAN 条目的名称。最大长度：14 减去 Wi-Fi 接口名长度 |

示例：

```bash
config	wifi-vlan
	option	iface		'iface_radio0'
	option	network		'dmz'
	option	vid		'10'
	option	name		'10'
```

### Wi-Fi 站点
*wifi-station* 小节允许根据客户端的 PSK 或 MAC 地址匹配该站点，并为其打上 VLAN ID。它可以用原生 UCI 复现 *wpa_psk_file* 的行为。

⚠️ 自 24.10 起支持 WPA3 SAE。

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| *iface* | 列表 | 否 | 该站点所匹配的无线接口（留空则匹配所有接口） |
| *vid* | 整数 | 否 | 要为该站点分配的 VLAN ID（默认不分配 VLAN） |
| *mac* | 列表 | 否 | 用于匹配发起认证的站点的 MAC 地址（WPA3 下必需） |
| *key* | 字符串 | 是 | 用于匹配发起认证站点的 PSK |

示例：

```bash
config	wifi-station
	option	iface		'iface_radio0'
	option	vid		'10'
	option	mac		'12:34:56:78:90:00'
	option	key		'hunter12'
```

## 启动/停止无线
无线接口通过 *wifi* 命令启用和关闭。修改配置后要（重新）启动无线，执行 *wifi*；要关闭无线，执行 *wifi down*。如果你的平台上有多个无线设备，可以在 *wifi* 命令后加上设备名作为第二个参数，从而单独启动或关闭其中一个。注意：*wifi* 命令有一个可选的第一参数，默认值为 *up*（即启动设备）。要让第二个参数真正被当作第二个参数，必须显式给出第一个参数，它可以是除 *down* 之外的任何值。例如，要启动接口 *wlan2*，执行：*wifi up wlan2*；要停止该接口：*wifi down wlan2*。如果平台上还有 wlan0 和 wlan1，那么单独停止或启动 wlan2 不会影响它们。

## 重新生成配置
如果要从头重建配置文件（例如安装了新的无线驱动之后），先删除现有的无线配置（如果有），再执行 *wifi config* 命令：

```bash
rm -f /etc/config/wireless
wifi config
```

## htmode：Wi-Fi 信道宽度
Wi-Fi 信道宽度指的是频率范围，也就是传输数据时信号有多宽。
一般来说，信道宽度越大，能通过信号传输的数据就越多。
但凡事都有代价。
信道宽度越大，与其他 Wi-Fi 网络或蓝牙之间的干扰问题就越突出，建立稳定连接也越困难。
可以把它想成一条高速公路。
路越宽，能通过的车辆（数据）越多。
但另一方面，路上的车（路由器）越多，交通就越拥堵。

Wi-Fi 标准允许 10、20、22、40、80 和 160 MHz，但 10MHz 已不再使用，80 与 160 只能用在 5 GHz 频段，而且有些设备无法连接到信道宽度超过 40MHz 的 AP。

默认情况下，2.4 GHz 频段使用 20 MHz 信道宽度。
20MHz 信道宽度正好覆盖一个信道。
40 MHz 信道宽度把两个相邻的 20 MHz 信道捆绑在一起，形成 40 MHz 带宽，因此可以获得更高的速度和更快的传输速率。
其中一个「控制」信道作为主信道，另一个「扩展」信道作为辅信道。
主信道发送 Beacon 帧和数据帧，辅信道发送其他报文。
扩展信道可以位于控制信道的「上方」或「下方」，只要不越出频段范围即可。
例如，如果控制信道是 1，扩展信道必须在其「上方」，因为比信道 1 更低的位置已经超出 2.4GHz ISM 频段允许的最低频率。
扩展信道必须与控制信道边缘相邻且不重叠。

`HT40+` 表示主 20 MHz 信道的中心频率高于辅信道，`HT40-` 则相反。
例如，若中心频率 149 与 153 分别位于两个 20 MHz 信道上，149plus 表示这两个 20 MHz 信道被捆绑成一个 40 MHz 信道。

在 2.4 GHz 频段使用 HT40 模式时，只有一个不重叠的信道。
因此，不建议在 2.4 GHz 频段使用 HT40 模式。

- `HT20` 高吞吐 20MHz，802.11n
- `HT40` 高吞吐 40MHz，802.11n
- `HT40-` 高吞吐 40MHz，802.11n，控制信道位于扩展信道下方。
- `HT40+` 高吞吐 40MHz，802.11n，控制信道位于扩展信道上方面。
- `VHT20` 极高吞吐 20MHz，802.11ac 支持
- `VHT40` 极高吞吐 40MHz，802.11ac 支持
- `VHT80` 极高吞吐 80MHz，802.11ac 支持
- `VHT160` 极高吞吐 160MHz，802.11ac 支持
- `NOHT` 禁用 11n

### 40 MHz 信道宽度（最高 300 Mbps），仅适用于 802.11n 设备
默认的最大信道宽度 `VT20`（即 20MHz）最高支持 150Mbps 的速率。
提升到 40MHz 后，理论最高速率可提高到 300Mbps。
问题在于，在 Wi-Fi 流量密集的区域（还有共享同一无线电频率的蓝牙等），40MHz 反而可能降低你的整体速率。
设备**应当**在使用 40MHz 时检测到干扰并回退到 20MHz。
可以编辑文件 `/etc/config/wireless` 中的 `htmode` 选项，并重启 Wi-Fi AP，以测试不同的信道宽度。
注意，*htmode* 选项应设为 `HT40+`（用于信道 1-7）或 `HT40-`（用于信道 5-11），或者干脆设为 `HT40`。

## HT（高吞吐）能力
使用 mac80211 设备时，你可以在 wifi-device 小节中设置下列选项，从而启用或禁用一系列高吞吐能力。
大多数能力会被自动探测并默认启用（Barrier Breaker 及以后版本）。

### 802.11n 能力
以下能力与 802.11n 运行相关，当 htmode 选项设为 HT20、HT40、HT40-、HT40+、VHT20、VHT40、VHT80 或 VHT160 中任意一个时启用。
设备支持的能力可以用 `iw list` 命令查询，会列在 "Capabilities" 小节中；各选项的说明参见 https://w1.fi/cgit/hostap/tree/hostapd/hostapd.conf（在该页面搜索 ht_capab）。

| 名称 | 类型 | 默认值 | 能力 | 说明 |
| --- | --- | --- | --- | --- |
| ldpc | 布尔值 | 1 | LDPC | LDPC（低密度奇偶校验码）能力 |
| greenfield | 布尔值 | 0 | GF | 接收 Greenfield 帧——把前 802.11n 的流量当作噪声。<br> ⚠️ 警告：如果本地存在较旧的 pre-n（a/b/g）流量（包括你无法控制的其他网络），这可能导致大量数据包冲突与性能下降；它默认关闭是有原因的。 |
| short_gi_20 | 布尔值 | 1 | SHORT-GI-20 | 20 MHz 下的短保护间隔（Short GI） |
| short_gi_40 | 布尔值 | 1 | SHORT-GI-40 | 40 MHz 下的短保护间隔 |
| tx_stbc | 整数 | 1 | TX-STBC | 发送 STBC（空时分组编码） |
| rx_stbc | 整数 | 3 | RX-STBC1<br> RX-STBC12<br> RX-STBC123 | 接收 STBC：<br> 1 - 单空间流，<br> 2 - 一个或两个空间流，<br> 3 - 一个、两个或三个空间流，<br> 0 - 禁用该能力 |
| max_amsdu | 布尔值 | 1 | MAX-AMSDU-7935 | A-MSDU 最大长度 7935 个八位组（选项设为 0 时为 3839 个八位组） |
| dsss_cck_40 | 布尔值 | 1 | DSSS_CCK-40 | 允许在 40 MHz 下于 Beacon、Measurement Pilot 与 Probe Response 帧中使用 DSSS/CCK 模式 |

### 802.11ac 能力
以下能力与 802.11ac 运行相关，当 htmode 选项设为 VHT20、VHT40、VHT80 或 VHT160 中任意一个时启用。
设备支持的能力可以用 `iw list` 命令查询，会列在 "VHT Capabilities" 小节中。

| 名称 | 类型 | 默认值 | 能力 | 说明 |
| --- | --- | --- | --- | --- |
| rxldpc | 布尔值 | 1 | RXLDPC | 支持接收 LDPC 编码的数据包 |
| short_gi_80 | 布尔值 | 1 | SHORT-GI-80 | 支持接收以 TXVECTOR<br> 参数格式 VHT、CBW = 80Mhz 发送的数据包 |
| short_gi_160 | 布尔值 | 1 | SHORT-GI-160 | 支持接收以 TXVECTOR<br> 参数格式 VHT、CBW = 160Mhz 发送的数据包 |
| tx_stbc_2by1 | 布尔值 | 1 | TX-STBC-2BY1 | 支持发送至少 2x1 STBC<br> ⚠️ 目前在 trunk 中被忽略 |
| su_beamformer | 布尔值 | 1 | SU-BEAMFORMER | 单用户波束成形器 |
| su_beamformee | 布尔值 | 1 | SU-BEAMFORMEE | 单用户波束成形接收端 |
| mu_beamformer | 布尔值 | 1 | MU-BEAMFORMER | 支持作为 MU 波束成形器工作 |
| mu_beamformee | 布尔值 | 1 | MU-BEAMFORMEE | 支持作为 MU 波束成形接收端工作 |
| vht_txop_ps | 布尔值 | 1 | VHT-TXOP-PS | 0 = VHT AP 不支持 VHT TXOP PS（节能）模式（或）VHT STA 不处于 VHT TXOP PS 模式，<br> 1 = VHT AP 支持 VHT TXOP PS 模式（或）VHT STA 处于 VHT TXOP 节能模式 |
| htc_vht | 布尔值 | 1 | HTC-VHT | STA 支持接收 VHT 变体的 HT Control 字段。 |
| rx_antenna_pattern | 布尔值 | 1 | RX-ANTENNA-PATTERN | 在关联存续期间接收天线方向图不发生变化 |
| tx_antenna_pattern | 布尔值 | 1 | TX-ANTENNA-PATTERN | 在关联存续期间发送天线方向图不发生变化 |
| vht_max_a_mpdu_len_exp | 整数 | 7 | MAX-A-MPDU-LEN-EXP<0-7> | 表示 STA 可接收的 A-MPDU pre-EOF 填充的最大长度 |
| vht_max_mpdu | 整数 | 11454 | MAX-MPDU-7991<br> MAX-MPDU-11454 | 最大 MPDU 长度 |
| rx_stbc | 整数 | 4 | 0 - 不支持，<br> 1 - RX-STBC-1，<br> 2 - RX-STBC-12，<br> 3 - RX-STBC-123，<br> 4 - RX-STBC-1234 | 支持接收使用 STBC 的 PPDU：<br> 1 - 单空间流，<br> 2 - 一个或两个空间流，<br> 等等。<br> ⚠️ 目前在 trunk 中的用法不正确 |
| vht_link_adapt | 整数 | 3 | VHT-LINK-ADAPT<0-3> | TA 支持使用 VHT 变体 HT Control 字段进行链路自适应 |
| vht160 | 整数 | 2 | VHT160<br> VHT160-80PLUS80 | 支持的信道宽度：<br> 0 - 不支持 160MHz 与 80+80 MHz，1 - 支持 160 MHz，<br> 2 - 支持 160MHz 与 80+80 MHz |

## DFS / 雷达检测
在许多国家，在 5GHz 频段的某些或全部信道上运行 Wi-Fi 设备需要进行雷达检测与 [DFS](https://openwrt.org/docs/techref/dfs) [（说明）](http://wifi-insider.com/wlan/dfs.htm)。
如果你在无线配置中指定的信道按本国法规需要 DFS，那么除非固件镜像能够提供 DFS 支持（即既包含该功能又已启用），5GHz 射频设备将无法启动。
Linux 实现中的更多技术细节见[此处](https://wireless.wiki.kernel.org/en/developers/DFS)。
DFS 在 Linux 中的工作方式如下：驱动检测到雷达脉冲，并将其上报给 nl80211 进行处理。
如果一串脉冲与某个已定义的雷达图样匹配，就会上报给用户空间应用（例如 hostapd），由后者切换到其他信道。

下面的配置指定了信道 104，并按国家代码 DE 隐含说明该信道需要 DFS 支持：

```bash
config	wifi-device		'radio0'
	option	type		'mac80211'
	option	channel		'104'
	option	hwmode		'11a'
	option	path		'pci0000:00/0000:00:00.0'
	option	htmode		'HT20'
	option	country		'DE'

config	wifi-iface
	option	device		'radio0'
	option	network		'lan'
	option	mode		'ap'
	option	ssid		'OpenWrt'
	option	encryption	'none'
```

你可以用下面的命令查看 Wi-Fi 网卡认为自己必须遵循的国家（监管域）：

```bash
iw reg get
```

如有疑问，请再核对一下 hostapd-phy.conf，确认其中包含以下取值，并且国家代码已设置：

```bash
country_code=DE
ieee80211n=1
ieee80211d=1
ieee80211h=1
hw_mode=a
```

如果雷达检测正常工作，DFS 信道会像下面这样显示（此处为比利时，*iw phy1 info* 输出已裁剪）：

```
Frequencies:
* 5220 MHz [44] (17.0 dBm)
* 5240 MHz [48] (17.0 dBm)
* 5260 MHz [52] (20.0 dBm) (radar detection)
DFS state: usable (for 2155257 sec)
DFS CAC time: 60000 ms
* 5280 MHz [56] (20.0 dBm) (radar detection)
DFS state: usable (for 2155257 sec)
DFS CAC time: 60000 ms
```

⚠️ 启用 DFS 后，接口启用（例如重启之后）会有一段延迟。
在这段时间里（通常为 60 秒，具体取决于当地法规），luci 会显示该接口处于禁用状态。
这段时间用于检测信道上是否存在其他信号（信道可用性检查时间）。
可以用以下命令监视这个过程：

```bash
logread -f
```

如果你选择的信道在本国需要 DFS，同时又启用了 HT40，可能会出现 **DFS start_dfs_cac() failed** 错误（可在 logread 中看到）：

```
Configuration file: /var/run/hostapd-phy1.conf
wlan1: interface state UNINITIALIZED->COUNTRY_UPDATE
wlan1: interface state COUNTRY_UPDATE->HT_SCAN
wlan1: interface state HT_SCAN->DFS
wlan1: DFS-CAC-START freq=5680 chan=136 sec_chan=-1, width=0, seg0=0, seg1=0, cac_time=60s
DFS start_dfs_cac() failed, -1
Interface initialization failed
wlan1: interface state DFS->DISABLED
wlan1: AP-DISABLED
hostapd_free_hapd_data: Interface wlan1 wasn't started
```

把配置改为 HT20 应该就能解决这个问题。
