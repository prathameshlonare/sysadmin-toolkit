# monitor-service.sh

**Monitors `systemd` services, automatically restarts failed units, logs activity to `/var/log/service-monitor.log`, and sends optional email or Slack alerts if a restart fails.**

Prevents silent daemon downtime on Linux hosts while keeping dry-run previews safe via `-n` / `--dry-run`.

## How It Works

| Stage | Behavior in Code | Notes |
|---|---|---|
| **1. Root gate** | Checks `id -u -ne 0` and exits `1` if not root | Required for `systemctl restart` and writing `/var/log/service-monitor.log` |
| **2. Unit discovery** | Checks positional `[SERVICE...]` arguments, or queries `systemctl list-units --state=failed` if none given | Supports monitoring one unit, multiple units, or all failed units |
| **3. Recovery & verification** | Runs `systemctl restart "$service"`, sleeps `2s`, and re-checks `systemctl is-active` | Skips `restart` when `-n` / `--dry-run` is passed |
| **4. Alerting** | Calls `send_alert` with `CRITICAL` only when post-restart status is not `active` | Routes to log only (`default`), `mail`, Slack webhook (`curl`), or `all` |

## Quick Start

```bash
chmod +x scripts/system/monitor-service.sh

# Preview recovery for a service without restarting it
sudo ./scripts/system/monitor-service.sh --dry-run nginx

# Check and restart specific services (log only)
sudo ./scripts/system/monitor-service.sh nginx sshd

# Check all currently failed systemd units
sudo ./scripts/system/monitor-service.sh
```

Enable Slack or email notifications on failed restarts:

```bash
sudo ALERT_METHOD=slack SLACK_WEBHOOK="https://hooks.slack.com/services/..." ./scripts/system/monitor-service.sh nginx
sudo ALERT_METHOD=all ALERT_EMAIL="ops@example.org" SLACK_WEBHOOK="https://hooks.slack.com/services/..." ./scripts/system/monitor-service.sh nginx postgresql
```

<details>
<summary><b>Flags, Environment Variables, Cron & Sample Logs</b></summary>

### Flags & Environment Variables

| Option / Var | Default | Purpose |
|---|---|---|
| `-h`, `--help` | - | Print usage and exit `0` |
| `-n`, `--dry-run` | `0` (disabled) | Log intended restarts without calling `systemctl restart` |
| `ALERT_METHOD` | `log` | `log`, `email`, `slack`, or `all` |
| `ALERT_EMAIL` | `admin@example.com` | Recipient passed to `mail` on `CRITICAL` restart failure |
| `SLACK_WEBHOOK` | Empty | Webhook URL posted via `curl -X POST` when `ALERT_METHOD` is `slack` or `all` |

### Sample Log Output (`/var/log/service-monitor.log`)

```text
2026-07-06 10:00:01 - Service monitor started.
2026-07-06 10:00:01 - ALERT: nginx is failed. Attempting restart...
2026-07-06 10:00:04 - OK: nginx restarted successfully.
2026-07-06 10:00:04 - Service monitor completed.
```

### Schedule With Root Cron (`crontab -e`)

```cron
*/5 * * * * /path/to/sysadmin-toolkit/scripts/system/monitor-service.sh nginx sshd mysql
```

### Setup Gotchas
- Requires `systemd` (`systemctl`) and `sudo`; running inside WSL2 without `systemd` enabled or without root exits `1` or finds no active units.
- Email alerts require a working local `mail` binary/MTA; failures are silenced with `2>/dev/null`.

</details>
