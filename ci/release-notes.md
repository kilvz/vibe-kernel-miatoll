EXPERIMENTAL build — not the stable v1.1.1 release. Test carefully, keep a v1.1.1 boot backup as fallback.

LineageOS 22.2 (Android 15) kernel for Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225, CFI off. Same base as v1.1.1-lto-droidspaces-walt-cfs-exp (custom kpimg APatch pre-patched, DroidSpaces, TTL/HL target, SCHED_WALT + CFS_BANDWIDTH together with runtime switch), plus:

- **droidspaces-backports 4.14 series (11 patches)**: pidfd P_PIDFD waitid, CLONE_PIDFD fork hygiene, SO_BINDTOIFINDEX, statx mount-ID + mount_root, utimensat AT_EMPTY_PATH, faccessat2 (439), close_range (436) + arch wire-up, rtnetlink nexthop stub, userns raw socket. Lets DroidSpaces guests boot systemd 258–262 (Arch/Fedora) with container networking. Probe audit: all 11 features were absent on this tree, pidfd_open already present; all 11 apply cleanly, none skipped.
- New mount API (fsopen, 5.2) and owner-mapped bind mounts (5.12) are deliberately NOT backported: weeks of VFS regression risk for RECOMMENDED-only features; DroidSpaces already works around the mount-API gap, owner-mapped only affects unprivileged containers. Those two Requirements lines stay red by design.

Full explanation + test checklist: ci/NOTES-walt-cfs-backports.md and ci/NOTES-walt-cfs-bandwidth.md in the repo (branch walt-cfs-backports).

How to test (back up Boot first):
1. Back up the Boot partition in recovery (v1.1.1 fallback).
2. Optionally test without flashing: `fastboot boot boot-lto-droidspaces-walt-cfs-backports-exp.img`.
3. Flash the zip, reboot, verify APatch root + DroidSpaces Requirements.
4. Boot a systemd 260+ guest (e.g. Arch) in DroidSpaces; check login + networking/DNS.
5. Container with `--cpus=0.5` + CPU burner, 30+ min soak: cap holds ~50%, UI smooth, no freeze; watch dmesg.
6. Any freeze/reboot: restore the v1.1.1 Boot backup and report dmesg/pstore.

CI note: repack fetches the latest miatoll boot.img via the LineageOS API (sha256-verified).
