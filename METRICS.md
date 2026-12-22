# Verified Scope & Inventory: sysadmin-toolkit

Code-grounded inventory of implemented capabilities, CI checks, and runtime footprint across `sysadmin-toolkit`. Unmeasured time-savings estimates are intentionally excluded.

## Implemented Coverage

| Script | Verified Lines | Implemented Operations | Safety & Help Flags |
|---|---:|---|---|
| [setup-permissions.sh](scripts/filesystem/setup-permissions.sh) | 128 | `ls -la`, `stat` octal/owner/group, world-writable (`-perm -002`), SUID (`-4000`), SGID (`-2000`), `chmod -R` | `-h`, `--help`, `-n`, `--dry-run` |
| [network-check.sh](scripts/network/network-check.sh) | 69 | `ping -c 4`, `dig +short` / `nslookup` fallback, `/dev/tcp` port probe (`5s` timeout), `curl` HTTP status | `-h`, `--help` |
| [process-manager.sh](scripts/process/process-manager.sh) | 142 | `list` (`ps`), `tree`, `search <name>`, `kill <PID>` (`SIGTERM` + `2s` + `SIGKILL`), `services`, `failed`, `uptime` | `-h`, `--help` |
| [monitor-service.sh](scripts/system/monitor-service.sh) | 142 | Targeted or `--state=failed` unit checks, `systemctl restart`, `/var/log/service-monitor.log`, `mail` + Slack webhook alerts | `-h`, `--help`, `-n`, `--dry-run`, root `id -u` check |

## Automated Verification (`.github/workflows/test.yml`)

| Job | Trigger | Commands Executed |
|---|---|---|
| `lint` | Push to `scripts/**` (`main`) or PR to `main` | `find scripts -name "*.sh" -exec shellcheck {} \;` |
| `test` | Runs after `lint` passes | `chmod +x scripts/**/*.sh`, `--help` on all 4 scripts, `network-check.sh google.com 80`, `process-manager.sh list` |

## Runtime Footprint

- **External runtime dependencies:** None beyond standard GNU/Linux utilities (`bash` `4.0+`, `systemd`, `ps`, `ping`, `dig`/`nslookup`, `curl`, `find`, `stat`, and `mail` when `ALERT_METHOD` includes `email`).
- **Build step:** None (direct script execution after `chmod +x`).
- **Total script size:** ~14 KB across the 4 `.sh` files (`481` total lines).
