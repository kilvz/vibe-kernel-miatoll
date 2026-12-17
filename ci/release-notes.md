[Experimental] v1.1.1-lto-droidspaces-walt-cfs-backports-hide414-exp — builtin selinux_hide ported to 4.14 + SELinux BUG_ON hardening + WALT + CFS_BANDWIDTH + droidspaces-backports 4.14, ThinLTO, APatch, DroidSpaces, TTL

EXPERIMENTAL pre-release — not the stable v1.1.1 release. Test carefully, keep a v1.1.1 boot backup as fallback.

## What this build fixes

**Phone panic/reboot when manually restarting a DroidSpaces container** (stop container, start it again by hand; starting on boot was fine).

Proven from pstore on joyeuse (2026-12-17): `kernel BUG at security/selinux/ss/services.c:659`, process `droidspaces`, trace `context_struct_compute_av -> security_compute_av -> avc_has_perm -> selinux_setprocattr -> proc_pid_attr_write`. DroidSpaces writes its SELinux context to `/proc/self/attr/current` on manual start; its type (`droidspacesd`, added later by live sepolicy patching from APatch module rules) has no entry in `type_attr_map_array`, which is sized at policy load. The old code did `BUG_ON(!sattr)` — a userspace-triggerable panic instead of a denial.

Fix (`ci/selinux-type-attr-map-bugon.patch`): both `BUG_ON(!sattr/tattr)` pairs (`context_struct_compute_av` and `security_compute_xperms_decision`) now log a ratelimited warning `SELinux: type X/Y not in type_attr_map, denying` and deny the access. The container either starts (permissive domain) or fails that step cleanly — the phone no longer reboots. The root-cause fix (expanding the map on live sepolicy patch) belongs in APatch/KernelPatch.

Note: the SELinux code is shared across stable and experimental builds, so the bug likely exists in stable v1.1.1 too. This fix lands on the experimental line first for on-device acceptance; stable can follow after it passes.

**kpimg builtin selinux_hide ported to 4.14 (this release):** the pre-patched custom kpimg (KP 0.13.9 base, dual-trust official + Kilv certs, vibe-APatch main `0922f8c`) previously gated builtin selinux_hide to kernels >= 4.19, so it never activated on this 4.14 kernel — the crash redirect came from the `selinux_magisk_access_filter` KPM. This kpimg drops both gates to 4.14, dispatches SELinux state-first calls by `selinux_state` symbol presence instead of kernel version (Android-common 4.14 backported the state argument; vanilla added it in 4.17 — the critical ABI fix), adapts `sidtab_search_core` return type for <5.0, and fails the fops-slot fallback closed on <5.0 (layout-randomized). The added-type guard from the previous release is kept: contexts with types added after the clean snapshot (magisk/droidspacesd) fall through to live policy; normal app contexts still see the clean snapshot, so hiding works. **Condition: disable the `selinux_magisk_access_filter` KPM before testing** — two stacked snapshot redirects is untested and the KPM is the unguarded one that crashed.

## Base

Same as v1.1.1-lto-droidspaces-walt-cfs-backports-exp: LineageOS 22.2 (Android 15) kernel for Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225, CFI off, custom kpimg APatch pre-patched, DroidSpaces, TTL/HL target, SCHED_WALT + CFS_BANDWIDTH together with runtime switch, plus the droidspaces-backports 4.14 series (11 patches: pidfd P_PIDFD waitid, CLONE_PIDFD, SO_BINDTOIFINDEX, statx mount-ID + mount_root, utimensat AT_EMPTY_PATH, faccessat2, close_range + arch wire-up, rtnetlink nexthop stub, userns raw socket). New mount API (fsopen) and owner-mapped bind mounts remain deliberately not backported; those two DroidSpaces Requirements lines stay red by design.

## Assets

| File | Use |
|---|---|
| `boot-lto-droidspaces-walt-cfs-backports-hide414-exp.img` | Ready-to-flash boot.img (latest LineageOS miatoll boot.img, sha256-verified, kernel swapped), or `fastboot boot` to test without flashing |
| `miatoll-lto-droidspaces-walt-cfs-backports-hide414-exp.zip` | AnyKernel3 zip, flash in recovery / Kernel Flasher |

## Acceptance test

1. Back up the Boot partition in recovery (v1.1.1 fallback).
2. **Disable the `selinux_magisk_access_filter` KPM** in APatch, enable builtin **Hide SELinux modification**.
3. Flash the zip (or `fastboot boot` the img first) — or patch boot via vibe-APatch, which downloads the new kpimg from main — reboot, verify APatch root.
4. Check `dmesg` for selinux_hide snapshot-clean / hooks installed, no `-EOPNOTSUPP`. App probe (uid>=10000): `u:r:magisk:s0` and `u:r:droidspacesd:s0` contexts unknown/rejected, status enforcing=1.
5. Start the DroidSpaces container, then **stop and manually start it 10 times**. Pass = no freeze, no reboot, container comes up, root tooling unaffected.
6. Any freeze/reboot: restore the v1.1.1 Boot backup and report dmesg/pstore.

CI note: repack fetches the latest miatoll boot.img via the LineageOS API (sha256-verified).
