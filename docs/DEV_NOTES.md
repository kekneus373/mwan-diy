# Multi-WAN Failover for OpenWRT — Complete Debugging Path

*A consolidated summary of the full development journey behind the DIY multi-WAN failover script (project log: [DEV_NOTES.md](https://gist.github.com/kekneus373/fffd6cc42a0aca9c5697016f0baaede3)).*

---

## Project Background

- **Goal:** Automatic failover between two WAN connections (eth1 = primary, eth2 = backup) on OpenWRT 25.12 snapshot, where **mwan3 is effectively unmaintained** and was ruled out early.
- **Problem to solve:** OpenWRT binds to whichever WAN gets a DHCP lease first and never re-evaluates — if that WAN dies, the router stays dead offline even with a healthy backup sitting idle.
- **Approach:** A Bash monitoring script with ICMP health checks, UCI-based interface control, and later a procd init service for startup management.

---

## Phase 1 — Initial Design & First Bug Batch

**Design decisions made up front:**
- Health checks via ICMP pings (initially to 8.8.8.8 only, `-I` to pin the interface)
- Failover by disabling/enabling the *logical* interfaces (`wan_primary` / `wan_backup`) through UCI + `ifdown`/`ifup`, instead of the sledgehammer `service network restart`
- 2-failure threshold, 90-second cooldown, DNS refresh (resolv/odhcp6c), init.d instructions
- Noted: the OpenVPN *server* auto-recovers, but client tunnels may drop on failover

**First ShellCheck round fixes:**
- Removed unused `CHECK_INTERVAL` and a leftover `gw` variable
- Split combined `local gw=$(...)` / `local iface=$(...)` declarations (**SC2155**)
- Fixed `PRIORITY_WLAN` → `PRIORITY_WAN` typo in the `restore_primary` log message

---

## Phase 2 — All Pings Failing Instantly

**Symptom:** The script "ran," but every ping failed immediately — logs filled with `Primary transient failure (count: 1/2)`.

**Root causes & fixes:**
- `timeout` isn't available in busybox → removed
- Single ping target was a single point of failure → expanded to **3 targets**: 8.8.8.8, 1.1.1.1, 208.67.222.222
- Ping result treated as truth even when the interface had no IP → added an **IP-assignment check before pinging**
- Threshold raised from 2 → **3** consecutive failures (`CONSECUTIVE_FAILURES_REQUIRED`)
- Added `INITIAL_DELAY=30s` to let DHCP settle before judging the link
- Cooldown raised 90s → 120s, sleeps after `ifup`/`ifdown`, verbose per-target debug logging

**Milestone:** User renamed logical interfaces to `wan` / `wan2` in their own edit; that became the canonical naming.

---

## Phase 3 — State-Awareness & Timing Bugs

Three logic bugs surfaced once the script survived long enough to misbehave:

**Bug A — Testing the dead:** Health checks kept running even when the interface was physically down, and the *backup* was tested while it was soft-disabled → spurious **"CRITICAL: Both WANs unreachable"**.
*Fix:* call `ensure_backup_enabled()` before testing backup; clearer `✗ LINK DOWN` messaging.

**Bug B — Timing drift:** Each check took real time, so the actual cycle (~75s) overlapped `sleep CHECK_INTERVAL`, drifting badly.
*Fix:* `sleep_remaining = CHECK_INTERVAL − cycle_duration`.

**Bug C — Redundant failover:** Logs showed `FAILOVER INITIATED` while already routed via eth2 — no concept of current state.
*Fix:* new `check_current_state()` returning `PRIMARY_ACTIVE` / `BACKUP_ACTIVE` / `UNKNOWN`; skip failover when `BACKUP_ACTIVE`; only restore primary when state is `BACKUP_ACTIVE` **and** `elapsed_since_action > 60s`.

**Cleanup round ("Version 4"):** removed unused vars (`CHECK_DURATION_ESTIMATE`, `retries`, `start_time`), systematic SC2155 fixes (separate `local x; x=$(...)`, printf patterns), and **log rotation** added (`MAX_LOG_SIZE_KB=500`, 3 backups) because `/var/log` lives in volatile RAM on 25.12 snapshots — logs would vanish on reboot anyway.

---

## Phase 4 — The Failback "Soft-Off" Bug (the big one)

**Symptom:** After failover, the primary WAN is UCI-disabled (`disabled='1'`). Once the primary *recovers*, the router stays on backup forever.

**Root cause:** `check_connectivity` tests an interface that is soft-disabled — link may be UP, but with no DHCP/IP assignment the outer gate in `monitor_loop` never passes, so `restore_primary` is **never invoked**. The script had no path back home.

**Version 5 fix — two-phase restore:**
1. Temporarily re-enable primary, sleep 5s
2. Run `check_connectivity` on it
3. Commit only on success (disable wan2, restart network); otherwise **rollback** (re-disable primary, `ensure_backup_enabled`, restart)
- Plus `last_action_time` reset after failed restores to prevent hammering

**Follow-up debate:** the outer `check_connectivity` gate *still* blocked restore entirely. Assistant proposed a `check_interface_health()` returning state codes (`PHYSICAL_DOWN` / `DISABLED_FLAG_SET` / `HEALTHY` / `NO_INTERNET`). User pushed back correctly: `DISABLED_FLAG_SET` is useless, because a UCI-disabled interface is completely dead — no IP, nothing to test.

**Version 6 — final architecture:**
- `check_physical_link()` — layer-2 only, no side effects, works even when disabled
- `check_full_connectivity()` — link + IP + ping (requires an *enabled* interface)
- `attempt_restore_with_validation()` — merged enable → test → commit/rollback trial
- `monitor_loop` routes by state:
  - `BACKUP_ACTIVE` → if physical link OK, run a validation trial
  - `PRIMARY_ACTIVE` → full connectivity check; failover after 3 confirmed failures if backup reachable
  - `UNKNOWN` → investigate

**Settled constants:** 3 ping targets (×3 retries each), 3 consecutive failures to trip, 60s check interval, 120s failover cooldown, 30s initial delay, log at `/var/log/multi_wan_failover.log` rotating at 1500KB.

---

## Phase 5 — procd Init Service Adventures

**Goal:** run the monitor as a proper OpenWRT init service (per the openwrt.org initscripts doc). Unit name: `mwan-diy` (`START=98 STOP=01`, respawn, pidfile, initially `kill_signal INT`).

**Symptom:** the service started fine, but on `stop` the script's `cleanup` trap never fired.

**Diagnosis:** procd's shell wrapping prevented signals from reaching the bash trap; no stdout/stderr capture; missing `exec`.

**Fixes (Version 4 of the unit):**
- `command /bin/bash` + `args /etc/multi_wan_monitor.sh`
- pidfile → `/var/run/${NAME}.pid`
- `procd_set_param stdout 1` / `stderr 1` for log capture
- `kill_signal TERM` (more reliable than INT) with `kill_timeout 10` — note that KILL after timeout is **uncatchable**, so trap TERM, not just INT
- Added `shutdown()` hook and `reload_service(){ stop_service; start_service; }`

**Script-side changes:** `set -m` for signal propagation, trap broadened to `SIGINT SIGTERM SIGHUP`, logging via `logger -t mwan_diy`, `exec` so the script receives signals directly (several iterations of the exec/trap suggestion were tried).

**Verification recipe:** `/etc/init.d/mwan-diy stop`, then `logread | grep mwan_diy` or grep "Shutting Down" in the log; reload = HUP for config refresh.

---

## Final Outcome

The story ends with a pragmatic twist: the user **reverted to Version 4 of the unit without the extra functions**, and — most importantly — **removed interface disabling entirely**, concluding that "turning WANs off is a bad idea." The simpler script ran stably for several days before being wired into startup.

**Key lessons from the path:**

1. Don't ping an interface that has no IP — check assignment first.
2. Never health-check a soft-disabled interface; layer-2 and full-connectivity checks are different questions.
3. Always track *current state* (`PRIMARY_ACTIVE` / `BACKUP_ACTIVE`) before acting — otherwise failover fires redundantly and failback never fires at all.
4. Account for the *duration* of your checks when sleeping, or your interval silently drifts.
5. Under procd, `exec` + trapping `TERM` is the only way your cleanup hook actually runs.
6. Sometimes the best fix is deleting the feature: managing UCI disable flags created more failure modes than it solved.
7. On 25.12 snapshots, `/var/log` is volatile RAM — rotate aggressively and don't expect logs to survive reboot.
