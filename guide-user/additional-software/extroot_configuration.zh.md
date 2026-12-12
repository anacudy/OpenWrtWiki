# Extroot 配置

<!-- 原页面此处引入信息框导航：meta:infobox:howto_links#basic_skills -->

## 简介

OpenWrt 可以配置 extroot，借助外部存储设备（USB、SATA、SD 卡等）扩展根文件系统，从而自由安装所需的全部软件包。

在大多数受支持的设备上，OpenWrt 会把内部存储划分为 `rootfs` 分区，以及 `rootfs_data` 或 `ubifs` 分区，并将它们合并为一个可写的 [overlay](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/filesystems/overlayfs.rst) 文件系统。

| 分区                     | 挂载点                       | 压缩         | 可写 |
| ------------------------ | ---------------------------- | ------------ | ---- |
| `rootfs`                 | `/rom`                       | 是           | 否   |
| `rootfs_data`<br>`ubifs` | `/overlay`<br>`/rom/overlay` | 否           | 是   |
| `overlay`                | `/`                          | 未修改的文件 | 是   |

这样一来，即使内部存储极小（最低 4 MiB），OpenWrt 也装得下，同时还允许在可写分区中写入设置、安装部分软件包，而无需改动所用到的全部 Linux 程序。

extroot 的原理是在外部存储设备上再设置一个 overlay 分区，启动时这个新的 overlay 分区会挂载到内部存储的 overlay 分区之上。

这种做法也便于在外部存储设备被拔下时回退：设备仍然保留自己的 overlay 分区，并会从该分区加载全部配置。也就是说，它的行为与设置 extroot 之前完全一致。

