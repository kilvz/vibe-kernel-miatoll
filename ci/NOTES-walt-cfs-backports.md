# EXPERIMENTAL: WALT + CFS_BANDWIDTH + droidspaces-backports 4.14

Branch `walt-cfs-backports`, based on `walt-cfs-bandwidth`
(v1.1.1 + SCHED_WALT/CFS_BANDWIDTH coexistence, see
ci/NOTES-walt-cfs-bandwidth.md). Stable v1.1/v1.1.1 and the
walt-cfs-exp release untouched.

## Why

DroidSpaces Requirements Check on the walt-cfs-exp kernel showed
two RECOMMENDED features missing: new mount API (fsopen, kernel
5.2) and owner-mapped bind mounts (idmapped mounts, kernel 5.12).
Backporting either VFS subsystem to 4.14 is weeks of regression
risk for recommended-only features; DroidSpaces already works
around the mount-API gap for systemd guests, and owner-mapped
mounts only matter for unprivileged containers. Not backported.

Instead this branch applies the droidspaces-backports 4.14
series (Droidspaces/droidspaces-backports, kernel-4.14-series):
11 small backports that let a DroidSpaces guest boot systemd
258-262 on a 4.14 kernel. Kilv approved processing/building
these patches 2026-12-17.

## Probe audit (miatoll lineage-22.2 @803b558, kernel 4.14.336)

tools/probe-kernel.sh before: pidfd_open yes (Android pidfd
backport already present, so the separate pidfd series is NOT
needed), statx yes, cgroup_events_frozen yes; all 11 series
features no. After applying: waitid_P_PIDFD, SO_BINDTOIFINDEX,
STATX_MNT_ID, STATX_ATTR_MOUNT_ROOT, utimensat_AT_EMPTY_PATH,
faccessat2, close_range, nexthop_RTNLGRP, userns_raw_socket,
selinux_nexthop_rows all yes.

All 11 patches apply cleanly in order on top of the existing
ci patches (droidspaces-02, droidspaces-03, walt-cfs-bandwidth).
No hand edits, no skipped patches:

1. 0001 pidfd: add P_PIDFD to waitid (mainline 5.4). Required:
   without it every systemd service spawn fails ENOSYS.
2. 0002 fork: don't check parent_tidptr with CLONE_PIDFD (5.3).
   Hygiene.
3. 0003 net: SO_BINDTOIFINDEX sockopt (5.1). Required for
   container networking (resolved/DHCP bind).
4. 0004 statx: mount ID (5.8). systemd 260+ mount setup.
5. 0005 statx: mount_root (5.8). Same.
6. 0006 utimensat AT_EMPTY_PATH (5.8). udev/tar importer.
7. 0007 vfs: faccessat2 syscall 439 (5.8). systemd 260+ paths.
8. 0008 open: close_range (5.9). systemd 260+ forked processes.
9. 0009 arch: wire up close_range syscall 436.
10. 0010 rtnetlink: accept nexthop message types/multicast
    (original stub). Required: networkd startup/DHCP.
11. 0011 net: let userns root open raw IPv4/IPv6 sockets.
    Unprivileged containers only (networkd/iptables).

Patches are stored verbatim as ci/backports-4.14-00*.patch and
applied by the workflow in filename order.

## Residual risk

New syscalls (faccessat2 439, close_range 436) and sockopt/statx
extensions are additive. Patch 11 relaxes a raw-socket check to
mainline's userns check. Patch 10 moves the SELinux nlmsgtab
BUILD_BUG_ON; a wrong value fails at LTO link time, so a green
build covers it. On-device soak still required: this stacks on
the untested WALT+CFS throttled-stats path.

## On-device test checklist

1. Back up current boot (v1.1.1 or walt-cfs-exp) as fallback.
   Optionally `fastboot boot` the boot.img first.
2. Boot: APatch root OK, touch OK, DroidSpaces Requirements
   check (mount API + owner-mapped still red by design, rest
   green), ikconfig SCHED_WALT=y + CFS_BANDWIDTH=y.
3. DroidSpaces guest with systemd 260+ (e.g. Arch) boots to
   login; networking/DNS inside container works.
4. Container `--cpus=0.5` CPU burner 30+ min soak (mode 3,
   both adapted): cap ~50%, UI smooth, no freeze; dmesg clean.
5. Any freeze/reboot: restore fallback boot, report dmesg/pstore.
