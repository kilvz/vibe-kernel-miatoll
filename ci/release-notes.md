EXPERIMENTAL build — not the stable v1.1.1 release. Test carefully, keep a v1.1.1 boot backup as fallback.

LineageOS 22.2 (Android 15) kernel for Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225, CFI off. Same base as v1.1.1-lto-droidspaces (custom kpimg APatch pre-patched, DroidSpaces, TTL/HL target), plus:

- **SCHED_WALT + CFS_BANDWIDTH together**: ci/walt-cfs-bandwidth.patch drops the `depends on !SCHED_WALT` Kconfig exclusion. This tree already carries Qualcomm's throttled-stats adaptation in fair.c (throttled demand frozen/removed from WALT signals, restored on unthrottle), so DroidSpaces gets the hard `--cpus` limit (21/21 requirements) while Qualcomm WALT stays on. That code path was compiled out for years on miatoll — untested, soak test required.
- Runtime switch, three modes, no reboot: WALT only (stock), CFS only, or both adapted — via `/proc/sys/kernel/sched_use_walt_cpu_util` + `sched_use_walt_task_util` and per-container `cpu.cfs_quota_us`. Full explanation + test checklist: ci/NOTES-walt-cfs-bandwidth.md in the repo (branch walt-cfs-bandwidth).

How to test (back up Boot first):
1. Back up the Boot partition in recovery (v1.1.1 fallback).
2. Optionally test without flashing: `fastboot boot boot-lto-droidspaces-walt-cfs-exp.img`.
3. Flash the zip, reboot, verify APatch root + DroidSpaces Requirements 21/21.
4. Container with `--cpus=0.5` + CPU burner, 30+ min soak: cap holds ~50%, UI smooth, no freeze; watch dmesg.
5. Any freeze/reboot: restore the v1.1.1 Boot backup and report dmesg/pstore.

CI note: repack fetches the latest miatoll boot.img via the LineageOS API (sha256-verified); the pinned 20261116 nightly rotated off the mirror.
