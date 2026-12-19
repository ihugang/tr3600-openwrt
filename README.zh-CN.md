[English](README.md) · **简体中文** · [Agent Skill（英文）](skills/tr3600-openwrt/SKILL.md)

# Cudy TR3600 V1 怎么刷 OpenWrt？我在 Mac 上编译了一个 36 MiB 的固件，差点没敢刷

[![Cudy TR3600 V1 · BE3600 Wi-Fi 7 Travel Router](https://cdn.shopify.com/s/files/1/0673/4748/0820/files/TR3600_EN_1464x600-1.jpg?v=1783041627)](https://www.cudy.com/en-us/products/tr3600-1-0)

*产品图来源：[Cudy 官方产品页](https://www.cudy.com/en-us/products/tr3600-1-0)*

编译跑了将近一个半小时，终于拿到一个带 OpenClash 的固件。拆开一看，两个数字让我犹豫了。

Cudy 的开发文档里，内核卷大约 **3.6 MiB**，我编出来的内核有 **4.33 MiB**。再看根文件系统，原厂示例约 **29.5 MiB**，我这份有 **31.36 MiB**。

两个都超了。要不要把刚塞进去的 Mihomo 删掉，重新编一遍？

**最后我没删，也没重编。** 这台 TR3600 V1 顺利启动了新系统，两个无线频段都能识别，刷完还有约 122 MiB 可写空间。让我敢按下升级按钮的，是过渡固件里几行处理存储卷的脚本，以及路由器上查到的 275 个空闲块。

如果你手里也有这款机器，想知道为什么能装下，可以直接看第 3 节。想从一台还没装编译工具的 Mac 开始做，前两节保留了完整命令。

> **适用范围**　本文只在 Cudy TR3600 V1.0（R126）上验证过。第二次刷写会覆盖这台设备的原厂槽位，并重建两个系统共享的数据卷。另一个槽的卷仍然存在，但自动回退和 TFTP 救砖均未实测。仅想编译固件的读者可以在第 2 节结束时停下，全程无需连接路由器。

### 先看路线，别把两次升级用的文件弄反

```mermaid
flowchart TD
    A["第 1 节 · 核对 TR3600 V1.0<br/>下载原厂固件和开发包，准备 Docker"]
    B["第 2 节 · 在 Mac 上编译并校验<br/>导出自编译的 sysupgrade.bin"]
    C["备份原厂配置，准备恢复镜像<br/>用网线直连 LAN 口"]
    D["第 3 节 · 第一次刷写<br/>在原厂后台上传官方过渡固件"]
    E{"过渡系统从 Slot 1 启动？<br/>目标是 Slot 0，UBI 空间足够？"}
    F{"第 4 节 · 上传自编译镜像到 /tmp<br/>两端 SHA-256 一致且 sysupgrade -T 通过？"}
    G["第二次刷写 · 执行 sysupgrade -n<br/>覆盖 Slot 0，重建共享数据卷"]
    H["重启验收 · 确认从 Slot 0 启动<br/>检查内核、UBI 卷、OpenClash 和 Mihomo"]
    X["停止刷写<br/>核对差异，不强制升级"]
    A --> B
    B -->|只需编译| Done(["到此结束"])
    B -->|继续刷机| C --> D --> E
    E -->|是| F
    E -->|否或不确定| X
    F -->|是| G --> H
    F -->|否或不确定| X
    classDef write fill:#fff1dc,stroke:#b45309,color:#713406
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef done fill:#dcfce7,stroke:#15803d,color:#14532d
    class D,G write
    class X stop
    class H,Done done
```

## 1. 官方都给了 OpenWrt，为什么还要自己编译？

我一开始也想省事。Cudy 开发包里就有一份能从原厂后台上传的过渡固件。如果装完它再补几个软件包就能用，这篇文章大概写到这里就结束了。

过渡固件运行 OpenWrt 25.12-SNAPSHOT-CUDY，内核 6.12.93。它的 `/etc/apk/world` 中有 LuCI、Dropbear、firewall4 和普通版 dnsmasq，缺少我准备使用的 `kmod-tun`、`kmod-nft-tproxy` 和 `kmod-nft-socket`。当时的 [OpenWrt 快照模块仓库](https://downloads.openwrt.org/releases/25.12-SNAPSHOT/targets/mediatek/filogic/kmods/) 已没有匹配构建，所以我放弃了在过渡系统上拼装依赖的做法。

这次我想让路由器第一次启动就有完整的代理核心和配套模块，所以决定自己编。

### 下载目录里有四种 .bin，第一次该选哪个？

我从原厂后台确认了硬件版本和固件版本 `2.5.19-20260708-144409`，然后去 [Cudy TR3600 1.0 下载中心](https://www.cudy.com/zh-cn/pages/download-center/tr3600-1-0) 下载同版本的原厂固件和 OpenWrt 开发包。开发包里有 `readme.txt`、`TR3600v1_dts/R126.dts`、相关设备树文件、UBI 补丁和过渡固件。

| 文件 | 来源与用途 |
|---|---|
| `backup-TR3600-日期.bin` | 在原厂后台导出的个人配置，单独保管，不能当固件上传 |
| `TR3600-R126-2.5.19-20260708-144409-sysupgrade.bin` | 原厂固件包中解压出的系统镜像，留作恢复准备 |
| `cudy_tr3600-v1-sysupgrade_260715.bin` | 开发包的 `Intermediate firmware` 目录中，第一次升级用 |
| `openwrt-…-squashfs-sysupgrade.bin` | 第 2 节自行编译的镜像，只在过渡系统通过检查后使用 |

第一次要选的是文件名里带 `260715` 的**官方过渡固件**。自编译的文件也叫 sysupgrade，光看后缀很容易选错。下面先把它编出来，等第 3 节再动路由器。

### 我用的版本，为什么要记到提交号？

| 组件 | 本次使用的版本 |
|---|---|
| OpenWrt | [25.12 分支，bfcd088](https://github.com/openwrt/openwrt/commit/bfcd088626c4a6006c0e794318dfa6bf59a5a164)，Linux 6.12.122 |
| 设备适配 | [社区 PR #24596](https://github.com/openwrt/openwrt/pull/24596)，补丁提交 `046aec0` |
| 编译目标 | `mediatek/filogic`，设备 `cudy_tr3600-v1`，软件包架构 `aarch64_cortex-a53` |
| OpenClash | [0.48.002，e553e82](https://github.com/vernesong/OpenClash/commit/e553e82e01c697aefbe1555261a503f425e00ccd) |
| Mihomo | [v1.19.35，Linux ARM64](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.35) |

我最初把这份面向 Linux 6.12 的补丁往 OpenWrt 主线上应用，网口配置文件 `02_network` 的上下文已经变了。切回对应的 25.12 源码后补丁通过。**本次使用社区补丁提供的板级适配，没有再把开发包里的 R126 设备树和 UBI 补丁叠加进去。** 如果换用更新源码，先看是否已经原生支持该机型。

### 在 Mac 上开一个 Linux 编译环境

我使用 [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/) 的 Apple Silicon 版本。先启动 Docker Desktop，等 `docker info` 能显示 Server。实际编译时容器可用内存约 7.7 GiB，遇到过内存不足。下面按至少两个可用 CPU、约 8 GiB 内存来安排并发，磁盘建议预留几十 GiB，尤其要检查 Docker 虚拟磁盘的可用空间。

下面的命令根据实操记录整理。为了方便复现，我把软件源固定到了当时使用的提交，并把准备工作合并到一个独立的 Debian 容器里。整套整理后的命令没有在全新容器里从头重跑过。

**Mac 终端**　源码放在 Docker 卷里，避免 macOS 默认文件系统对大小写的处理影响构建。只有导出目录映射到 Mac。首次执行请使用空目录和未占用的容器名。

```bash
mkdir -p "$HOME/tr3600-build/out"
cd "$HOME/tr3600-build"
docker info
docker run -d --name tr3600-builder \
  -v tr3600-work:/work -v "$PWD/out:/out" \
  debian:13 sleep infinity
docker exec -it tr3600-builder bash
```

**容器内，root 用户**　安装依赖并建立普通编译用户。若拉取软件包失败，先解决容器的联网问题。

```bash
set -e
apt-get update
apt-get install -y build-essential binutils bison bzip2 ca-certificates curl \
  file flex gawk gettext git libelf-dev libncurses-dev libssl-dev libtool \
  patch perl pkg-config python3 python3-setuptools rsync subversion swig \
  time unzip util-linux wget xz-utils zlib1g-dev zstd
useradd -m -s /bin/bash builder
chown builder:builder /work /out
df -h /work
su - builder
```

后续编译都在这个普通用户的 Bash 中运行。如果中途退出，回到 Mac 终端执行 `docker start tr3600-builder` 和 `docker exec -it -u builder -w /work tr3600-builder bash`，再进入上次的工作目录。不要为续编重新创建容器或清空工作卷。

## 2. 从源码编到固件，最费时间的一步是 LLVM

### 先确认补丁能用，再让电脑跑上一个多小时

**容器内，builder 用户**　为了让下文的相对路径一致，源码目录统一用 `/work/openwrt`。下面定义的函数只获取指定提交。若某一步失败，先查明原因，别让后面的命令在错误目录继续执行。

```bash
set -euo pipefail
cd /work
checkout_commit() {
  git init "$1"
  git -C "$1" remote add origin "$2"
  git -C "$1" fetch --depth=1 origin "$3"
  git -C "$1" checkout --detach FETCH_HEAD
  test "$(git -C "$1" rev-parse HEAD)" = "$3"
}
checkout_commit openwrt https://github.com/openwrt/openwrt.git \
  bfcd088626c4a6006c0e794318dfa6bf59a5a164
checkout_commit OpenClash https://github.com/vernesong/OpenClash.git \
  e553e82e01c697aefbe1555261a503f425e00ccd
cd /work/openwrt
curl -fL --retry 3 https://github.com/openwrt/openwrt/pull/24596.patch \
  -o ../tr3600.patch
echo '64dd9c71604052c94a21a05bdcaa1a3211f641bd1a5295fc1bbae4cb0d96db07  ../tr3600.patch' | sha256sum -c -
git apply --check ../tr3600.patch
git apply ../tr3600.patch
grep -F 'define Device/cudy_tr3600-v1' target/linux/mediatek/image/filogic.mk
```

PR 的下载地址可能随提交更新而变化。上面校验的是我本地保存的补丁原件。如果哈希不同，先对照提交和补丁内容，尤其是设备树、网口映射和固件打包规则。不要删掉校验后直接刷机。

### 装了 OpenClash，为什么还要单独下载 Mihomo？

OpenClash 是管理插件，Mihomo 是执行代理的核心。源码树里 `files/` 下的内容会出现在固件根目录里。这里的容器和目标都是 Linux ARM64，因此可以先运行核心检查版本。不要把订阅、密码或 SSH 私钥打进镜像。

下面三条软件源记录来自本次产物的 `feeds.buildinfo`。固定它们可以减少同一分支随时间变化造成的差异。

```bash
cd /work/openwrt
cp -R ../OpenClash/luci-app-openclash package/
cat > feeds.conf <<'FEEDS'
src-git packages https://github.com/openwrt/packages.git^e3f8990d8a89b99b74ec5e2d02b7c4ea7cf6a9bd
src-git luci https://github.com/openwrt/luci.git^4574ce50db23612dffab7edd4ea2c3ac4bdc72c6
src-git routing https://github.com/openwrt/routing.git^bfe1c696846e6c5bf69df97d155f639879cf9729
FEEDS
./scripts/feeds update -a
./scripts/feeds install -a

curl -fL --retry 3 -o ../mihomo.gz \
  https://github.com/MetaCubeX/mihomo/releases/download/v1.19.35/mihomo-linux-arm64-v1.19.35.gz
echo 'c905e5b269be631c0b0335ea23e26693d168f01ffc6bedcd818f6e7fa86fcf94  ../mihomo.gz' | sha256sum -c -
mkdir -p files/etc/openclash/core
gzip -dc ../mihomo.gz > files/etc/openclash/core/clash_meta
chmod 755 files/etc/openclash/core/clash_meta
files/etc/openclash/core/clash_meta -v
```

### 选项写进配置文件，编译时就一定生效吗？

我第一次只选了 LuCI 的中文翻译包，生成完整配置后它又被取消。补上 `CONFIG_LUCI_LANG_zh_Hans=y` 后才通过检查。下面的循环也会检查目标设备和需要的内核模块，避免编译完才发现选项丢了。

```bash
cd /work/openwrt
cat > ../config.seed <<'CONFIG'
CONFIG_TARGET_mediatek=y
CONFIG_TARGET_mediatek_filogic=y
CONFIG_TARGET_mediatek_filogic_DEVICE_cudy_tr3600-v1=y
CONFIG_PACKAGE_luci=y
CONFIG_LUCI_LANG_zh_Hans=y
CONFIG_PACKAGE_luci-i18n-base-zh-cn=y
CONFIG_PACKAGE_luci-app-openclash=y
# CONFIG_PACKAGE_dnsmasq is not set
CONFIG_PACKAGE_dnsmasq-full=y
CONFIG_PACKAGE_kmod-nft-tproxy=y
CONFIG_PACKAGE_kmod-nft-socket=y
CONFIG_PACKAGE_kmod-tun=y
CONFIG_PACKAGE_luci-compat=y
CONFIG_PACKAGE_kmod-inet-diag=y
CONFIG_PACKAGE_ip-full=y
CONFIG
cp ../config.seed .config
make defconfig
while IFS= read -r option; do
  grep -Fxq "$option" .config || { echo "配置未生效 $option"; exit 1; }
done < ../config.seed
```

### 第一次编译失败，改成单线程怎么还会爆内存？

最后一行只有 `Error 2`，看不出原因。往前翻了几十行，我才看到这句：

```text
c++: fatal error: Killed signal terminated program cc1plus
```

再看容器里的 `/sys/fs/cgroup/memory.events`，`oom_kill` 计数已经到了 2。编译进程确实被系统杀掉了。

我试过把最外层换成 `make -j1`，照样失败。后来才发现，编译 Rust 宿主工具时，里面还有一层 Ninja 在编 LLVM。只盯着最外层的并发数，很容易漏掉它。

我保留了已编译的目录，用 `taskset` 单独限制这一步的 CPU，确认内部 Ninja 使用 `-j 2`，再恢复其他包的并发。下面直接采用成功时的组合。先看 `taskset -pc $$`，若允许的 CPU 不含 0、1，就换成实际可用的编号。

```bash
cd /work/openwrt
set -eo pipefail
taskset -pc $$
make -j6 download 2>&1 | tee /work/download.log
taskset -c 0,1 make -j2 package/feeds/packages/rust/host/compile V=s \
  2>&1 | tee /work/rust.log
make -j4 2>&1 | tee /work/build.log
```

需要排错时，在同一目录用 `make -j1 V=s` 重现失败，先找最早的具体错误。LLVM 显示的 `2171/2310` 只代表这一轮 Ninja 构建的进度，之后还有 Rust、Cargo、软件包和镜像打包。

### 出现两个 .bin，带回 Mac 的是哪一个？

**容器内，builder 用户**　检查软件包清单、镜像哈希和 TAR 目录。只复制本机型的升级镜像，避免误选同目录里的 `initramfs-kernel.bin`。

```bash
cd /work/openwrt/bin/targets/mediatek/filogic
base=openwrt-mediatek-filogic-cudy_tr3600-v1
image=$base-squashfs-sysupgrade.bin
for pkg in luci-app-openclash dnsmasq-full kmod-nft-tproxy kmod-nft-socket kmod-tun; do
  grep "^$pkg " "$base.manifest" || exit 1
done
grep -F "$image" sha256sums | sha256sum -c -
tar -tvf "$image"
cp "$image" "$base.manifest" feeds.buildinfo /out/
sha256sum "$image" > /out/firmware.sha256
```

**Mac 终端，另开窗口**　确认导出文件与容器内一致。

```bash
cd "$HOME/tr3600-build/out"
shasum -a 256 -c firmware.sha256
```

本次镜像为 37,427,475 字节，SHA-256 为 `fa7c101bf491a808ce5846f1059fc5a02d68f9f5c2f2ad615514c8e0c1fc3b43`。这是实测样本的标识。自己编译时，以本次导出的 `firmware.sha256` 为准。清单能证明插件已打包，单独放进 `files/` 的 Mihomo 还要另外核实，我在首次启动后运行了核心的版本命令。

## 3. 固件比原来的卷大，为什么还能刷进去？

先说我这台机器的答案。过渡固件会拆掉旧卷，按新镜像的大小重建。**能不能装下，取决于脚本会重建哪些卷，以及设备实际还有多少空间。** 这两件事都得在写入前查清楚。

### 先给自己留条恢复路径，再刷官方过渡固件

1. 从原厂后台导出配置。下载匹配硬件版本的原厂固件，核对压缩包内的 MD5。保留原件，把解压得到的系统镜像另存为 `recovery.bin`。
2. 准备网线和可运行 TFTP 服务器的电脑。[Cudy 官方恢复说明](https://www.cudy.com/en-hk/blogs/faq/how-to-recovery-the-cudy-router-from-openwrt-firmware-to-cudy-official-firmware) 使用 LAN 口、服务器地址 `192.168.1.88` 和文件名 `recovery.bin`。这是恢复时的参数，正常升级时电脑仍用 DHCP。两份固件里都能找到对应字符串，但我没有实际执行救砖。
3. 电脑直连路由器 LAN 口，确认供电稳定。本机原厂管理地址为 `192.168.10.1`。在本地升级页只上传 `cudy_tr3600-v1-sysupgrade_260715.bin`。如果页面报告不兼容，在这里停止。
4. 等路由器自行重启，重新获取地址。本次电脑拿到了 `192.168.1.x`，网关变为 `192.168.1.1`。通过实际网关进入 LuCI。首次登录时设置管理密码，并在可信的直连网络中操作。

### 双系统就一定会写到另一个槽吗？

**Mac 终端**　用 `networksetup -listallhardwareports` 确认有线接口名称。我的 USB 网卡是 `en8`，其他电脑不一定相同。

```bash
ipconfig getifaddr en8
ipconfig getoption en8 router
ssh root@192.168.1.1
```

**过渡系统 SSH**　下面的命令只读取设备信息。

```sh
ubus call system board
cat /proc/cmdline
cat /proc/mtd
cat /sys/module/boot_param/parameters/dual_boot
ubinfo -a
fw_printenv | grep '^dual_boot'
df -h /tmp
grep -nE 'ubirmvol|ubimkvol|dual_boot' /lib/upgrade/nand.sh
```

| 检查项 | 这台机器的实际结果 |
|---|---|
| 板型与版本 | `cudy,tr3600-v1`，25.12-SNAPSHOT-CUDY，6.12.93 |
| 双启动 | `dual_boot` 为 `Y`，`dual_boot.current_slot=1` |
| 正在运行 | `boot_image_slot=1`，`kernel2` 和 `rootfs2` |
| 计划写入 | `upgrade_image_slot=0`，`kernel` 和 `rootfs` |
| UBI | 每个逻辑擦除块（LEB）126,976 字节，空闲 275 个，坏块 0 个 |
| 临时目录 | `/tmp` 可用约 243 MiB，足够存放升级文件 |

**为什么要核对槽号？** 这个版本的过渡固件在 `nand_upgrade_tar()` 末尾检测到双启动后，直接把 `dual_boot.current_slot` 设为 0，并将 `dual_boot.slot_0_invalid` 清零。脚本写的是固定值。只有确认当前运行在 Slot 1，才能按这篇文章的路径覆盖 Slot 0。如果板型、当前槽、目标卷或升级逻辑与上表不符，先停下来重新核对。

### 第二次刷写会改动哪些卷

| UBI 卷 | 第一次刷写后 | 第二次刷写后 |
|---|---|---|
| Slot 0 · `kernel` / `rootfs` | 原厂系统，等待覆盖 | **自编译 OpenWrt，当前启动** |
| Slot 1 · `kernel2` / `rootfs2` | **官方过渡系统，当前启动** | 两个卷仍在，未验证回退 |
| 共享的 `rootfs_data` | 保存可写数据 | 删除后重建，旧配置会丢失 |

这里容易忽略的是表格最后一行。两套内核、两套根文件系统，却只有一份共享的可写数据。就算将来能切回 Slot 1，也不能指望原先的设置跟着回来。

### 算一笔账，两个卷到底多占了多少空间？

`tar -tvf` 列出的 `kernel` 和 `root` 是两个独立文件。过渡固件的 `nand_upgrade_prepare_ubi()` 删除目标卷和共享的 `rootfs_data`，再按镜像字节数用 `ubimkvol -s` 重建内核和 SquashFS 卷，最后重建数据卷。原有卷大小因此不是固定上限，原数据卷的内容也不能指望保留。

可以把 UBI 卷理解成按块分配的空间。哪怕最后一块只用了一个字节，也得算整块。我这里每块有 126,976 字节，内核和根文件系统要分开算。

- 内核占 4,538,356 字节，除以 126,976 再向上取整，需要 **36 块**。
- 根文件系统占 32,880,640 字节，向上取整需要 **259 块**，最后一块还空着 6,144 字节。

接下来要减掉原本就分给这两个卷的空间。下表用的是过渡系统里的实际读数，所以 rootfs 的原始大小和开头引用的 README 示例略有出入。

| Slot 0 卷 | 原有 LEB | 镜像字节数 | 所需 LEB | 增量 |
|---|---:|---:|---:|---:|
| kernel | 30 | 4,538,356 | 36 | 6 |
| rootfs | 245 | 32,880,640 | 259 | 14 |

所以我真正需要多找出来的空间是 **(36 − 30) + (259 − 245) = 20 块**，约 2.42 MiB。`ubinfo -a` 显示空闲 275 块，约 33.3 MiB。就算给原来的数据卷留足同样的容量，余量也够。

到这里，我才打消了精简固件的念头。至于能不能正常启动，还要等实机验证。

## 4. 刷机时 SSH 弹出 Connection failed，算失败了吗？

我这次确实看到了这行报错，最后也确实刷成功了。先把断线前做的检查写清楚，这样才能判断哪些情况应该立即停手，哪些情况应该等路由器重启。

### 在电脑和路由器上各算一次哈希

**Mac 终端，另开窗口**　从第 2 节导出目录传输镜像。使用 SSH 标准输入，过渡系统不需要安装 SFTP 服务。下面用固定临时文件名方便演示，如果文件已存在则停止，避免覆盖。

```bash
cd "$HOME/tr3600-build/out"
image=openwrt-mediatek-filogic-cudy_tr3600-v1-squashfs-sysupgrade.bin
shasum -a 256 -c firmware.sha256 &&
ssh root@192.168.1.1 'set -C; cat > /tmp/tr3600.bin' < "$image"
cat firmware.sha256
```

**过渡系统 SSH**　先比较下面命令输出的哈希与 Mac 上的值，完全一致后再做预检。

```sh
sha256sum /tmp/tr3600.bin
sysupgrade -T /tmp/tr3600.bin && echo TEST_OK
```

本次输出了 `verifying sysupgrade tar file integrity` 和 `TEST_OK`。预检通过说明升级程序接受这份镜像，不保证一定能启动。**哈希不符、没有出现 TEST_OK，或上一节的槽位和空间检查未通过，都不要继续。** 不要使用 `-F` 强制刷入。

### 第二次刷写，这条命令会清掉旧配置

下面是全文唯一一条在路由器命令行直接写入新系统的命令。`-n` 表示不保留当前配置。执行前确认已经准备好恢复文件，刷写过程中保持供电。

```sh
sysupgrade -n /tmp/tr3600.bin
```

这次终端先后出现了两条消息：

```text
Commencing upgrade. Closing all shell sessions.
ubus ... Connection failed
```

单看第二行，很容易想按上箭头再来一次。但第一行已经说明，升级程序正在主动关闭会话。此时 SSH 只能告诉我连接断了，不能告诉我闪存写到了哪一步。

我没有断电，也没有再发一遍命令。等网口恢复、电脑重新拿到地址，再从网关登录。

重建数据卷后，这台设备生成了新的 SSH 主机密钥。如果 SSH 报主机身份变化，先确认网线直连、网关、设备身份和新指纹。身份未核实前不要关闭主机密钥检查。

### 能打开后台还不够，怎么知道启动的是刚编的系统？

在新系统设置 root 密码后，通过 SSH 检查实际启动的内核、槽位、卷大小和插件。下面只读取状态，不会启动代理。

```sh
ubus call system board
cat /proc/cmdline
df -h /overlay
for v in /sys/class/ubi/ubi0_*; do
  echo "$(cat "$v/name") $(cat "$v/reserved_ebs")"
done
apk list --installed | grep -E '^(luci-app-openclash|kmod-nft-tproxy|kmod-tun)-'
/etc/openclash/core/clash_meta -v
uci show wireless | grep -E '\.band=|\.disabled='
```

| 验收项 | 实测结果 |
|---|---|
| 系统 | OpenWrt 25.12-SNAPSHOT r0-bfcd088，Linux 6.12.122 |
| 启动槽 | Slot 0，`kernel` 和 `rootfs` |
| 重建后的卷 | kernel 36 LEB，rootfs 259 LEB，与刷写前计算一致 |
| 另一槽 | `kernel2` 和 `rootfs2` 仍在，未验证能否回退 |
| 可写空间 | `/overlay` 可用约 122 MiB |
| 插件与核心 | OpenClash 0.48.002 已安装，Mihomo v1.19.35 能运行并输出版本 |
| 无线 | 识别出 2.4 GHz 和 5 GHz，首次启动默认未启用 |

刷机前算出来的 **36 块和 259 块**，现在原样出现在了路由器里。再对照内核从 6.12.93 升到 6.12.122、启动槽从 1 切到 0，终于可以确认跑起来的就是刚才编的那一份。

如果再刷一次，我会先重新看一遍 `/lib/upgrade/nand.sh`。理由也很简单：这次决定把镜像写到哪个槽位的，是 Cudy 过渡系统。下次负责升级的，已经是我自己编出来的 OpenWrt 了。

---

[GitHub 双语教程与流程图](https://github.com/ihugang/tr3600-openwrt)

<details>
<summary>使用 Agent 辅助编译（可选）</summary>

检查仓库中的英文 Skill 后，将整个 `skills/tr3600-openwrt` 目录复制到 `~/.codex/skills/`，再开启新会话。下面的示例只编译和检查镜像，不连接路由器。

```text
Use $tr3600-openwrt to build and verify the TR3600 V1 image locally.
Report the SHA-256, archive members and package checks. Do not access or flash a router.
```

</details>
