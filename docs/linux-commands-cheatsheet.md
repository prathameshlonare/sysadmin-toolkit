# Linux Commands Cheat Sheet

Quick command reference for Linux navigation, file search, system metrics, permissions, process triage, and networking. Part of [sysadmin-toolkit](../README.md).

## Navigation & File Inspection

| Task | Command | Notes |
|---|---|---|
| Working directory / switch | `pwd`, `cd /path`, `cd ..`, `cd ~`, `cd -` | `cd -` returns to previous directory |
| List files | `ls -la`, `ls -lh`, `ls -ltr` | `-a` hidden, `-h` human sizes, `-ltr` newest last |
| Create / copy / move | `touch file`, `mkdir -p a/b/c`, `cp -r src/ dst/`, `mv old new` | `mkdir -p` creates parent dirs |
| View / follow files | `cat -n file`, `head -20 file`, `tail -f file`, `less file` | `tail -f` streams live log appends |
| Search text / files | `grep -rin "text" dir/`, `find . -name "*.log" -mtime -7` | Add `-v` to `grep` to exclude lines |
| Find large files | `du -sh /* 2>/dev/null \| sort -rh \| head -5` | `find / -type f -size +100M 2>/dev/null` for single files |

> [!CAUTION]
> `rm -rf dir/` and `chown -R user:group dir/` apply immediately with no confirmation or undo. Verify `pwd` and target paths before running recursive deletes or ownership changes.

## System Info, Permissions, Processes & Networking

| Domain | Commands | Purpose |
|---|---|---|
| **System & disk** | `uname -a`, `uptime`, `df -h`, `free -h`, `cat /proc/cpuinfo` | Kernel, load average, disk free space, RAM usage |
| **Permissions** | `chmod 755 file`, `chmod 644 file`, `chmod 600 key`, `chown user:group file` | `7=rwx`, `6=rw-`, `5=r-x`, `4=r--`, `0=---` |
| **Processes** | `ps aux --sort=-%cpu`, `ps aux --sort=-%mem`, `top`, `kill PID`, `kill -9 PID` | Try `SIGTERM` (`kill PID`) before `SIGKILL` (`kill -9`) |
| **Networking** | `ss -tlnp`, `ping -c 4 host`, `dig +short domain`, `curl -I url`, `ip addr show` | Listening sockets, ICMP, DNS, HTTP headers, NICs |

<details>
<summary><b>Common Pipe & Troubleshooting Snippets</b></summary>

```bash
ls -la /etc | grep ".conf"                            # Filter config files
ps aux | grep nginx                                   # Locate nginx workers
curl -o /dev/null -s -w "%{http_code}\n" https://host # Print HTTP status code only
ss -tlnp | grep :80                                   # Check process bound to port 80
```

</details>
