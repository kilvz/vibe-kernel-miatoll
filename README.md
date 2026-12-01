# vibe-kernel-miatoll

LineageOS 22.2 kernel for the Redmi Note 9 Pro (joyeuse / miatoll),
built with ThinLTO on GitHub Actions.

## Why this exists

LineageOS 22.2 kernel for the Redmi Note 9 Pro, with APatch and
DroidSpaces variants.

## Variants — three builds

All three are built from the stock LineageOS kernel (4.14.336) with
ThinLTO. Pick one:

| Variant | Branch | Release | What you get |
|---|---|---|---|
| **Main** | `main` | [v1.1-lto](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1-lto) | Stock kernel (clang r530567), ThinLTO, CFI off, APatch pre-patched (kpimg-android 0.13.9) + TTL/HL target for the tethering fix. Root survives flashing; no re-patch needed. Pre-patch on this variant is untested on-device — test with `fastboot boot` first. |
| **Root** | `root` | [v1.1-lto-root](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1-lto-root) | Stock kernel, built with clang r536225 (same as stock LineageOS) and CFI off, APatch pre-patched (kpimg-android 0.13.9) + TTL/HL target. Root survives flashing; no re-patch needed. Pre-patch on this variant hung at the Mi logo once (2026-11-17) — test with `fastboot boot` first. |
| **DroidSpaces** | `droidspaces` | [v1.1-lto-droidspaces](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1-lto-droidspaces) | Everything in Root + full DroidSpaces container support (namespaces, cgroups, seccomp, NAT, overlayfs, user namespaces + the non-GKI cgroup patch) + APatch pre-patched (kpimg-android 0.13.9) + TTL/HL target. Root survives flashing; no re-patch needed. One guide option could not be enabled (see changelog): CFS_BANDWIDTH (blocked by Qualcomm's SCHED_WALT). |

## Changelog

Each release page carries its own changelog:

- **v1.1-lto** — everything in v1.0-lto, plus the TTL/HL target
  (`CONFIG_NETFILTER_XT_TARGET_HL`, `ci/ttl.config`) for the
  tethering TTL fix, plus APatch pre-patched (kpimg-android 0.13.9,
  latest KernelPatch release). CFI/SCS off (required for APatch).
  Pre-patch on this variant is untested on-device.
- **v1.1-lto-root** — everything in v1.1-lto, built with clang
  r536225 (stock LineageOS toolchain). APatch pre-patch restored
  (it was removed 2026-11-17 after pre-patched builds hung at the
  Mi logo — test with `fastboot boot` first).
- **v1.1-lto-droidspaces** — everything in v1.1-lto-root, plus the
  TTL/HL target and the DroidSpaces kernel support (see v1.0 entry).
- **v1.0-lto** — the base build: stock kernel, ThinLTO ON, stock
  `vendor/xiaomi/miatoll_defconfig`, clang r530567.
- **v1.0-lto-root** — everything in v1.0-lto, built with clang
  r536225 (stock LineageOS toolchain) + CFI off, for APatch
  compatibility. NOT pre-patched: patch the released boot.img with
  the APatch app.
- **v1.0-lto-droidspaces** — everything in v1.0-lto-root, plus the
  DroidSpaces kernel support from the Droidspaces-OSS non-GKI guide
  (kernels 3.18–4.19; miatoll is 4.14): the required options merged
  from `ci/droidspaces.config` (namespaces, cgroups, seccomp,
  netfilter/NAT, overlayfs, user namespaces, UFW/Fail2Ban firewall
  options) and the non-GKI cgroup file-prefix patch
  (`ci/droidspaces-02-cgroup-prefix.patch`). The guide's patch 01
  (xt_qtaguid panic fix) is intentionally skipped:
  `net/netfilter/xt_qtaguid.c` does not exist in this tree (the
  driver was removed), so the panic it fixes cannot occur. One
  option in the fragment cannot take effect on 4.14
  (`CONFIG_FW_LOADER_COMPRESS`, added in 5.3) — the build warns
  about it and ignores it. One more option could not be enabled
  at all, verified from the config extracted from the built Image
  (20 of 21 key options `=y`): `CONFIG_CFS_BANDWIDTH` is blocked
  by `CONFIG_SCHED_WALT` (Qualcomm's scheduler — the `--cpus`
  limit is unavailable). It is optional per the guide.
  `CONFIG_CGROUP_NS` is enabled — the Kconfig entry was missing
  from this 4.14 tree, so `ci/droidspaces-03-cgroup-ns-kconfig.patch`
  adds it.

## Files

- `.github/workflows/build-kernel.yml` — the CI build (ThinLTO ON).
  Each branch builds its own variant; the workflow triggers on push
  to its branch and on manual dispatch.
- `ci/anykernel.sh` — the AnyKernel3 flash script (kernel only).
- `ci/droidspaces.config` — DroidSpaces config fragment (droidspaces
  branch only).
- `ci/droidspaces-02-cgroup-prefix.patch` — DroidSpaces non-GKI
  cgroup patch (droidspaces branch only).
- `ci/droidspaces-03-cgroup-ns-kconfig.patch` — adds the missing
  `CONFIG_CGROUP_NS` Kconfig entry (droidspaces branch only).
- `ci/apatch-compat.config` — CFI off (all branches since v1.1;
  required for the APatch pre-patch).
- `ci/ttl.config` — TTL/HL target for the tethering fix (all
  branches since v1.1).

## Build

Push to a branch, or run the workflow manually (Actions → Run
workflow, pick the branch). The workflow clones the LineageOS kernel
(lineage-22.2 branch tip), applies the DroidSpaces patch and config
on the droidspaces branch, builds with the stock `miatoll_defconfig`
(ThinLTO already on), merges the APatch-compat and TTL fragments,
pre-patches the kernel with APatch (kpimg-android 0.13.9), and
uploads the AnyKernel3 zip as an artifact.

The ThinLTO final link needs ~16 GB RAM, which is why the build
runs on GitHub (a standard runner) instead of a small VM.

## Flash

Back up the Boot partition in recovery first. Flash the zip from
recovery (it replaces only the kernel Image), then reboot.

All three variants (v1.1) are APatch pre-patched: root survives
flashing. Keep the APatch manager app installed.

- **Main (v1.1-lto) and Root (v1.1-lto-root):** the APatch
  pre-patch is new/untested on these variants — test with
  `fastboot boot boot-lto.img` (or `boot-lto-root.img`) before
  flashing for real. The root pre-patch hung at the Mi logo once
  (2026-11-17).
- **DroidSpaces (v1.1-lto-droidspaces):** APatch pre-patched,
  root survives flashing. Keep the APatch manager app installed.

Revert: restore the Boot backup from recovery.

## DroidSpaces check (droidspaces variant only)

After flashing, open the DroidSpaces app → Settings → Requirements →
Check Requirements. The must-have and recommended items should pass,
except the one known gap (CFS_BANDWIDTH, see the
changelog above).

## Status

DroidSpaces + APatch are confirmed working on-device.
