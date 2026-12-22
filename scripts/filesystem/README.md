# setup-permissions.sh

**Audits Linux file permissions, scans for world-writable and SUID/SGID files, and optionally updates modes with `--dry-run` preview support.**

Reports current octal permissions, ownership, and risky security bits before applying changes, so operators can inspect targets before running `chmod`.

## What It Checks

| Stage | Command / Mechanism | Output |
|---|---|---|
| **1. Current permissions** | `ls -la` (capped at `head -20`) | Long listing for target file or directory |
| **2. Permission breakdown** | `stat -c "%a %U %G"` (with BSD `stat -f` fallback) | Octal mode, owner, and group (directory mode capped at `head -10`) |
| **3. Security scan** | `find` for `-perm -002`, `-perm -4000`, `-perm -2000` | Up to `5` world-writable, SUID, and SGID files under `PATH` |
| **4. Mode update** | `chmod -R "$MODE" "$PATH_ARG"` when `[MODE]` is supplied | Applies new mode, or prints `DRY-RUN` preview with `-n` / `--dry-run` |

## Quick Start

```bash
chmod +x scripts/filesystem/setup-permissions.sh

# Read-only audit (defaults to current directory if PATH omitted)
./scripts/filesystem/setup-permissions.sh /etc

# Preview a permission change without modifying files
./scripts/filesystem/setup-permissions.sh -n ./myscript.sh 755

# Apply mode 600 to a private key
./scripts/filesystem/setup-permissions.sh ~/.ssh/id_rsa 600
```

> [!CAUTION]
> Supplying a `[MODE]` argument without `-n` or `--dry-run` runs `chmod -R` recursively on `PATH`. Always run `-n` first when targeting a directory.

<details>
<summary><b>Common Octal Modes & Sample Output</b></summary>

| Octal | Symbolic | Typical Use |
|---|---|---|
| `755` | `rwxr-xr-x` | Scripts and executable binaries |
| `644` | `rw-r--r--` | Standard config and text files |
| `600` | `rw-------` | SSH private keys and secrets |
| `700` | `rwx------` | Private user or `.ssh` directories |

```text
[1] CURRENT PERMISSIONS
-------------------------------------
-rw-r--r-- 1 user user 4096 Jul 01 10:00 file.txt

[2] PERMISSION BREAKDOWN
-------------------------------------
File: file.txt
Octal: 644
Owner: user
Group: user
```

</details>

<details>
<summary><b>Flags & Known Limitations</b></summary>

- **Flags:** `-h` / `--help` (usage help), `-n` / `--dry-run` (preview mode without running `chmod -R`).
- **Arguments:** `[PATH]` (defaults to `.`), `[MODE]` (optional octal or symbolic permission passed to `chmod -R`).
- **Limitations:** Output lists are truncated (`head -20`, `head -10`, `head -5`) for readability on large trees; `chmod -R` is always recursive when `[MODE]` is provided.

</details>
