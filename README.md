**English** · [简体中文](README.zh-CN.md) · [Agent Skill](skills/tr3600-openwrt/SKILL.md)

# Building OpenWrt with OpenClash for the Cudy TR3600 V1 on an Apple Silicon Mac

[![Cudy TR3600 V1 · BE3600 Wi-Fi 7 Travel Router](https://cdn.shopify.com/s/files/1/0673/4748/0820/files/TR3600_EN_1464x600-1.jpg?v=1783041627)](https://www.cudy.com/en-us/products/tr3600-1-0)

*Product image courtesy of [Cudy](https://www.cudy.com/en-us/products/tr3600-1-0).*

My original plan was to install OpenClash on Cudy’s intermediate firmware. The image lacked several kernel modules I needed, and the snapshot repository had already moved on. I ended up compiling OpenWrt with the matching modules, the LuCI plugin and the Mihomo core in one image.

The resulting kernel and root filesystem were both larger than the volumes in Cudy’s example. Could they fit? I checked how the intermediate firmware recreates UBI volumes and calculated the space from the live router. The new build booted from Slot 0, detected both Wi-Fi bands and left about 122 MiB writable.

> **Scope and risk** — I tested one Cudy TR3600 V1.0 (R126). The second flash overwrites the stock slot on this unit and recreates the shared data volume. The other slot’s volumes survived. Automatic rollback and TFTP recovery remain untested. **Building only?** Stop after section 2. No router connection is needed.

<details>
<summary>Build with an agent (optional)</summary>

Review the English skill, copy the entire `skills/tr3600-openwrt` folder to `~/.codex/skills/`, then start a new Codex session. This example stops after local inspection and never connects to the router.

```text
Use $tr3600-openwrt to build and verify the TR3600 V1 image locally.
Report the SHA-256, archive members and package checks. Do not access or flash a router.
```

</details>

### Two flashes with a checkpoint in between

```mermaid
flowchart TD
    A["1 · Verify TR3600 V1.0<br/>Get stock firmware, developer files and Docker"]
    B["2 · Build and verify on the Mac<br/>Export the sysupgrade image"]
    C["Back up settings and prepare recovery<br/>Connect directly by LAN cable"]
    D["3 · First flash in the stock UI<br/>Use Cudy’s intermediate firmware"]
    E{"Running Slot 1, targeting Slot 0<br/>and enough UBI space?"}
    F{"4 · Stage the custom image in /tmp<br/>Hashes match and sysupgrade -T passes?"}
    G["Second flash · sysupgrade -n<br/>Overwrite Slot 0 and recreate shared data"]
    H["Verify Slot 0 after reboot<br/>Check kernel, volumes, OpenClash and Mihomo"]
    X["Stop and investigate<br/>Never force an upgrade"]
    A --> B
    B -->|Build only| Done(["Done"])
    B -->|Install| C --> D --> E
    E -->|Yes| F
    E -->|No or unknown| X
    F -->|Yes| G --> H
    F -->|No or unknown| X
    classDef write fill:#fff1dc,stroke:#b45309,color:#713406
    classDef stop fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef done fill:#dcfce7,stroke:#15803d,color:#14532d
    class D,G write
    class X stop
    class H,Done done
```

## 1. Prepare the hardware files and build environment

### Check the hardware revision and identify the four files

I checked the stock UI for the hardware revision and firmware version `2.5.19-20260708-144409`. I downloaded the matching stock image and OpenWrt developer package from the [Cudy TR3600 1.0 download center](https://www.cudy.com/en-us/pages/download-center/tr3600-1-0). The package includes `readme.txt`, `TR3600v1_dts/R126.dts`, related device tree files, a UBI patch and the intermediate firmware.

| File | Where it comes from and when to use it |
|---|---|
| `backup-TR3600-date.bin` | Settings exported from the stock UI. Keep private. Never upload as firmware. |
| `TR3600-R126-2.5.19-20260708-144409-sysupgrade.bin` | Extracted stock image. Keep a copy for recovery. |
| `cudy_tr3600-v1-sysupgrade_260715.bin` | Under `Intermediate firmware` in the developer package. Use for the first flash. |
| `openwrt-…-squashfs-sysupgrade.bin` | Built in section 2. Use only after checking the intermediate system. |

The intermediate firmware runs OpenWrt 25.12-SNAPSHOT-CUDY on Linux 6.12.93. I found LuCI, Dropbear, firewall4 and standard dnsmasq in `/etc/apk/world`. The image lacked `kmod-tun`, `kmod-nft-tproxy` and `kmod-nft-socket`. The [OpenWrt snapshot module repository](https://downloads.openwrt.org/releases/25.12-SNAPSHOT/targets/mediatek/filogic/kmods/) no longer carried a matching build when I checked. Building everything together resolved that dependency problem.

### Versions used in this build

| Component | Version |
|---|---|
| OpenWrt | [25.12 branch, bfcd088](https://github.com/openwrt/openwrt/commit/bfcd088626c4a6006c0e794318dfa6bf59a5a164), Linux 6.12.122 |
| Board support | [Community PR #24596](https://github.com/openwrt/openwrt/pull/24596), patch commit `046aec0` |
| Target | `mediatek/filogic`, device `cudy_tr3600-v1`, package architecture `aarch64_cortex-a53` |
| OpenClash | [0.48.002, e553e82](https://github.com/vernesong/OpenClash/commit/e553e82e01c697aefbe1555261a503f425e00ccd) |
| Mihomo | [v1.19.35, Linux ARM64](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.35) |

I first tried applying the Linux 6.12 patch to OpenWrt main. The surrounding code in `02_network` had changed. The patch applied cleanly on the matching 25.12 revision. **I used the board support in the community patch alone.** I left the vendor R126 device tree and UBI patch out of this build. If you use newer sources, check for native support first.

### Create a Linux workspace on the Mac

Install [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/) for Apple Silicon. Start it and wait for `docker info` to show the server. My container had about 7.7 GiB of usable RAM and hit an out-of-memory error. The concurrency settings below assume at least two available CPUs and about 8 GiB of RAM. Reserve several dozen GiB of free space and check Docker’s virtual disk as well.

I consolidated the commands from my build log into a clean setup with pinned revisions and a dedicated Debian container. Each step specifies whether it runs on the Mac, inside the container or on the router.

**Mac terminal.** Keep sources on a case-sensitive Linux filesystem in a Docker volume. Only the output directory is shared with macOS. Start with an empty directory, a fresh volume and an unused container name.

```bash
mkdir -p "$HOME/tr3600-build/out"
cd "$HOME/tr3600-build"
docker info
docker run -d --name tr3600-builder \
  -v tr3600-work:/work -v "$PWD/out:/out" \
  debian:13 sleep infinity
docker exec -it tr3600-builder bash
```

**Container, as root.** Install dependencies and create an unprivileged build user. Resolve any network or package download errors before proceeding.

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

Run the remaining build commands in the new user’s Bash shell. To resume later, run `docker start tr3600-builder` and `docker exec -it -u builder -w /work tr3600-builder bash` on the Mac, then return to the directory where you stopped. Keep the existing container and volume.

## 2. Build and export the firmware

### Fetch the sources and verify the board patch

**Container, as builder.** The commands use `/work/openwrt` as the source directory. The helper fetches each pinned commit. If a step fails, investigate before running commands that depend on the current directory.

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

GitHub can change the patch served at that URL as the PR evolves. The digest identifies my saved copy. If it differs, compare the commit, device tree, Ethernet mapping and image recipe before continuing. Keep the digest check in place.

### Prepare the feeds, plugin and core

These three feed revisions come from the firmware’s `feeds.buildinfo`. Pinning them reduces variation between builds.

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

OpenClash manages the configuration and Mihomo handles traffic. OpenWrt copies the source tree’s `files/` contents into the firmware root. Both this container and the target run Linux ARM64, so I could check the core version directly. Keep subscriptions, passwords and private keys out of the image.

### Resolve and verify the configuration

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
  grep -Fxq "$option" .config || { echo "Missing option: $option"; exit 1; }
done < ../config.seed
```

This build includes Simplified Chinese for LuCI. Selecting the translation package alone initially caused it to disappear during configuration. Adding `CONFIG_LUCI_LANG_zh_Hans=y` fixed it. The loop also catches missing board and module selections before compilation.

### Compile and diagnose memory pressure

My first failure ended with `Error 2`. Earlier in the log, `c++: fatal error: Killed signal terminated program cc1plus` pointed to the compiler. The container’s `/sys/fs/cgroup/memory.events` recorded `oom_kill 2`. Even `make -j1` at the top level failed during the nested LLVM build for the Rust host tools.

I kept the build directory, limited CPU affinity for that one step and confirmed that Ninja used `-j 2`. Other packages could then use more parallelism. Check `taskset -pc $$` first. Substitute two allowed CPU IDs if 0 and 1 are unavailable.

```bash
cd /work/openwrt
set -eo pipefail
taskset -pc $$
make -j6 download 2>&1 | tee /work/download.log
taskset -c 0,1 make -j2 package/feeds/packages/rust/host/compile V=s \
  2>&1 | tee /work/rust.log
make -j4 2>&1 | tee /work/build.log
```

To diagnose a failure, run `make -j1 V=s` in the same directory and find the first specific error. The counter `2171/2310` only described that Ninja phase. Rust, Cargo, packages and image assembly still followed.

### Inspect the artifacts and export them to the Mac

**Container, as builder.** Check the package manifest, checksum and TAR members. Export just the board’s upgrade image to avoid confusing it with `initramfs-kernel.bin`.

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

**Mac terminal, new window.** Verify the exported image against the checksum generated inside the container.

```bash
cd "$HOME/tr3600-build/out"
shasum -a 256 -c firmware.sha256
```

My image was 37,427,475 bytes with SHA-256 `fa7c101bf491a808ce5846f1059fc5a02d68f9f5c2f2ad615514c8e0c1fc3b43`. Use your own `firmware.sha256` for your build. The manifest verifies installed packages. Check the separately copied Mihomo binary by running its version command after boot.

## 3. Install the intermediate firmware and check the upgrade path

### Before the first flash

1. Export settings in the stock UI. Download the stock firmware for your revision and check the MD5 supplied in the archive. Keep the original and save a separate copy of the extracted firmware as `recovery.bin`.
2. Prepare an Ethernet cable and a computer capable of serving TFTP. [Cudy’s recovery procedure](https://www.cudy.com/en-hk/blogs/faq/how-to-recovery-the-cudy-router-from-openwrt-firmware-to-cudy-official-firmware) uses a LAN port, server address `192.168.1.88` and `recovery.bin`. Keep the computer on DHCP during normal installation. I found the recovery strings in both stock and intermediate images but did not test recovery.
3. Connect directly to a LAN port and ensure stable power. My stock gateway was `192.168.10.1`. In the stock local upgrade page, upload only `cudy_tr3600-v1-sysupgrade_260715.bin`. Stop if the UI reports incompatibility.
4. Wait for the router to reboot and renew the computer’s DHCP lease. My computer obtained a `192.168.1.x` address with gateway `192.168.1.1`. Open LuCI at the actual gateway. Set an administrator password on first login over the trusted wired connection.

### Identify the active slot, target volumes and UBI capacity

**Mac terminal.** Identify your wired interface with `networksetup -listallhardwareports`. My USB adapter was `en8`. Substitute your actual interface and gateway.

```bash
ipconfig getifaddr en8
ipconfig getoption en8 router
ssh root@192.168.1.1
```

**SSH on the intermediate system.** These commands only read state.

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

| Check | Observed on my router |
|---|---|
| Board and release | `cudy,tr3600-v1`, 25.12-SNAPSHOT-CUDY, Linux 6.12.93 |
| Dual boot | `dual_boot` was `Y`, `dual_boot.current_slot=1` |
| Active | `boot_image_slot=1`, `kernel2` and `rootfs2` |
| Upgrade target | `upgrade_image_slot=0`, `kernel` and `rootfs` |
| UBI | 126,976 bytes per logical eraseblock (LEB), 275 free, zero bad blocks |
| Staging | About 243 MiB available in `/tmp`, enough for my image |

**Why check the slot?** In this intermediate firmware, the dual-boot branch at the end of `nand_upgrade_tar()` explicitly sets `dual_boot.current_slot` to 0 and clears `dual_boot.slot_0_invalid`. It hardcodes the destination. Verify that Slot 1 is running before following this path to overwrite Slot 0. Stop if the board, slot, target volumes or upgrade logic differ.

### What the second flash changes

| UBI volumes | After the first flash | After the second flash |
|---|---|---|
| Slot 0 · `kernel` / `rootfs` | Stock system, about to be overwritten | **Custom OpenWrt, active** |
| Slot 1 · `kernel2` / `rootfs2` | **Intermediate firmware, active** | Both volumes remain. Rollback untested. |
| Shared `rootfs_data` | Holds writable data | Recreated, losing old settings |

Even if the old system boots again, it will see a different data volume. Keep your backup off the device.

### Will the 36 MiB image fit?

The `kernel` and `root` members from `tar -tvf` are separate payloads. On this device `nand_upgrade_prepare_ubi()` removes the target volumes and shared `rootfs_data`, then uses `ubimkvol -s` to recreate the kernel and SquashFS volumes at the required sizes. It recreates the data volume last. This allows larger images at the cost of the previous writable data.

Divide each member’s length by the measured usable LEB size and round up **separately**. The overall TAR size includes packaging.

| Slot 0 volume | Old LEBs | Payload bytes | Required LEBs | Additional LEBs |
|---|---:|---:|---:|---:|
| kernel | 30 | 4,538,356 | 36 | 6 |
| rootfs | 245 | 32,880,640 | 259 | 14 |

The increase was **20 LEBs, about 2.42 MiB**. With 275 free LEBs (about 33.3 MiB), there was space even after budgeting for the original data volume. This checks capacity alone. Bootability and recovery still need separate verification.

## 4. Stage, validate and flash the custom build

### Verify both copies

**Mac terminal, new window.** Transfer the exported image over SSH standard input. This works without an SFTP server. The fixed temporary filename is for this example. The command refuses to overwrite an existing file.

```bash
cd "$HOME/tr3600-build/out"
image=openwrt-mediatek-filogic-cudy_tr3600-v1-squashfs-sysupgrade.bin
shasum -a 256 -c firmware.sha256 &&
ssh root@192.168.1.1 'set -C; cat > /tmp/tr3600.bin' < "$image"
cat firmware.sha256
```

**SSH on the intermediate system.** Compare the first command’s digest with the Mac copy. Run the preflight only after they match.

```sh
sha256sum /tmp/tr3600.bin
sysupgrade -T /tmp/tr3600.bin && echo TEST_OK
```

I saw `verifying sysupgrade tar file integrity` and `TEST_OK`. This establishes that the upgrade tool accepted the file. It cannot predict a successful boot. **Stop on a hash mismatch, missing TEST_OK, or a failed slot or capacity check.** Never force the upgrade with `-F`.

### Second flash

The following command writes the new system to flash. The `-n` option discards existing settings. Confirm the recovery files are ready and keep power connected throughout.

```sh
sysupgrade -n /tmp/tr3600.bin
```

The terminal printed `Commencing upgrade. Closing all shell sessions.` followed by `ubus ... Connection failed`. A dropped session alone cannot establish success or failure. I left the power connected, waited for Ethernet and DHCP to recover, then checked the system through its gateway without repeating the write.

Recreating the data volume changed the router’s SSH host key. If SSH warns about a changed identity, verify the physical connection, gateway, device identity and new fingerprint before trusting the key. Keep host-key checks enabled.

### First-boot checks

Set the root password on the new system. Over SSH, check the running kernel, boot slot, volume sizes, packages and radios. These commands leave the proxy stopped if it was disabled.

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

| Check | Result |
|---|---|
| System | OpenWrt 25.12-SNAPSHOT r0-bfcd088, Linux 6.12.122 |
| Boot slot | Slot 0, `kernel` and `rootfs` |
| Recreated volumes | 36 LEBs for kernel and 259 for rootfs, matching the calculation |
| Other slot | `kernel2` and `rootfs2` remained. Rollback untested. |
| Writable space | About 122 MiB free on `/overlay` |
| Plugin and core | OpenClash 0.48.002 installed, Mihomo v1.19.35 executed successfully |
| Radios | Both 2.4 GHz and 5 GHz detected, initially disabled |

The kernel changed from 6.12.93 to 6.12.122, the boot slot switched from 1 to 0, and both volume sizes matched my calculations. Together these checks confirmed the custom image was running with its plugin and core. For any future upgrade, inspect the scripts on the **currently running system**. The intermediate firmware’s slot selection logic applies only to that stage.
