# process-manager.sh

**Inspects CPU/memory usage, process trees, and `systemd` service states, and terminates hung processes with graceful `SIGTERM` fallback to `SIGKILL`.**

Consolidates routine `ps`, `pstree`, `systemctl`, and `kill` triage commands behind one CLI interface.

## Subcommands

| Command | How It Works | Example |
|---|---|---|
| `list` / `ps` *(default)* | Runs `ps aux --sort=-%cpu` and `--sort=-%mem` (`head -11`) | `./process-manager.sh list` |
| `tree` | Runs `ps auxf` with `pstree -p` fallback (`head -30`) | `./process-manager.sh tree` |
| `search <name>` | Filters `ps aux` output for `<name>` (excluding `grep`) | `./process-manager.sh search nginx` |
| `kill <PID>` | Prints `ps -p` info, sends `SIGTERM` (`-15`), waits `2s`, sends `SIGKILL` (`-9`) if still alive | `./process-manager.sh kill 1234` |
| `services` | Lists active running units via `systemctl list-units --state=running` (`head -15`) | `./process-manager.sh services` |
| `failed` | Runs `systemctl --failed` | `./process-manager.sh failed` |
| `uptime` | Prints `uptime` load averages and `nproc` core count | `./process-manager.sh uptime` |

## Quick Start

```bash
chmod +x scripts/process/process-manager.sh

# Show top CPU and memory consumers (default action)
./process-manager.sh list

# Search for a running daemon or inspect failed systemd units
./process-manager.sh search nginx
./process-manager.sh failed
```

> [!CAUTION]
> `./process-manager.sh kill <PID>` automatically escalates from `SIGTERM` to `SIGKILL` after `2` seconds if the process has not exited. Verify the PID with `list` or `search` before running `kill`.

<details>
<summary><b>Sample Output & Known Limitations</b></summary>

```text
[1] TOP PROCESSES BY CPU
-------------------------------------
USER       PID %CPU %MEM COMMAND
root      1234 15.2  8.5 nginx: worker
www-data  5678 12.1  6.2 python app.py
```

- **Flags:** `-h` / `--help` prints usage and exits `0`. Unknown commands exit `1`.
- **Limitations:** `services` and `failed` print `systemctl not available` on hosts without `systemd` (such as minimal containers or WSL2 without `systemd` enabled). `list` and `tree` truncate output with `head -11` and `head -30`.

</details>
