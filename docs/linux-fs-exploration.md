# Linux File System Exploration

Reference map of standard Linux Filesystem Hierarchy (FHS) directories and the diagnostic commands used to inspect them. Part of [sysadmin-toolkit](../README.md).

## Top-Level Directory Map

| Directory | Role | Common Inspection Targets |
|---|---|---|
| `/etc` | Host-wide configuration files | `/etc/nginx/`, `/etc/ssh/sshd_config`, `/etc/docker/` |
| `/var` | Variable runtime data and logs | `/var/log/syslog`, `/var/log/auth.log`, `/var/log/service-monitor.log` |
| `/proc` | Virtual kernel and live process filesystem | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/loadavg`, `/proc/uptime` |
| `/sys` | Kernel device and hardware attributes | `/sys/class/net/` |
| `/bin`, `/usr/bin` | User binaries | `ls`, `cp`, `cat`, `grep`, `curl` |
| `/sbin`, `/usr/sbin` | Administrative system binaries | `iptables`, `reboot`, `fdisk` |
| `/lib` | Shared libraries and kernel modules | `.so` shared objects |
| `/boot` | Kernel images and bootloader configs | `vmlinuz`, `grub` |
| `/dev` | Device nodes | `/dev/sda`, `/dev/null` |
| `/run` | Volatile runtime state | PID files, systemd sockets |
| `/home`, `/root` | User and root home directories | `~/.ssh/`, user dotfiles |
| `/opt` | Optional third-party packages | Vendor binaries |
| `/tmp` | Temporary scratch space (cleared on reboot) | Transient temp files |
| `/media`, `/mnt` | Removable and manual mount points | USB drives, temporary mounts |

## Primary Triage Paths

```bash
# 1. Inspect service configs (/etc)
ls -la /etc/nginx/ /etc/ssh/

# 2. Tail logs (/var/log)
tail -f /var/log/syslog

# 3. Check live kernel/CPU/memory stats (/proc)
cat /proc/loadavg && free -h

# 4. Find disk bottlenecks
du -sh /* 2>/dev/null | sort -rh | head -10
find / -type f -size +100M 2>/dev/null
```
