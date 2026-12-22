# Architecture: sysadmin-toolkit

Design rationale, execution boundaries, and safety mechanisms across the four standalone Bash utilities in `sysadmin-toolkit`.

## System Overview

```mermaid
flowchart LR
    Operator["Operator / Cron"] --> Net["scripts/network/network-check.sh"]
    Operator --> Proc["scripts/process/process-manager.sh"]
    Operator --> Perm["scripts/filesystem/setup-permissions.sh"]
    Operator --> Sys["scripts/system/monitor-service.sh"]

    Net --> NetTools["ping, dig/nslookup, /dev/tcp, curl"]
    Proc --> ProcTools["ps, pstree, systemctl, kill"]
    Perm --> FsTools["ls, stat, find, chmod -R"]
    Sys --> Systemd["systemctl + /var/log/service-monitor.log"]
    Sys -->|"On restart failure"| Alerts["mail / Slack webhook (curl)"]
```

## Core Design Decisions

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| **Runtime** | Standalone Bash `4.0+` scripts | Python CLI package | Zero `pip` or virtualenv setup; single `.sh` files can be copied onto any Linux server |
| **Structure** | Self-contained scripts by domain (`system`, `network`, `filesystem`, `process`) | Shared `lib/common.sh` helper | Each script runs independently without sourcing relative library paths |
| **Service recovery** | `systemctl is-active` and `systemctl restart` | SysVinit `service` wrappers | Standard Linux hosts run `systemd`; `monitor-service.sh` targets `systemd` units directly |
| **Alert delivery** | Environment variables (`ALERT_METHOD`, `ALERT_EMAIL`, `SLACK_WEBHOOK`) | Hardcoded addresses or YAML configs | Keeps credentials out of git and lets operators switch channels per invocation |

## Safety & Verification Boundaries

| Control | How Implemented in Code | Scope & Caveat |
|---|---|---|
| **Root privilege check** | `monitor-service.sh` checks `id -u -ne 0` and exits `1` | Prevents partial restarts or `/var/log/service-monitor.log` write errors |
| **Dry-run preview** | `-n` / `--dry-run` in `monitor-service.sh` and `setup-permissions.sh` | Logs intended `systemctl restart` or `chmod -R` without mutating state |
| **Graceful process termination** | `process-manager.sh kill <PID>` sends `SIGTERM` (`-15`), waits `2s`, then `SIGKILL` (`-9`) | Gives processes a chance to flush state before force termination |
| **CI linting & smoke tests** | `.github/workflows/test.yml` runs `shellcheck` on all `.sh` files plus `--help` and read-only checks | Mutation paths (`restart`, `chmod -R`, `kill`) are not executed in CI |

## Non-Goals

- Continuous background monitoring daemon or Prometheus exporter (run manually or schedule via `cron`).
- Multi-host orchestration or remote SSH execution across server fleets.
- POSIX `sh` compatibility (`network-check.sh` uses `/dev/tcp` and `monitor-service.sh` uses Bash arrays and `mapfile`).

## Repository Layout

```text
sysadmin-toolkit/
├── .github/workflows/test.yml           # ShellCheck lint + CLI smoke tests on main
├── scripts/
│   ├── filesystem/setup-permissions.sh  # Permission audit, SUID/SGID check, chmod -R
│   ├── network/network-check.sh         # Ping, DNS, TCP port, HTTP status probe
│   ├── process/process-manager.sh       # CPU/MEM lists, tree, search, kill, systemd status
│   └── system/monitor-service.sh        # systemd restart recovery + log/email/Slack alerts
├── docs/                                # Linux filesystem and command references
├── ARCHITECTURE.md
├── METRICS.md
└── README.md
```
