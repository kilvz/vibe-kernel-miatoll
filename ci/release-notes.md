LineageOS 22.2 (Android 15) kernel for Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225 (same as the stock LineageOS kernel), CFI off.

What's in this variant (v1.1.1, includes v1.1.1-lto):
- APatch is pre-patched into the kernel (custom kpimg-android 0.13.9, built with Kilv's signing cert in the trusted-manager table) — root stays after flashing, and the vibe-APatch app detects it; the official APatch keeps working too. No need to re-patch boot.img.
- TTL/HL target enabled (CONFIG_NETFILTER_XT_TARGET_HL) for the tethering TTL fix: `iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64` (and `ip6tables -t mangle -A POSTROUTING -j HL --hl-set 64` for IPv6).
- DroidSpaces: kernel options for containers (20/21 main options enabled; only CFS_BANDWIDTH is missing because of SCHED_WALT — optional, --cpus limit unavailable; CGROUP_NS enabled via patch 03).
- The boot.img file (boot-lto-droidspaces.img) in this release: a ready-to-flash boot.img (stock boot.img + this kernel), can be tested first with `fastboot boot boot-lto-droidspaces.img` without flashing.

Notes:
- DroidSpaces + APatch confirmed working on-device.

How to flash (back up Boot first):
1. Back up the Boot partition in recovery.
2. Flash this zip.
3. Reboot.
4. If anything goes wrong, restore the Boot backup from recovery.

Check DroidSpaces after flashing: DroidSpaces app > Settings > Requirements > Check Requirements.
