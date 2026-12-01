# misc_code

Small pentest scripts, notes and cheat sheets collected over the years.
For authorized testing only.

## Exploitation and post-exploitation

| File | What it is |
|------|------------|
| `suid.c` | Tiny SUID root-shell binary (`setuid(0)` + `/bin/bash`) for Linux privilege escalation. Written for 2018-era compilers and bash. |
| `postgres.execute.txt` | PostgreSQL 9.3+ command execution via `COPY ... TO PROGRAM` - a third method beyond pentestmonkey's two (found 2018). Useful for SQL injection POCs. |
| `bypass_filter.txt` | Command injection when `;` is filtered: pipe a base64-encoded command through `base64 -d \| sh`. |
| `find_plaintext_passwords.sh` | Sweep a Linux filesystem for small text files containing "password" (skips /proc, /sys, /run, /dev and source/log files). |
| `enum_shares.bat` | Windows: list SMB shares for every IP in `ips.txt` with `net view`, test access, write `shares.csv`. |

## Tunneling

| File | What it is |
|------|------------|
| `python-UDP-tunnel.txt` | Tunnel UDP (e.g. DNS) through an SSH TCP forward with a small Python relay on each end. |
| `x11.txt` | Run an X11 app as root over an SSH X11 tunnel (e.g. Xming) by copying your xauth cookie to root. |

## Tool fixes

| File | What it is |
|------|------------|
| `pmapper-python310-plus-compat.patch` | Makes [PMapper](https://github.com/nccgroup/PMapper) run on Python 3.10+ (`collections` -> `collections.abc`). Setup steps are in the file's header. Tested on 3.14. |

## LLM tuning

| File | What it is |
|------|------------|
| `ollama-tune-scripts.zip` | Find the largest context each Ollama model fits in VRAM: `tune_ctx.py`, `retune_all.py`, and example `models.conf` for Linux and Windows. |

## CheatSheets/

- `RTFM - Red Team Field Manual v3.pdf`
- `rh_ip_command_cheatsheet_1214_jcs_print.pdf` - Red Hat `ip` command
- `subnetting-cheat-sheet.pdf`
