[Experimental] v1.1.1-lto-droidspaces-walt-cfs-backports-selinuxfix-exp — SELinux BUG_ON fix + WALT + CFS_BANDWIDTH + droidspaces-backports 4.14, ThinLTO, APatch, DroidSpaces, TTL

EXPERIMENTAL pre-release — not the stable v1.1.1 release. Test carefully, keep a v1.1.1 boot backup as fallback.

## What this build fixes

**Phone panic/reboot when manually restarting a DroidSpaces container** (stop container, start it again by hand; starting on boot was fine).

Proven from pstore on joyeuse (2026-12-17): `kernel BUG at security/selinux/ss/services.c:659`, process `droidspaces`, trace `context_struct_compute_av -> security_compute_av -> avc_has_perm -> selinux_setprocattr -> proc_pid_attr_write`. DroidSpaces writes its SELinux context to `/proc/self/attr/current` on manual start; its type (`droidspacesd`, added later by live sepolicy patching from APatch module rules) has no entry in `type_attr_map_array`, which is sized at policy load. The old code did `BUG_ON(!sattr)` — a userspace-triggerable panic instead of a denial.

Fix (`ci/selinux-type-attr-map-bugon.patch`): both `BUG_ON(!sattr/tattr)` pairs (`context_struct_compute_av` and `security_compute_xperms_decision`) now log a ratelimited warning `SELinux: type X/Y not in type_attr_map, denying` and deny the access. The container either starts (permissive domain) or fails that step cleanly — the phone no longer reboots. The root-cause fix (expanding the map on live sepolicy patch) belongs in APatch/KernelPatch.

Note: the SELinux code is shared across stable and experimental builds, so the bug likely exists in stable v1.1.1 too. This fix lands on the experimental line first for on-device acceptance; stable can follow after it passes.

**kpimg selinux_hide guard (same release):** the pre-patched custom kpimg (KP 0.13.9 base, dual-trust official + Kilv certs, vibe-APatch main `c68e55c`) now checks live context user/role/type and class against the clean snapshot's counts before redirecting `context_struct_compute_av` to the snapshot policydb. Added-type contexts (magisk/droidspacesd) fall through to the live policy instead of indexing the snapshot out of range; normal app contexts still see the clean snapshot, so hiding is kept. Caveat found during this work: the builtin selinux_hide is gated to kernels >= 4.19, so on this 4.14 kernel it does not activate — the redirect in the crash log came from the `selinux_magisk_access_filter` KPM, which has the same snapshot-mixing pattern. The kernel hardening above is what guarantees no panic on 4.14; if the container then fails its setcon step cleanly, disable that KPM (or it needs the same guard).

## Base

Same as v1.1.1-lto-droidspaces-walt-cfs-backports-exp: LineageOS 22.2 (Android 15) kernel for Redmi Note 9 Pro / miatoll (joyeuse, curtana, excalibur, gram), kernel 4.14.336, ThinLTO, clang 19.0.1 r536225, CFI off, custom kpimg APatch pre-patched, DroidSpaces, TTL/HL target, SCHED_WALT + CFS_BANDWIDTH together with runtime switch, plus the droidspaces-backports 4.14 series (11 patches: pidfd P_PIDFD waitid, CLONE_PIDFD, SO_BINDTOIFINDEX, statx mount-ID + mount_root, utimensat AT_EMPTY_PATH, faccessat2, close_range + arch wire-up, rtnetlink nexthop stub, userns raw socket). New mount API (fsopen) and owner-mapped bind mounts remain deliberately not backported; those two DroidSpaces Requirements lines stay red by design.

## Assets

| File | Use |
|---|---|
| `boot-lto-droidspaces-walt-cfs-backports-selinuxfix-exp.img` | Ready-to-flash boot.img (latest LineageOS miatoll boot.img, sha256-verified, kernel swapped), or `fastboot boot` to test without flashing |
| `miatoll-lto-droidspaces-walt-cfs-backports-selinuxfix-exp.zip` | AnyKernel3 zip, flash in recovery / Kernel Flasher |

## Acceptance test

1. Back up the Boot partition in recovery (v1.1.1 fallback).
2. Flash the zip (or `fastboot boot` the img first), reboot, verify APatch root.
3. Start the DroidSpaces container, then **stop and manually start it 10 times**. Pass = no freeze, no reboot, container comes up (or fails cleanly with an error, never a panic).
4. Check `dmesg` for `SELinux: type X/Y not in type_attr_map, denying` — that line confirms the fix path was hit and names the exact type numbers.
5. Any freeze/reboot: restore the v1.1.1 Boot backup and report dmesg/pstore.

CI note: repack fetches the latest miatoll boot.img via the LineageOS API (sha256-verified).