请注意，在 `/proc/mtd` 中没有 overlay 分区的设备上，OpenWrt 已知会[忽略](https://dev.openwrt.org/ticket/2231) fstab 配置。对于完全没有 overlay 分区的 ROM，可以在配置中用 `/` 作为挂载点来绕开该问题。

## 操作步骤

以下操作说明假定你已经能够访问 OpenWrt 设备上的 shell。虽然这些命令也可以通过 LuCI Web 界面完成，但强烈不建议这样做。
通常通过 [SSH](https://openwrt.org/docs/guide-quick-start/sshadministration) 或[串口控制台](https://openwrt.org/docs/techref/hardware/port.serial)访问 shell。

### 1. 准备工作

闪存容量为 8 MiB 或更大的设备，一般有足够空间安装所需的软件包；否则请制作[自定义镜像](#自定义镜像)。

建议先卸载你自行安装的所有额外软件包，因为它们现在只是在浪费空间。如果不想逐个手动处理，可以用 `firstboot` 命令清理安装与配置。做好 extroot 之后，你就会有足够的空间来安装其他软件包。

extroot 可以使用任何 `block` 能够挂载的设备。目前 `block` 对 extroot 的载体有一些限制，它必须是以下[类型的文件系统](https://git.openwrt.org/?p=project/fstools.git;a=blob;f=block.c;hb=HEAD#l1554)：ext2/3/4、f2fs、btrfs、ntfs 或 ubifs（注意不能是 FAT16/32 文件系统）。

对大多数情况而言，这个文件系统位于 USB 存储设备上。不过它也可以位于 SD 卡、通过 e-sata 连接的 SATA 硬盘，甚至网络块设备上（前提是网络块设备足够早就已就绪）。如果你使用的是 USB 连接的设备，请参照 [USB 安装指南](https://openwrt.org/docs/guide-user/storage/usb-installing) 完成 USB 存储的配置。

以下说明假定你将以 ext4 文件系统、并借助一块已连接的 USB 闪存盘来创建 extroot。其他类型设备的操作过程类似。

安装这些软件包需要相当数量的额外存储空间。如果安装过程中把文件系统完全占满，你很可能不得不重新刷写整个系统。因此，如果你认为文件系统已经接近写满，请先卸载一些已安装的软件包。比较合适的卸载对象是 `ntfs3` 和 `ntfs3-utils`：装好 extroot 之后你可以再把它们装回来。

安装所需的软件包。

```bash
block-mount kmod-fs-ext4 e2fsprogs parted kmod-usb-storage
```

如果你使用的是 SSD，很可能还需要 `kmod-usb-storage-uas`。

确认 USB 磁盘的设备名称。

```bash
ls -l /sys/block
```

### 2. 分区与格式化

对 USB 磁盘进行分区和格式化。

```bash
DISK="/dev/sda"
parted -s ${DISK} -- mklabel gpt mkpart extroot 2048s -2048s
DEVICE="${DISK}1"
mkfs.ext4 -L extroot ${DEVICE}
```

这会清空磁盘上的全部数据，所以不要不加思考地直接执行这些命令。

### 3. 配置 extroot

配置 extroot 的挂载条目。

先用以下命令检查 eval 变量是否已正确赋值：

```bash
echo $(block info ${DEVICE} | grep -o -e 'UUID="\S*"')
echo $(block info | grep -o -e 'MOUNT="\S*/overlay"')
```

如果这些命令的输出为空，请仔细检查命令是否输入正确。

```bash
eval $(block info ${DEVICE} | grep -o -e 'UUID="\S*"')
eval $(block info | grep -o -e 'MOUNT="\S*/overlay"')
uci -q delete fstab.extroot
uci set fstab.extroot="mount"
uci set fstab.extroot.uuid="${UUID}"
uci set fstab.extroot.target="${MOUNT}"
uci commit fstab
```

### 4. 配置 rootfs_data / ubifs

为原有的 overlay 配置一个挂载条目。

```bash
ORIG="$(block info | sed -n -e '/MOUNT="\S*\/overlay"/s/:\s.*$//p')"
uci -q delete fstab.rwm
uci set fstab.rwm="mount"
uci set fstab.rwm.device="${ORIG}"
uci set fstab.rwm.target="/rwm"
uci commit fstab
```

这样你就可以访问 `rootfs_data` / `ubifs` 分区，并定制 extroot 的配置 `/rwm/upper/etc/config/fstab`。

### 5. 迁移数据

把当前 overlay 中的内容复制到外部磁盘。

```bash
mount ${DEVICE} /mnt
tar -C ${MOUNT} -cvf - . | tar -C /mnt -xf -
```

### 6. 应用更改

重启设备以应用更改。

```bash
reboot
```

## 测试

### Web 界面检查

- **LuCI -> System -> Mount Points** 中应显示 USB 分区已作为 `overlay` 挂载。
- **LuCI -> System -> Software** 中应显示 overlay 分区的可用空间。

### 命令行检查

USB 分区应挂载在 `/overlay` 上。`/` 的可用空间应与 `/overlay` 相同。

```bash
# grep -e /overlay /etc/mtab
/dev/sda1 /overlay ext4 rw,relatime,data=ordered
overlayfs:/overlay / overlay rw,noatime,lowerdir=/,upperdir=/overlay/upper,workdir=/overlay/work

# df /overlay /
Filesystem           1K-blocks      Used Available Use% Mounted on
/dev/sda1              7759872    477328   7221104   6% /overlay
overlayfs:/overlay     7759872    477328   7221104   6% /
```

## 故障排查

- 分析启动日志中的 `preinit` 阶段：

```bash
block info; uci show fstab; logread | sed -n -e "/- preinit -/,/- init -/p"
```

- 如果升级后在日志中看到 “block: extroot: UUID mismatch” 错误，请从该卷中删除 `.extroot-uuid`：

```bash
mount /dev/sda1 /mnt
rm -f /mnt/.extroot-uuid /mnt/etc/.extroot-uuid
umount /mnt
```

- 不要使用 vfat（FAT/FAT32），它无法工作。如果你手上的 USB 盘已预格式化为 FAT，必须重新格式化才能用于 extroot。可改用 ext4 等格式（安装 `e2fsprogs`，然后按示例用 `mkfs.ext4 /dev/sda1` 格式化你的 FAT 格式 USB 盘）。
- 如果包含 extroot 的分区在启动时没有被挂载，但你可以在 shell 中顺利手动挂载，可以尝试增大 `config global / option delay_root`。在我的系统上，必须把它设为 15 秒，extroot 才能正常工作。另一个能说明问题在此处的迹象是：启动后 swap 或其他分区都成功挂载了，唯独 extroot 没有。

```bash
uci set fstab.@global[0].delay_root="15"
uci commit fstab
```

- **25.XX 之前的版本**：在 `/etc/opkg.conf` 中加入 `force_space` 选项，以允许安装体积超过 `/rom` 分区可用空间的软件包：

```bash
echo option force_space >> /etc/opkg.conf
```

- 另一个可以尝试的思路，是按 [14946](https://dev.openwrt.org/ticket/14946) 号工单中描述的方法修改 `/etc/rc.local`；在 Comtrend AR-5387un 上运行 Chaos Calmer r44266 的情况下，这是唯一让我成功启用 extroot 的办法：

```bash
export PREINIT=1
mount_root
```

- **25.XX 及之后的版本**，可参考 [expand_root](https://openwrt.org/docs/guide-user/advanced/expand_root) 中的指南。
- 如果你把 extroot 放在非 USB 设备上（例如 mmc 卡），访问该设备所需的全部内核模块都应写入 `/etc/modules-boot.d` 下对应的文件中。例如在 mt7688/mt7628 设备上使用 sdhci 卡时，`/etc/modules-boot.d/mmc` 需要新增以下行：

```bash
mmc_core
mmc_block
sdhci
mtk_sd
```

## 附加内容

### 保留 opkg 列表

把 opkg 的软件包列表保存到 extroot 上的 `/usr/lib/opkg/lists`，而不是存放在内存中。这样列表在重启后依然存在，还能节省一些内存。

#### Web 界面操作

- 进入 **LuCI -> System -> Software -> Configuration**，把 `/var/opkg-lists` 改为 `/usr/lib/opkg/lists`。
- 进入 **LuCI -> System -> Software -> Actions -> Update lists**，在 extroot 上完成软件包列表的首次生成。

#### 命令行操作

```bash
sed -i -e "/^lists_dir\s/s:/var/opkg-lists$:/usr/lib/opkg/lists:" /etc/opkg.conf
opkg update
```

### 交换空间

如果设备内存很小（例如 32 MB），导致无法读取列表，请启用 swap。

```bash
# Create swap file
DIR="$(uci -q get fstab.extroot.target)"
dd if=/dev/zero of=${DIR}/swap bs=1M count=100
mkswap ${DIR}/swap

# Enable swap file
uci -q delete fstab.swap
uci set fstab.swap="swap"
uci set fstab.swap.device="${DIR}/swap"
uci commit fstab
service fstab boot

# Verify swap status
cat /proc/swaps
```

### USB 上网卡（dongle）

建议在镜像中带上 `usb-modeswitch` 工具。但有一个隐患：如果 `/overlay` 指向插在 dongle 插槽中的存储卡，那么本来能正常工作的 “pivot overlay” 方案会在操作系统启动的后段失效。原因是 `usb-modeswitch` 在禁用 CDROM、启用调制解调器的同时，还会间歇性地影响 dongle 中的读卡器，从而损伤文件系统。要避免这个问题，需要选用可在上电时就预先配置好、自动启用其调制解调器或网络适配器（以及读卡器）的 dongle，而不必依赖路由器上的 `usb-modeswitch` 去切换。

把 dongle 插到台式机上，用终端发送必要的 AT 命令。查看 dongle 的初始配置：

```bash
at^setport?
^SETPORT:A1,A2;1,3,2,A1,A2
OK
```

上面这份报告的含义，可以用下面的命令来理解：

```bash
at^setport=?
^SETPORT:A1: CDROM
^SETPORT:A2: SD
^SETPORT:A: BLUE TOOTH
^SETPORT:B: FINGER PRINT
^SETPORT:D: MMS
^SETPORT:E: PC VOICE
^SETPORT:1: MODEM
^SETPORT:2: PCUI
^SETPORT:3: DIAG
^SETPORT:4: PCSC
^SETPORT:5: GPS
^SETPORT:6: GPS CONTROL
^SETPORT:16: NCM
OK
```

因此在上面的示例中，这个 dongle 的第一套配置（`;` 字符左侧）包含 CDROM 和读卡器，另一套配置则包含调制解调器、控制与诊断接口以及读卡器。路由器上的 `usb-modeswitch` 正是在这两套配置之间切换 dongle。

我们的目标是禁用 CDROM，启用调制解调器（上面的 `1`）或网络适配器（上面的 `16`），同时让读卡器（上面的 `A2`）保持启用。
**注意：切勿禁用 PCUI**（上面的 `2`），否则你将被锁在自己的 dongle 之外！

有些 dongle 支持 “全部禁用” 操作数（下面的 `FF`）。按照 dongle 上面返回的代码，把你默认需要的全部功能列在 `;` 字符右侧：

```bash
at^setport="ff;1,2,3,a2"
OK

at^reset
OK

at^setport?
^SETPORT:;1,2,3,A2
OK
```

这一组命令禁用了 CDROM，并让调制解调器、控制与诊断接口以及读卡器默认可用，完全不需要 `usb-modeswitch` 参与。于是 dongle 现在只剩一套配置，注意 `;` 字符，它左侧已经什么都没有了。

预配置支持：Huawei E3131s-2 f/w v21.158.47.00.1094

### 远程文件系统

参见：[Fstab 在启动时或通过命令行无法挂载 cifs](https://forum.openwrt.org/viewtopic.php?id=32812)

### LUKS 加密的 extroot

你可能希望把 extroot 文件系统放在 LUKS 加密容器中。截至 OpenWrt 22.03，这种用法[尚未得到良好支持](https://forum.openwrt.org/t/extroot-encryption/133230/6)。在正常启动流程中，extroot 检查发生在前面，OpenWrt 并没有官方途径在此前打开加密的 LUKS 卷。因此到了 extroot 检查的那一刻，extroot 文件系统还不可见，启动过程会当作没有 extroot 一样继续。

下面介绍两种让系统运行在加密 extroot 上的方法。第一种方法更可取，因为副作用更少，做法也更干净。

在执行下面任何一步之前，你都需要先创建用于存放 extroot 文件系统的 LUKS 容器。请参照[磁盘加密](https://openwrt.org/docs/guide-user/storage/disk.encryption)文档，在设备上完成 LUKS 容器的搭建。`rootfs_data` 上需要有足够空间安装 `cryptsetup` 及其依赖。容器准备好之后，按上文[操作步骤](#操作步骤)的说明，在已解锁的 LUKS 设备上创建 extroot 文件系统，其中也包括把 `/overlay` 中的 `rootfs_data` 文件复制到新建的 extroot 上。

#### PREINIT

在启动的 PREINIT 阶段会运行 `mount_root`，它会先检查 ROM 设备上是否有 extroot 配置，再检查 [`rootfs_data` 设备](https://github.com/openwrt/fstools/blob/master/libfstools/overlay.c#L439)（关于闪存布局，参见 [OpenWrt 的 Flash 布局](https://openwrt.org/docs/techref/flash.layout)）。使用原版 OpenWrt 固件时，ROM 设备上不会有 extroot 配置。为了检查 `rootfs_data` 文件系统，`mount_root` 会[把该文件系统挂载到临时位置](https://github.com/openwrt/fstools/blob/master/libfstools/overlay.c#L431)（`/tmp/overlay`），检查文件 `/tmp/overlay/etc/config/fstab`（也就是上文配置过的同一个 fstab）中是否配置了 extroot。如果找到配置，它会依次在 `/tmp/overlay/upper/sbin/block`、`/tmp/overlay/sbin/block` 和 `/sbin/block` 中查找 block 可执行文件，一旦找到就[以 `extroot` 参数运行该程序](https://github.com/openwrt/fstools/blob/master/libfstools/extroot.c#L69)。这就是 extroot 必须依赖 `block-mount` 软件包的原因。

由于在 PREINIT 阶段从 ROM 运行的 `mount_root` 会尝试执行 overlay 文件系统上的 `block`，我们可以借此在 extroot 检查之前向 PREINIT 阶段注入命令或代码。做法是创建一个脚本替换 `block` 可执行文件，由它负责建立加密设备、让 extroot 文件系统对系统可见，然后再执行真正的 `block`。下面的脚本就是这样做的，它依赖[磁盘加密教程](https://openwrt.org/docs/guide-user/storage/disk.encryption)中的 `decrypt.sh` 脚本。因此请先运行那里的 `install-decrypt.sh`。要安装这个 block 脚本，请把 `/sbin/block` 处的可执行文件移动为 `/sbin/block.bin`，再把 block 脚本放到 `/sbin/block`，并确保它带有可执行权限位。

`block` 脚本会检查特殊路径是否存在：已挂载的 overlayfs 上的 `/.use_crypt_extroot`，或 `/overlay` 文件系统上的 `/upper/.use_crypt_extroot`，以此决定是否施展它的魔法。所以如果这个文件不存在，extroot 就不会被配置。这让人可以很方便地在早期禁用加密磁盘的准备工作，从而实际上停用 extroot。进入 extroot 之后，要访问这个文件需要挂载 `rootfs_data`，或者关机、取下 extroot 块设备后不带它启动。

一旦 `block` 脚本安装妥当、`decrypt.sh` 已安装、`/etc/crypttab` 已配置好、extroot 已配置完成，并且 `/.use_crypt_extroot` 存在，就可以重启进入加密的 extroot 了。

```bash
#!/bin/sh

# Prereqs:
#  * packages:
#    * block-mount
#    * cryptsetup
#  * move /sbin/block to /sbin/block.bin
#  * install decrypt script to /sbin/decrypt.sh with execute permission
#
# This script should be placed at /upper/sbin/block of the UBIFS overlay,
# or /sbin/block if already on the overlayfs and be set with execute
# permission.
# It is expected that the extroot is on a device that the kernel names as
# sd* or mmcblk*, otherwise modify appropriately.

# Set to 1 to enable debug logs
export DEBUG=

SDIR=${0%/*}
BLOCK="${SDIR}/block.bin"
LD_LIBRARY_PATH=${LD_LIBRARY_PATH:-.}
LD_LIBRARY_PATH="${SDIR}/../usr/lib:${LD_LIBRARY_PATH}"
PATH=$PATH:${SDIR}:${SDIR}/../usr/sbin:${SDIR}/../usr/bin

block() {
  ( exec -a ${0} ${BLOCK} "$@" )
}

if [ "$PREINIT" != "1" ]; then
  exec block "$@"
fi

get_jiffies() {
  head -n3 /proc/timer_list | tail -n1 | cut -d' ' -f 3
}

if [ -z "$BLOCK_LOG" ] && [ -n "$DEBUG" ]; then
  TIME=$(get_jiffies)
  export BLOCK_LOG="/tmp/block.$(printf '%016d' ${TIME:-9999999999}).log"
  exec 2>"$BLOCK_LOG"
  set -x
fi

if [ ! -x "$BLOCK" ]; then
  echo "Error: ${BLOCK} is not an executable" >&2
  return 1
fi

if [ "$1" = "extroot" ] && [ -e ${SDIR}/../.use_crypt_extroot ]; then
  # We are being called to setup the extroot, so make sure crypto block
  # devices are all setup.

  # Hotplug runs too late, create device nodes for /dev/sd*, if there are any
  for SYSDEVPATH in /sys/class/block/sd*; do
    [ ! -f "$SYSDEVPATH"/dev ] && continue
    [ -e "/dev/${SYSDEVPATH##*/}" ] && continue
    MAJMIN=$(cat "$SYSDEVPATH"/dev | tr ':' ' ')
    mknod /dev/${SYSDEVPATH##*/} b $MAJMIN
  done

  # Load modules needed for cryptsetup
  KVER=$(uname -r)
  insmod ${SDIR}/../lib/modules/${KVER}/af_alg.ko
  insmod ${SDIR}/../lib/modules/${KVER}/algif_rng.ko
  insmod ${SDIR}/../lib/modules/${KVER}/algif_hash.ko
  insmod ${SDIR}/../lib/modules/${KVER}/algif_skcipher.ko

  # FIXME: Why does block info only show ubi devices?
#  block info | cut -d: -f1 |
  # Do this hack instead, only check scsi and mmc devices
  find /dev -type b | grep -E "/(sd|mmcblk).*" |
  while read DEVPATH; do
    cryptsetup --disable-locks isLuks $DEVPATH || continue
    export ACTION=add DEVNAME="${DEVPATH##*/}"
    # Assume this script is located in $OVERLAY/sbin when called
    ALTROOT="${SDIR}/.." "$SDIR"/decrypt.sh || "$SDIR"/decrypt.sh
  done
fi

block "$@"
```

#### /etc/rc.local

还有一种绕开当前限制的办法。**不过，只有在上述方法对你的环境不奏效时才应使用，它更容易出问题或产生奇怪的副作用**。

基本思路是：仍按上文[操作步骤](#操作步骤)一节配置 extroot，它会在正常启动流程中加载失败，因为找不到 extroot 文件系统。这是预期之内的。对 `/etc/rc.local` 的修改会在启动过程末尾、我们对系统已有更多控制时解锁 LUKS 卷，然后再次运行 `mount_root`，这一次它就能找到 extroot 文件系统并把根切换到其中。

此时你的 uci fstab 配置中应该已经有一个目标为 `/overlay` 的 mount 段。我用的是 `uuid` 选项而不是 `device` 选项，这样就不必让 `/etc/rc.local` 与 `/etc/config/fstab` 保持同步。下面是相关的一段脚本，示例说明了需要写入 `/etc/rc.local` 的内容。

目前这个脚本不适用于用密码解锁 LUKS 卷的情形。卷必须用密钥文件打开（`/etc/rc.local` 中 stdin 没有正确设置，cryptsetup 取密码时会失败）。在下面的脚本中，密钥存放在 `/root/extroot.key`。请结合你自己的威胁模型判断这是否适合你。

```bash
# Only setup the encrypted extroot if /.use_crypt_extroot exists on rootfs_data.
# This makes it easier disable the encrypted extroot from failsafe mode.
mkdir -p /mnt/tmp
if [ -e /.use_crypt_extroot ]; then
  # Setup crypt device which contains the extroot
  cryptsetup open -d /root/extroot.key /dev/sda1 cextroot
  umount /overlay

  # /tmp will get overridden by another tmpfs by mount_root, but we need the
  # initial one because it contains the ubus named socket.
  mount --bind /tmp /mnt/tmp

  # Re-run mount_root now that we have a block device that it will recognize
  # as an extroot. This sleep is needed, otherwise procd seems to freak out
  # and the watchdog timer doesn't get reset. Not sure exactly why.
  sleep 5
  PREINIT=1 mount_root

  # Free the new tmpfs just created by mount_root. Since it will never be used,
  # its just wasting memory.
  umount -l /tmp

  # Put the original tmpfs back to where it was in the VFS, primarily so that
  # programs can find the ubus socket.
  mount --bind /rom/mnt/tmp /tmp

  # Need to re-run this too for some reason, otherwise some other mounts are not
  # mounted after mount_root, eg. /rwm.
  block mount

  # Reload rpcd to register rpc objects on the extroot
  service rpcd reload
fi
```

**注意：** 由于这种方法本质上是重做启动过程中的一部分工作，耗时会更长。在我的设备上，Web 界面可用时间大约推迟 20–30 秒。通过 SSH 登录则不会延迟。

### 系统升级

本节适用于 main 快照，不适用于稳定版，因为稳定版中的内核相关软件包（以及依赖它们的软件包）只会收到修复和安全补丁。

不要用 `opkg upgrade` 来做升级。那样很可能让路由器陷入不一致的状态，甚至软砖：

- 主要原因是 uClibc 的 ABI（应用二进制接口）并不稳定，会随版本变化，因此针对某一版 uClibc 编译的二进制文件可能与另一版不兼容。
- 升级时，你的 `/rom` 或 `/rwm` 分区可能会改变 UUID，导致 extroot 挂载失败。请查看故障排查一节了解如何修正。
- 另一个可能出现的问题是：如果你尝试升级内核软件包，然后刷机重启，但操作在中途以任何方式被打断，就会出现内核与模块不匹配，很可能变砖。如果你仍决定升级，务必在尝试升级版本之前，确认 extroot 的 `/upper/lib/modules` 中是正确版本的内核模块。
- 最后，如果你升级了除内核和内核模块之外的所有软件包，某些软件包会出问题。

此外，如果 ROM 分区改变了 UUID，你可能需要重复操作步骤中的第 3、4 步。

建议在系统升级之后更新或重新安装你的所有软件包，尤其是内核模块。

### 自定义镜像

这种方法适用于闪存为 4 MiB 或更小的设备。OpenWrt 默认的固件镜像中没有可用于制作 extroot 的工具，因为构建系统目前只生成精简镜像。对这类设备而言，唯一的办法是用 Image Builder 重新构建一个包含所需软件包的固件镜像。

Image Builder 只能在 64 位 Linux 上运行，因此如果你手头没有 Linux 系统，可以查找在 VirtualBox 或 [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) 中使用它的教程。然后进入下载设备固件的同一个下载页面，向下滚动，找到以 “**OpenWrt-imagebuilder**” 开头的文件。下载它，并在 Linux 系统中解压到某个文件夹。

在该文件夹中打开终端，输入：

```bash
make info
```

这会在屏幕上列出该 Image Builder 所支持设备的全部 profile 名称，这样我们就能为目标设备构建镜像。每个条目大致如下：

```bash
tl-wr1043nd-v1:
    TP-LINK TL-WR1043N/ND v1
    Packages: kmod-usb-core kmod-usb2 kmod-ledtrig-usbdev
```

第一行是 profile 名称，第二行是设备的完整描述名称，第三行是该设备的默认软件包列表，其中应该会列出与 USB、SATA 或其他存储设备相关的软件包。

在我的情况里，设备是 TP-LINK TL-WR1043N/ND v1，因此它的 profile 名称是 **tl-wr1043nd-v1**。现在需要写出开始构建镜像的命令（注意 **PROFILE=** 后面是我的设备 profile 名称，请换成你自己的）：

```bash
make image PROFILE=tl-wr1043nd-v1 PACKAGES="block-mount kmod-fs-ext4 kmod-usb-storage kmod-usb-ohci kmod-usb-uhci"
```

这样会构建出一个能够读取 ext4 文件系统分区的固件镜像。遗憾的是，包含 ext4 文件系统工具的 **e2fsprogs** 软件包太大，装不进 4 MiB 的设备。

之后，打开 Image Builder 文件夹中的 **bin** 文件夹，再打开 **target** 文件夹，接着打开其中的那个文件夹（名称与设备类型相关），然后进入名为 **generic** 的文件夹，就能找到可刷写的镜像。选择正确的镜像（factory 或 sysupgrade）并安装。

接着你必须把 USB 盘格式化为 ext4 文件系统。为此需要使用 Linux，可以使用 LiveCD 或 [gparted](https://gparted.org/livecd.php) 磁盘。遗憾的是这确实不方便，但正如上面所说，我们无法在 4 MB 闪存的设备中容纳格式化工具。

### 自动配置

你可以使用 [openwrt-auto-extroot](https://openwrt.org/docs/guide-developer/imagebuilder_frontends#openwrt-auto-extroot) 这个 ImageBuilder 前端，构建一个自定义固件镜像，它会对**任何**已插入但尚未配置的存储设备自动完成格式化和 extroot 配置。

### 自动升级

配置好 [Hotplug extras](https://openwrt.org/docs/guide-user/advanced/hotplug_extras) 与 [Opkg extras](https://openwrt.org/docs/guide-user/advanced/opkg_extras)。extroot 所需的软件包应保存在 `init` 这个 Opkg profile 中，升级后自动恢复，再由脚本重新配置 extroot。

```bash
cat << "EOF" > /etc/uci-defaults/90-extroot-restore
if uci -q get fstab.extroot > /dev/null \
&& [ ! -e /etc/extroot-restore ] \
&& [ -e /etc/opkg-restore-init ] \
&& lock -n /var/lock/extroot-restore
then
UUID="$(uci -q get fstab.extroot.uuid)"
DIR="$(uci -q get fstab.extroot.target)"
DEV="$(block info | sed -n -e "/${UUID}/s/:.*$//p")"
if touch /etc/extroot-restore \
&& grep -q -e "\s${DIR}\s" /etc/mtab \
&& mount "${DEV}" /mnt
then
BAK="$(mktemp -d -p /mnt -t bak.XXXXXX)"
mv -f /mnt/etc /mnt/upper "${BAK}"
cp -f -a "${DIR}"/. /mnt
umount "${DEV}"
fi
lock -u /var/lock/extroot-restore
reboot
fi
exit 1
EOF
cat << "EOF" >> /etc/sysupgrade.conf
/etc/uci-defaults
EOF
```
