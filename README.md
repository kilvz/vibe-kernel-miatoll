# vibe-kernel-miatoll

LineageOS 22.2 (Android 15) kernel for the Redmi Note 9 Pro / miatoll
(joyeuse, curtana, excalibur, gram), kernel 4.14.336, built with
ThinLTO on GitHub Actions.

Variants add APatch root, DroidSpaces container support, and a
TTL/HL target for the tethering TTL fix. Two experimental branches
additionally enable SCHED_WALT + CFS_BANDWIDTH together and the
droidspaces-backports 4.14 series.

## Which release should I download?

**Latest stable: the v1.1.1 family** (2026-12-02). Pick by need:

| Need | Release |
|---|---|
| DroidSpaces containers + root | [v1.1.1-lto-droidspaces](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1.1-lto-droidspaces) |
| Root only, stock LineageOS toolchain | [v1.1.1-lto-root](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1.1-lto-root) |
| Root only, main toolchain | [v1.1.1-lto](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1.1-lto) |
| Clean kernel, patch it yourself with APatch | [v1.1-lto-droidspaces-nopatch](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1-lto-droidspaces-nopatch) |

**Experimental** (marked pre-release on GitHub; test carefully, keep
a v1.1.1 boot backup as fallback):

| Experiment | Release |
|---|---|
| SCHED_WALT + CFS_BANDWIDTH (`--cpus` limit, 21/21 DroidSpaces requirements) | [v1.1.1-lto-droidspaces-walt-cfs-exp](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1.1-lto-droidspaces-walt-cfs-exp) |
| Above + droidspaces-backports 4.14 (systemd 258–262 guests) | [v1.1.1-lto-droidspaces-walt-cfs-backports-exp](https://github.com/kilvz/vibe-kernel-miatoll/releases/tag/v1.1.1-lto-droidspaces-walt-cfs-backports-exp) |

Older v1.1 / v1.0 releases are kept for reference and marked
**[Superseded]** — prefer v1.1.1. Note: v1.1/v1.0 pre-patched images
use the stock kpimg and trust the official APatch app only;
v1.1.1 uses a custom kpimg that also trusts
[vibe-APatch](https://github.com/kilvz/vibe-APatch).

## Variants and branches

All variants are built from the stock LineageOS kernel (4.14.336)
with ThinLTO and CFI off (required for APatch).

| Variant | Branch | Latest release | What you get |
|---|---|---|---|
| **Main** | `main` | v1.1.1-lto | Stock kernel (clang r530567), APatch pre-patched (custom kpimg-android 0.13.9) + TTL/HL target. Root survives flashing; no re-patch needed. Pre-patch on this variant is untested on-device — test with `fastboot boot` first. |
| **Root** | `root` | v1.1.1-lto-root | Stock kernel, clang r536225 (same as stock LineageOS), APatch pre-patched (custom kpimg) + TTL/HL target. The pre-patch hung at the Mi logo once (2026-11-17) — test with `fastboot boot` first. |
| **DroidSpaces** | `droidspaces` | v1.1.1-lto-droidspaces | Everything in Root + DroidSpaces container support (namespaces, cgroups, seccomp, NAT, overlayfs, user namespaces + the non-GKI cgroup patch). 20/21 key options: CFS_BANDWIDTH is blocked by Qualcomm's SCHED_WALT in the stable build (optional; `--cpus` limit unavailable). DroidSpaces + APatch confirmed working on-device. |
| **DroidSpaces (no patch)** | `droidspaces-nopatch` | v1.1-lto-droidspaces-nopatch | DroidSpaces variant WITHOUT the APatch pre-patch — clean kernel, patch it yourself with the APatch app. |
| **Experimental: WALT + CFS** | `walt-cfs-bandwidth` | v1.1.1-lto-droidspaces-walt-cfs-exp | DroidSpaces variant + SCHED_WALT and CFS_BANDWIDTH together (see below). |
| **Experimental: + backports** | `walt-cfs-backports` | v1.1.1-lto-droidspaces-walt-cfs-backports-exp | Above + the 11-patch droidspaces-backports 4.14 series (see below). |

## Experimental branches

### SCHED_WALT + CFS_BANDWIDTH (`walt-cfs-bandwidth`)

Stable DroidSpaces builds miss one option: `CONFIG_CFS_BANDWIDTH`
(the hard `--cpus` container limit) is blocked by Qualcomm's
SCHED_WALT scheduler. This tree already carries Qualcomm's
throttled-stats adaptation in `fair.c` (throttled demand is
frozen/removed from WALT signals and restored on unthrottle) — it
was simply compiled out by a Kconfig exclusion.
`ci/walt-cfs-bandwidth.patch` drops that one dependency line, so
both run together and DroidSpaces Requirements reach 21/21.

Runtime switch, three modes, no reboot: WALT only (stock), CFS
only, or both adapted — via
`/proc/sys/kernel/sched_use_walt_cpu_util` +
`sched_use_walt_task_util` and per-container `cpu.cfs_quota_us`.
Switch under light load. Full explanation and test checklist:
[`ci/NOTES-walt-cfs-bandwidth.md`](ci/NOTES-walt-cfs-bandwidth.md)
(on the `walt-cfs-bandwidth` branch).

Risk: that CAF code path was compiled out for years on miatoll.
Soak-test (container `--cpus=0.5` + CPU burner, 30+ min) before
daily use; any freeze → restore the v1.1.1 boot backup.

### droidspaces-backports 4.14 (`walt-cfs-backports`)

Adds the 11-patch
[droidspaces-backports](https://github.com/Droidspaces/droidspaces-backports)
4.14 series (pidfd P_PIDFD waitid, CLONE_PIDFD, SO_BINDTOIFINDEX,
statx mount-ID/mount_root, utimensat AT_EMPTY_PATH, faccessat2,
close_range + arch wire-up, rtnetlink nexthop stub, userns raw
socket) so DroidSpaces guests can boot systemd 258–262
(Arch/Fedora) with container networking. All 11 apply cleanly;
`pidfd_open` was already present on this tree.

New mount API (fsopen, kernel 5.2) and owner-mapped bind mounts
(5.12) are deliberately **not** backported: weeks of VFS regression
risk for RECOMMENDED-only features. Those two DroidSpaces
Requirements lines stay red by design. Details:
[`ci/NOTES-walt-cfs-backports.md`](ci/NOTES-walt-cfs-backports.md)
(on the `walt-cfs-backports` branch).

## Changelog

Each release page carries its own notes in a standard format
(status, base, features, assets, install/test steps). Summary:

- **v1.1.1 family** (2026-12-02) — same as v1.1, but pre-patched
  with the **custom kpimg** (Kilv's signing cert in the
  trusted-manager table): both the official APatch and vibe-APatch
  detect root. This is the latest stable.
- **v1.1 family** (2026-12-01) — TTL/HL target
  (`CONFIG_NETFILTER_XT_TARGET_HL`, `ci/ttl.config`) for the
  tethering fix, APatch pre-patched with the stock kpimg-android
  0.13.9, CFI/SCS off. Plus the `-nopatch` clean-kernel variant.
- **v1.0 family** (2026-11-16) — the base builds: ThinLTO stock
  kernel; `-root` adds clang r536225 + CFI off (not pre-patched);
  `-droidspaces` adds the DroidSpaces kernel support from the
  Droidspaces-OSS non-GKI guide (required options merged from
  `ci/droidspaces.config`, non-GKI cgroup file-prefix patch
  `ci/droidspaces-02-cgroup-prefix.patch`, missing `CONFIG_CGROUP_NS`
  Kconfig entry added by `ci/droidspaces-03-cgroup-ns-kconfig.patch`).
  The guide's patch 01 (xt_qtaguid panic fix) is intentionally
  skipped: `net/netfilter/xt_qtaguid.c` does not exist in this tree.
  `CONFIG_FW_LOADER_COMPRESS` (added in 5.3) cannot take effect on
  4.14 and is ignored by the build.

## Assets in each release

- `miatoll-*.zip` — AnyKernel3 flashable zip (kernel only); flash
  from recovery.
- `boot-*.img` — ready-to-flash boot.img (stock boot.img + this
  kernel); test without flashing via `fastboot boot boot-*.img`,
  or flash it directly.

## Flash

1. Back up the Boot partition in recovery first.
2. Optionally test first: `fastboot boot boot-*.img`.
3. Flash the zip from recovery (replaces only the kernel Image),
   then reboot.
4. Pre-patched variants: root survives flashing — keep the APatch
   manager app installed, no re-patch needed. `-nopatch`: patch the
   boot.img with the APatch app yourself, then flash the result.
5. Revert: restore the Boot backup from recovery.

Warnings:

- Main/Root pre-patch: untested on Main; Root hung at the Mi logo
  once (2026-11-17). Always `fastboot boot` test first.
- Experimental builds: keep a v1.1.1 boot backup; soak-test before
  daily use; report dmesg/pstore on any freeze.
- Do not install a custom-kpimg kernel through the official APatch
  app's patch flow — it re-patches with the stock kpimg and removes
  vibe-APatch trust. Flash the zip/boot.img as-is.

## DroidSpaces check (DroidSpaces variants)

After flashing: DroidSpaces app → Settings → Requirements → Check
Requirements. Stable: all pass except CFS_BANDWIDTH (known gap).
WALT+CFS experimental: 21/21. Backports experimental: same, except
new mount API and owner-mapped mounts stay red by design
(RECOMMENDED only).

## Build

Push to a branch (paths `ci/**`), or run the workflow manually
(Actions → Run workflow, pick the branch). Each branch builds its
own variant: the workflow clones the LineageOS kernel
(lineage-22.2), applies the branch's `ci/` patches and config
fragments, builds with the stock `miatoll_defconfig` (ThinLTO on),
pre-patches with APatch (custom kpimg since v1.1.1), repacks a
boot.img (latest miatoll boot.img fetched via the LineageOS API,
sha256-verified), and publishes the AnyKernel3 zip + boot.img as a
release.

The ThinLTO final link needs ~16 GB RAM, which is why release
builds run on GitHub Actions. A local compile on a 12-core machine
with ccache takes ~7 minutes end-to-end and is used for
pre-release verification; CI remains the release path.

## Repository layout

- `.github/workflows/build-kernel.yml` — the CI build (per branch).
- `ci/anykernel.sh` — AnyKernel3 flash script (kernel only).
- `ci/apatch-compat.config` — CFI off (all branches; APatch
  requirement).
- `ci/ttl.config` — TTL/HL target for the tethering fix.
- `ci/droidspaces.config` — DroidSpaces config fragment
  (droidspaces-based branches).
- `ci/droidspaces-02-cgroup-prefix.patch` — non-GKI cgroup patch.
- `ci/droidspaces-03-cgroup-ns-kconfig.patch` — adds the missing
  `CONFIG_CGROUP_NS` Kconfig entry.
- `ci/walt-cfs-bandwidth.patch` + `ci/NOTES-walt-cfs-bandwidth.md` —
  experimental WALT+CFS (experimental branches).
- `ci/backports-4.14-00*.patch` + `ci/NOTES-walt-cfs-backports.md` —
  experimental backports series (`walt-cfs-backports` branch).
- `ci/release-notes.md` — release-notes template used by CI.

## Status

- Stable v1.1.1: DroidSpaces + APatch confirmed working on-device.
- Experimental WALT+CFS and backports builds: built and verified in
  CI (ikconfig, APatch patch, boot.img repack); on-device soak test
  in progress — not yet daily-driver proven.
