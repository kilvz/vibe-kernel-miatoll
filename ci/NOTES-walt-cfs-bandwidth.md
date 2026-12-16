# EXPERIMENTAL: SCHED_WALT + CFS_BANDWIDTH together

Branch `walt-cfs-bandwidth`, based on `droidspaces` (v1.1.1: custom
kpimg APatch + DroidSpaces + TTL). Stable v1.1/v1.1.1 untouched.

## The conflict

CFS bandwidth throttling dequeues a whole cgroup hierarchy when it
exhausts its quota: tasks stay runnable but leave every runqueue until
the next period, then re-enqueue in a burst. Qualcomm WALT tracks
per-task demand in 20ms windows through enqueue/dequeue/tick events
and feeds placement, schedutil frequency, core control and boost.
Throttled-but-runnable tasks break WALT's assumption that runnable
tasks are window-tracked: demand history goes stale, the unthrottle
burst looks like a false demand spike, and cluster demand sums miss
throttled load. CAF therefore forbids the combination in Kconfig
(`CFS_BANDWIDTH depends on !SCHED_WALT`), which silently dropped
`CONFIG_CFS_BANDWIDTH=y` from ci/droidspaces.config (20/21 options,
no hard Docker/DroidSpaces `--cpus` limit).

## The adaptation (already in this tree)

This LineageOS/CAF 4.14 tree already carries Qualcomm's
throttled-stats handling, guarded by
`#if defined(CONFIG_SCHED_WALT) && defined(CONFIG_CFS_BANDWIDTH)` in
kernel/sched/fair.c: `walt_inc/dec_throttled_cfs_rq_stats` remove a
throttled cfs_rq's contribution from parent/rq WALT stats (incl.
`walt_fixup_cum_window_demand`), throttle freezes hierarchy runnable
averages, unthrottle restores the frozen contribution. Demand
freeze/restore is implemented; it was simply compiled out.

ci/walt-cfs-bandwidth.patch therefore only drops the
`depends on !SCHED_WALT` line (with an explanatory comment). No
fair.c/walt.c changes unless CI surfaces compile errors.

Residual risk: that code path has been compiled out for years on
miatoll. Possible stale demand after long throttle, unthrottle burst
boost, load-balance/core_ctl interaction with throttled hierarchies.
On-device soak test required before daily use.

## Runtime switch — three modes, no reboot

Knobs:
- `/proc/sys/kernel/sched_use_walt_cpu_util` and
  `sched_use_walt_task_util` (default 1): gate WALT util signals for
  frequency (schedutil) and task placement. Signal-level off is
  consistent; WALT accounting keeps running in the background.
  (Verify exact /proc/sys/kernel names on device.)
- Per-container `cpu.cfs_quota_us` / `cpu.cfs_period_us`
  (`-1` = unlimited = bandwidth off). DroidSpaces/Docker `--cpus`
  sets these.

Modes:
1. WALT only (stock): use_walt_*=1, quota=-1.
2. CFS only: use_walt_*=0 (PELT/schedutil stock signals), quota set.
3. Both adapted: use_walt_*=1, quota set. Throttled demand
   frozen/removed by the CAF adaptation above.

Switch use_walt_* under light load; expect a brief freq/placement
transition. Quota changes under load are normal cgroup operation.
Do not toggle rapidly. There is deliberately no walt_disabled sysctl:
gating WALT accounting mid-flight risks inconsistent ravg/rq sums.

## On-device test checklist

1. Back up current boot (v1.1.1) — fallback. Flash experimental zip
   (or `fastboot boot` the boot.img first).
2. Boot: uname, ikconfig/`/proc/config.gz` shows CONFIG_SCHED_WALT=y
   AND CONFIG_CFS_BANDWIDTH=y, APatch root OK, touch OK,
   DroidSpaces starts, Requirements check now 21/21.
3. Mode 3: container `--cpus=0.5`, CPU burner inside; verify cap
   ~50% (top/docker stats), UI smooth, 30+ min soak, no freeze.
4. dmesg/logcat: sched warnings, WALT/core_ctl errors, watchdog.
5. Frequency behavior + battery drain sanity, throttled vs not.
6. Mode 2 then Mode 1 transitions; no hang.
7. Any freeze/reboot: restore v1.1.1 boot, report dmesg/pstore.
