---
name: tr3600-openwrt
description: Build OpenWrt with OpenClash for the Cudy TR3600 V1 (R126), check image and UBI slot compatibility, and guide authorized installation or first-boot verification. Use for this board and the Cudy intermediate firmware workflow.
---

# Cudy TR3600 V1 OpenWrt

Respond in the user's language. Identify the requested endpoint first: build only, inspect an image, inspect a live device, install, or verify. Start at the matching stage. A build requires no router access. A request for advice or a preflight is not permission to flash.

For the full commands and pinned dependencies, read the [English build guide](https://github.com/ihugang/tr3600-openwrt/blob/main/README.md), or the matching repository README when available. Treat commands and sample addresses as reference material. Review the actual scripts and image before use. Never collect secrets in chat, print credentials, or publish backups, private keys, or subscriptions.

## Build or inspect

- For the documented build, use guide sections 1–2. Record the source commit, device patch digest, feeds, config seed, plugin and core version. Use a clean, case-sensitive Linux workspace and an unprivileged builder. Avoid overwriting an existing checkout or Docker volume.
- Confirm the target is mediatek/filogic and the profile is cudy_tr3600-v1. Check whether the target already exists before applying PR 24596. Do not stack the vendor DTS/UBI patch on the community port by default. Stop on a mismatched digest or patch conflict.
- Verify the ARM64 Mihomo download before installing it as executable files/etc/openclash/core/clash_meta. Check the resolved config and manifest for LuCI, OpenClash, dnsmasq-full, TUN, nft-tproxy and nft-socket. The manifest cannot prove the separately copied core is present. Inspect the SquashFS or mark core verification pending.
- On a killed compiler, check cgroup memory events before reducing parallelism. For nested Rust/LLVM builds, use available CPU IDs with taskset. Preserve successful work. Report the current phase, never extrapolate whole-build progress from a Ninja counter.
- Identify the board-specific squashfs-sysupgrade.bin. Check its checksum and inspect the archive without executing its contents. Expect one sysupgrade-cudy_tr3600-v1 directory with CONTROL and nonempty kernel and root members. Record exact payload lengths and SHA-256. Reject other devices, initramfs images and configuration backups. For build-only work, return the artifacts and stop.

## Stage 1 — stock to Cudy intermediate

Confirm the physical hardware revision V1.0/R126, current firmware, management endpoint, direct LAN cable, stable power, saved settings and access to the matching stock recovery image. Review Cudy's recovery instructions before a write. A retained slot does not guarantee recovery.

For an installation request, summarize the device, exact intermediate file and risks before the first write. Obtain explicit authorization for that write if not already granted. Use the stock UI with the official intermediate image for this board. Stop on any compatibility warning. Never submit the custom image directly to stock. After reboot rediscover the wired gateway and verify device identity. If already running the intermediate image, skip this write. For a different running system, inspect its upgrade logic separately.

## Stage 2 — read-only checks before custom firmware

If starting here, confirm the physical revision, wired connection, stable power, backup and recovery readiness from Stage 1 before any flash. Use authorized SSH with host verification. Read the following on the intermediate system. Filter output before sharing it.

```sh
ubus call system board
cat /proc/cmdline /proc/mtd
cat /sys/module/boot_param/parameters/dual_boot
fw_printenv | grep '^dual_boot'
ubinfo -a
df -h /tmp
grep -nE 'nand_do_upgrade|nand_do_platform_check' /lib/upgrade/platform.sh
grep -nE 'CI_KERNPART|CI_ROOTPART|ubirmvol|ubimkvol|dual_boot' /lib/upgrade/nand.sh
```

Read the surrounding functions. This path requires cudy,tr3600-v1, dual boot enabled, active Slot 1 (kernel2/rootfs2), upgrade Slot 0 (kernel/rootfs), consistent boot environment and matching UBI layout. The observed intermediate script explicitly selects Slot 0 and recreates shared rootfs_data. Stop if evidence is missing, inconsistent, or points to the running slot. Never force a slot, modify boot variables manually, or bypass an image check.

Calculate each required volume as ceil(member_bytes / usable_LEB_bytes). Compare the sum with existing target LEBs plus available LEBs. Preserve the data volume budget and any platform reservations. Never count the other slot or environment volume as free. Example: 4,538,356 and 32,880,640 bytes at 126,976 bytes/LEB need 36 and 259 blocks. Replacing 30 and 245 costs 20 more. Use live values. Stop if capacity or temporary storage is insufficient.

When staging is authorized, transfer the file to a fresh path in /tmp. Compare its hash with the verified local file and require exit status zero from sysupgrade -T on exactly that file. For preflight only, remove your temporary upload and report the result. A successful test cannot establish bootability.

## Commit and verify

Before writing, report the verified device, source and target slot, image digest, capacity and test result. Explain that this overwrites Slot 0, erases shared settings and disconnects clients. Require explicit authorization covering this specific second write. Recheck identity, active slot and staged digest immediately before executing sysupgrade -n on the tested path once. Never use -F. If disconnected, wait for reboot and check the gateway. Do not retry a write, power cycle or initiate recovery based on an SSH error.

Verify identity before trusting any new SSH host key. Follow guide section 4 to check the running release, kernel, slot, UBI sizes, overlay space, package versions, core execution and radio detection. If access fails, report the last confirmed state and obtain evidence before recovery. Report retained volumes separately from tested rollback. Leave passwords, Wi-Fi, subscriptions and routing unchanged unless requested.
