<div align="center">

# sysadmin-toolkit

**Zero-dependency Bash scripts for Linux service recovery, network diagnostics, permission audits, and process triage.**

[![CI](https://github.com/prathameshlonare/sysadmin-toolkit/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/prathameshlonare/sysadmin-toolkit/actions/workflows/test.yml)
[![Shell](https://img.shields.io/badge/Bash-4.0%2B-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](#quick-start)
[![Platform](https://img.shields.io/badge/Linux-systemd-64748b?style=flat-square&logo=linux&logoColor=white)](#quick-start)

<p>
  <a href="#what-each-script-does">Scripts</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#flags-environment-variables-and-commands">Reference</a>
</p>

</div>

Manual checks for crashed systemd services, DNS or firewall drops, risky file permissions, and runaway CPU/memory processes slow down Linux incident triage. These four zero-dependency Bash scripts automate routine server diagnostics and service recovery using standard GNU/Linux utilities.

```text
$ ./scripts/network/network-check.sh google.com 80
[1] PING TEST          -> rtt min/avg/max/mdev = 12.3/13.1/14.2/0.8 ms
[2] DNS RESOLUTION     -> 142.250.190.78
[3] PORT CHECK (80)    -> Port 80 is LISTENING
[4] HTTP STATUS        -> HTTP Status: 200
```

## What Each Script Does

| Script | Problem Solved | How It Works | Guide |
|---|---|---|---|
| `scripts/system/monitor-service.sh` | Services crash silently without restart or alerts | Checks `systemctl is-active` for listed or all failed units, restarts failed services, logs to `/var/log/service-monitor.log`, and sends email or Slack alerts on restart failure | [Usage](scripts/system/README.md) |
| `scripts/network/network-check.sh` | Unclear whether an outage is ICMP, DNS, TCP port, or HTTP | Runs `ping -c 4`, `dig`/`nslookup` resolution, Bash `/dev/tcp` port probe (`5s` timeout), and `curl` HTTP status check | [Usage](scripts/network/README.md) |
| `scripts/filesystem/setup-permissions.sh` | World-writable or SUID/SGID files create privilege risks | Audits `ls`/`stat` metadata, scans for `-perm -002`, `-4000`, and `-2000` files, and optionally applies `chmod -R` (supports `-n/--dry-run`) | [Usage](scripts/filesystem/README.md) |
| `scripts/process/process-manager.sh` | High CPU/memory processes or failed units need fast triage | Lists top CPU/memory processes, renders process trees, searches by name, inspects systemd services, and sends `SIGTERM` then `SIGKILL` | [Usage](scripts/process/README.md) |

## Quick Start

Prerequisites: Bash `4.0+` on Linux (or WSL2 on Windows) with standard utilities (`systemctl`, `ps`, `ping`, `dig` or `nslookup`, `curl`, `find`, `stat`, and `mail` for email alerts).

```bash
git clone https://github.com/prathameshlonare/sysadmin-toolkit.git
cd sysadmin-toolkit
chmod +x scripts/*/*.sh
```

Run read-only checks or `--dry-run` previews first:

```bash
./scripts/network/network-check.sh google.com 80
./scripts/process/process-manager.sh list
./scripts/filesystem/setup-permissions.sh /etc
sudo ./scripts/system/monitor-service.sh --dry-run nginx
```

To enable Slack or email notifications on restart failure in `monitor-service.sh`:

```bash
sudo ALERT_METHOD=slack SLACK_WEBHOOK="https://hooks.slack.com/services/..." ./scripts/system/monitor-service.sh nginx
```

> [!CAUTION]
> Passing a `MODE` argument to `setup-permissions.sh` without `-n` runs `chmod -R` recursively, and `process-manager.sh kill <pid>` sends `SIGTERM` followed by `SIGKILL`. Preview with `--dry-run` or inspect PIDs before running mutating commands.

<details id="flags-environment-variables-and-commands">
<summary><b>Flags, Environment Variables and Commands</b></summary>

### Script Flags & Subcommands

| Script | Flags / Subcommands | Defaults |
|---|---|---|
| `monitor-service.sh` | `-h`, `--help`, `-n`, `--dry-run`, `[SERVICE...]` | Checks all `--state=failed` units if no services passed |
| `network-check.sh` | `-h`, `--help`, `[HOST] [PORT]` | `HOST=google.com`, `PORT=80` |
| `setup-permissions.sh` | `-h`, `--help`, `-n`, `--dry-run`, `<PATH> [MODE]` | `PATH=.`, audit-only when `MODE` omitted |
| `process-manager.sh` | `list` (`ps`), `tree`, `search <name>`, `kill <pid>`, `services`, `failed`, `uptime`, `-h`/`--help` | `list` |

### `monitor-service.sh` Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `ALERT_METHOD` | `log` | Alert channel: `log`, `email`, `slack`, or `all` |
| `ALERT_EMAIL` | `admin@example.com` | Recipient passed to `mail` on `CRITICAL` restart failure |
| `SLACK_WEBHOOK` | Empty | Incoming webhook URL posted via `curl` when `ALERT_METHOD` is `slack` or `all` |

</details>

<details>
<summary><b>CI Verification, Design Choices, Non-Goals and Setup Gotchas</b></summary>

* **CI Pipeline (`.github/workflows/test.yml`)**: Runs on pushes to `scripts/**` (`main`) and pull requests. Job `lint` runs `shellcheck` on every `.sh` file; job `test` runs `--help` on all four scripts plus `network-check.sh google.com 80` and `process-manager.sh list`.
* **Design choice (self-contained Bash vs. Python)**: Each script runs as a standalone file with no runtime dependencies or shared library imports so operators can copy a single script onto any Linux host. Further rationale lives in [ARCHITECTURE.md](ARCHITECTURE.md) and [METRICS.md](METRICS.md).
* **Non-Goals**: Not a continuous monitoring daemon, Prometheus metrics exporter, or multi-host configuration manager (run manually over SSH or via `cron`; uses environment variables rather than YAML/TOML configs).
* **Setup Gotchas & Known Limitations**:
  * **Windows CRLF line endings**: Cloning with `core.autocrlf=true` can break `#!/bin/bash` shebangs in WSL2/Linux (`$'\r': command not found`); run `sed -i 's/\r$//' scripts/*/*.sh` or `dos2unix` if affected.
  * **Root & `systemd` assumptions**: `monitor-service.sh` exits `1` without `sudo`, logs to `/var/log/service-monitor.log`, and requires `systemd` (WSL2 instances without `systemd` enabled will skip or fail `systemctl` calls).
  * **Bash `/dev/tcp` & HTTP probe**: `network-check.sh` requires `bash` (not POSIX `sh`) for `/dev/tcp` and sends an `http://` `curl` request even when probing port `443`.
  * **Output caps & CI scope**: `setup-permissions.sh` truncates `ls`/`stat`/`find` output (`head -20`, `head -10`, `head -5`) and runs `chmod -R` when `MODE` is passed without `-n`; CI does not test live service restarts or permission mutations.

</details>

<details>
<summary><b>Repository Structure and Docs</b></summary>

```text
sysadmin-toolkit/
├── .github/workflows/test.yml           # ShellCheck lint + CLI smoke tests on main
├── scripts/
│   ├── filesystem/setup-permissions.sh  # Permission audit, SUID/SGID check, chmod -R
│   ├── network/network-check.sh         # Ping, DNS, TCP port, HTTP status probe
│   ├── process/process-manager.sh       # CPU/MEM lists, tree, search, kill, systemd status
│   └── system/monitor-service.sh        # systemd restart recovery + log/email/Slack alerts
├── docs/
│   ├── linux-fs-exploration.md          # Linux FHS directory reference
│   └── linux-commands-cheatsheet.md     # Essential Linux commands reference
├── ARCHITECTURE.md                      # Design rationale and security notes
├── METRICS.md                           # Time-savings estimates and scope coverage
└── README.md
```

</details>

---

**Author:** Prathamesh Lonare ([GitHub](https://github.com/prathameshlonare)) · Part of [100-days-of-devops](https://github.com/prathameshlonare/100-days-of-devops) (no `LICENSE` file in repository).
