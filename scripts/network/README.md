# network-check.sh

**Runs four sequential connectivity checks (ICMP ping, DNS resolution, TCP port probe, and HTTP status) against a target host and port.**

Isolates whether a connection failure happens at reachability, name resolution, firewall/port binding, or the HTTP application layer in one command.

```text
$ ./scripts/network/network-check.sh google.com 80
[1] PING TEST          -> rtt min/avg/max/mdev = 12.3/13.1/14.2/0.8 ms
[2] DNS RESOLUTION     -> 142.250.190.78
[3] PORT CHECK (80)    -> Port 80 is LISTENING
[4] HTTP STATUS        -> HTTP Status: 200
```

## Diagnostic Stages

| Stage | Tool Used | What Failure Indicates |
|---|---|---|
| **1. Ping test** | `ping -c 4` | Host unreachable or ICMP blocked by firewall |
| **2. DNS resolution** | `dig +short` (falls back to `nslookup`) | Missing DNS record or broken local resolver |
| **3. TCP port check** | `timeout 5 bash -c "echo >/dev/tcp/$HOST/$PORT"` | Service stopped, wrong port, or firewall drop |
| **4. HTTP status** | `curl -s -o /dev/null -w "%{http_code}"` (`5s` timeout) | App returns `4xx`/`5xx`, redirect (`3xx`), or `000` on connection failure |

## Quick Start

```bash
chmod +x scripts/network/network-check.sh

# Default check (google.com port 80)
./scripts/network/network-check.sh

# Check a custom host and port
./scripts/network/network-check.sh example.com 80
./scripts/network/network-check.sh dbserver.internal 3306
```

<details>
<summary><b>HTTP Status Reference & Known Limitations</b></summary>

| HTTP Code | Meaning |
|---|---|
| `200` | Request succeeded |
| `301` / `302` | Redirect returned (for example HTTP to HTTPS) |
| `403` / `404` | Server reachable, access denied or path missing |
| `500`–`504` | Application or upstream error |
| `000` | TCP/HTTP connection failed or timed out |

- **Flags:** `-h` / `--help` prints usage and exits `0`.
- **Defaults:** `HOST=google.com`, `PORT=80`.
- **Limitations:** Requires Bash (not POSIX `sh`) for `/dev/tcp` socket checks. Stage 4 always requests `http://$HOST:$PORT`, so probing port `443` tests TCP reachability accurately but reports plain HTTP behavior against a TLS listener.

</details>
