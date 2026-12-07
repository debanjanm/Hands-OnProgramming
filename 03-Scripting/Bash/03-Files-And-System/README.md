# 03 Files And System

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [File System Ops](01-File-System-Ops.ipynb) | Testing files (`[ -f ]`, `-d`, `-e`, `-L`, `-nt` ...), listing (`ls -l`), creating trees (`mkdir -p`, brace expansion). |
| 2 | [Process And Job Control](02-Process-And-Job-Control.ipynb) | What a process is, and how it differs from a program on disk |
| 3 | [Archives Compression And Checksums](03-Archives-Compression-And-Checksums.ipynb) | - `tar` (create, list, extract, `-C`, excluding, file lists, permissions), compression with `gzip`/`bzip2`/`xz`, and `zip`/`unzip`: what is archiving and what is compressing. - Checksums (`shasum`, `md5`/`md5sum`, `cksum`, `openssl dgst`), manifests and `shasum -c`, detecting changes, `cmp`/`diff -r`. - `base64`, hex viewers (`xxd`, `od`, `hexdump -C`), `split`/`cat`, `rsync` (guarded), symlinks inside archives. - Backups with fixed timestamp names and rotation, and SAFE extraction (list first; path traversal `../` and absolute paths). |
| 4 | [Environment Config And Startup](04-Environment-Config-And-Startup.ipynb) | - Shell variables vs environment variables, `export`, `env`/`printenv`/`set`, and how children inherit. - `PATH` in detail (order, prepend/append/dedupe), `command -v`, `type -a`, `hash`. - Which startup files each kind of shell reads (login / interactive / non-interactive), proved with a temporary `HOME`. - `source`, `BASH_ENV`, safe `.env` loading, `umask`/`ulimit`, locale (`LC_ALL`), `TZ`, XDG folders, `readonly`, limits, and cron/sudo pitfalls. |
| 5 | [Networking Cron And System Info](05-Networking-Cron-And-System-Info.ipynb) | - `curl` against a **tiny local HTTP server** (127.0.0.1 only, random port, never printed): status codes, headers, redirects, POST, JSON, downloads with a checksum, retries. - `nc`, `/etc/hosts`, DNS tools, `lsof -i`, `netstat`, `ping` (the last few are explained, not pointed at the internet). - Cron: the five-field syntax, a bash function that validates and expands fields, why cron's environment is different, `at`/launchd/systemd timers, lock files that stop overlapping runs. - Portable system information: `uname`, `sw_vers` vs `/etc/os-release`, `sysctl` vs `/proc`, `df`/`du`, `uptime`, CPU count, an `os_name` helper. |

## Revision progress

All five notebooks begin with revision notes, examples, interview questions, and practice. Their original walkthroughs and saved outputs remain available as optional reference; the existing untracked notebooks 03–05 retain their original cells and outputs.
