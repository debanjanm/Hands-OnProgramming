# Bash

Every topic is a Jupyter notebook: a plain-English cheat sheet at the top, then numbered
sections with the commands and their real output side by side.

```bash
pip install jupyterlab
jupyter lab 01-Basics/01-Fundamentals.ipynb
```

**One shell for the whole notebook.** Cells start with `%%bash` (a small helper defined in the
first code cell). All cells of a notebook share one bash session, so variables, functions and the
working directory carry over from cell to cell, like a terminal. stdout and stderr appear in
order. A cell whose last command fails stops with an error, unless it is marked `expect_fail`
(to show a failure on purpose). `fresh` runs a cell in a brand-new shell, for `set -e`, `exit`
and `trap` demos. The session starts in a private empty temp folder and the notebook cleans it up.

```bash
python3 tools/run_notebooks.py                # run every notebook, report failures
python3 tools/run_notebooks.py --save         # ...and save the outputs into the files
python3 tools/run_notebooks.py --only Pipes   # one topic
```

## Which bash? Which tools?

The saved outputs were produced with **bash 3.2.57** (the one macOS ships at `/bin/bash`) and
the **BSD** versions of `sed`, `awk`, `grep`, `find`, `stat` and `xargs`. Features that need
bash 4 or 5 (associative arrays, `mapfile`, `${var^^}`, `;&`, `wait -n`, `coproc`) appear
as clearly labelled blocks that are **not run here**, and each notebook points out where GNU
tools (Linux) behave differently. Statements about GNU tools or newer bash versions come from
their documentation and have not been run on this machine: check them against yours.

## Study order

- [01 Basics](01-Basics/README.md)
- [02 Streams And Text](02-Streams-And-Text/README.md)
- [03 Files And System](03-Files-And-System/README.md)
- [04 Scripting Craft](04-Scripting-Craft/README.md)

## Topics (21 notebooks in the local inventory)

| Notebook | Covers |
|---|---|
| [Fundamentals](01-Basics/01-Fundamentals.ipynb) | The ground floor of every bash script: how a script gets run (shebang, `bash script`, `./script`, `source`), variables, the three kinds of quoting (plus `$'...'`), word splitting and globbing, command substitution,... |
| [Control Flow](01-Basics/02-Control-Flow.ipynb) | Making decisions and repeating work: `test`, `[ ]` and `[[ ]]`, file / string / numeric tests, `if` / `elif` / `else`, `case`, `for` (lists, C-style, globs, `"$@"`), `while` / `until`, reading lines safely, `break` /... |
| [Functions And Arguments](01-Basics/03-Functions-And-Arguments.ipynb) | Defining functions (two syntaxes), calling them, and how arguments arrive as `$1 $2 ... $#`. |
| [Strings And Arrays](01-Basics/04-Strings-And-Arrays.ipynb) | Parameter expansion in full: length, substrings, removing prefixes/suffixes, replacing, defaults. |
| [Pipes And Redirection](02-Streams-And-Text/01-Pipes-And-Redirection.ipynb) | The three standard streams (stdin 0, stdout 1, stderr 2) and file descriptors in general. |
| [Text Processing Tools](02-Streams-And-Text/02-Text-Processing-Tools.ipynb) | The classic Unix text toolbox: `grep`, `sed`, `awk`, `cut`, `paste`, `join`, `sort`, `uniq`, `tr`, `wc`, `head`, `tail`, `rev`, `fold`, `column`, `comm`, `diff`, `nl`, `expand`. |
| [Regular Expressions](02-Streams-And-Text/03-Regular-Expressions.ipynb) | - The three regex dialects you meet in shell work: BRE (plain `grep`/`sed`), ERE (`grep -E`, `sed -E`, `awk`) and bash's own `[[ s =~ re ]]` with `BASH_REMATCH`. - Glob vs regex (they look alike and are NOT), anchors, character classes, quantifiers, greedy matching, groups, alternation, backreferences. - What is NOT portable (`\d`, `\s`, `\b`, lookahead, `grep -P`) and what to use instead (`[[:digit:]]`, POSIX classes, `perl -ne` when perl exists). - A tested cookbook (IPv4, dates, emails, log levels, key=value, URLs, hex, semver) and how to extract fields with `sed` capture groups. |
| [Structured Data CSV JSON And Tables](02-Streams-And-Text/04-Structured-Data-CSV-JSON-And-Tables.ipynb) | - Why `cut -d,` and plain `awk -F,` break on real CSV (quoted commas), and three correct ways to parse it: a small awk state machine, `python3 -c` with the `csv` module, and (for JSON) `jq`. - Delimited text the shell handles well: TSV, fixed-width columns, `paste`, `join`, `sort -t`, `column -t`, `printf` tables. - JSON with `jq`: filters, `select`, `map`, `-r`, `--arg`, `@csv`, `group_by`, building objects/arrays, reading JSON in a pipeline; `python3 -m json.tool` as a fallback pretty-printer. - Converting CSV <-> JSON, INI/`key=value` config files (parse vs `source`), notes on XML and YAML, and a mini ETL pipeline. |
| [File System Ops](03-Files-And-System/01-File-System-Ops.ipynb) | Testing files (`[ -f ]`, `-d`, `-e`, `-L`, `-nt` ...), listing (`ls -l`), creating trees (`mkdir -p`, brace expansion). |
| [Process And Job Control](03-Files-And-System/02-Process-And-Job-Control.ipynb) | What a process is, and how it differs from a program on disk |
| [Archives Compression And Checksums](03-Files-And-System/03-Archives-Compression-And-Checksums.ipynb) | - `tar` (create, list, extract, `-C`, excluding, file lists, permissions), compression with `gzip`/`bzip2`/`xz`, and `zip`/`unzip`: what is archiving and what is compressing. - Checksums (`shasum`, `md5`/`md5sum`, `cksum`, `openssl dgst`), manifests and `shasum -c`, detecting changes, `cmp`/`diff -r`. - `base64`, hex viewers (`xxd`, `od`, `hexdump -C`), `split`/`cat`, `rsync` (guarded), symlinks inside archives. - Backups with fixed timestamp names and rotation, and SAFE extraction (list first; path traversal `../` and absolute paths). |
| [Environment Config And Startup](03-Files-And-System/04-Environment-Config-And-Startup.ipynb) | - Shell variables vs environment variables, `export`, `env`/`printenv`/`set`, and how children inherit. - `PATH` in detail (order, prepend/append/dedupe), `command -v`, `type -a`, `hash`. - Which startup files each kind of shell reads (login / interactive / non-interactive), proved with a temporary `HOME`. - `source`, `BASH_ENV`, safe `.env` loading, `umask`/`ulimit`, locale (`LC_ALL`), `TZ`, XDG folders, `readonly`, limits, and cron/sudo pitfalls. |
| [Networking Cron And System Info](03-Files-And-System/05-Networking-Cron-And-System-Info.ipynb) | - `curl` against a **tiny local HTTP server** (127.0.0.1 only, random port, never printed): status codes, headers, redirects, POST, JSON, downloads with a checksum, retries. - `nc`, `/etc/hosts`, DNS tools, `lsof -i`, `netstat`, `ping` (the last few are explained, not pointed at the internet). - Cron: the five-field syntax, a bash function that validates and expands fields, why cron's environment is different, `at`/launchd/systemd timers, lock files that stop overlapping runs. - Portable system information: `uname`, `sw_vers` vs `/etc/os-release`, `sysctl` vs `/proc`, `df`/`du`, `uptime`, CPU count, an `os_name` helper. |
| [Argument Parsing And CLI Design](04-Scripting-Craft/01-Argument-Parsing-And-CLI-Design.ipynb) | - Positional arguments, `shift`, and the builtin `getopts` in depth (optstring, `OPTARG`, `OPTIND`, silent error mode, resetting between calls). - Long options (`--name=value`, `--name value`), the `--` marker, combined short flags, required vs optional values. - Config precedence (defaults < config file < environment < command line), validation, usage text, `--help`/`--version`. - Exit-code conventions (`0`, `1`, `2`, sysexits `64-78`), stdout vs stderr, reading `-` as stdin, subcommands, machine-readable output, `NO_COLOR`. - Why the external `getopt` differs on BSD and GNU, how to test a CLI, and a complete small tool as a capstone. |
| [Robust Scripts And Error Handling](04-Scripting-Craft/02-Robust-Scripts-And-Error-Handling.ipynb) | - The strict-mode debate: what `set -euo pipefail` buys you and where it still lets you down - Explicit error handling, `die` / `warn` / `info` helpers that log to stderr with levels - Exit-code design, `trap ERR` with line numbers, `trap EXIT` cleanup, cleanup on signals - Safe temp files (`mktemp`), atomic writes (temp file then `mv`), locking with `mkdir`, stale locks - Idempotent (re-run safe) and resumable scripts - Retries with exponential backoff, timeouts, dry-run mode, confirmation prompts without a terminal - Input validation, dependency checks, handling missing files / permissions / disk-full - `pipefail` with `PIPESTATUS`, and one complete script (header, usage, `main`) run in several scenarios |
| [Debugging And Testing Scripts](04-Scripting-Craft/03-Debugging-And-Testing-Scripts.ipynb) | - Finding bugs: `bash -n`, `set -x` and `PS4`, `set -v`, selective tracing, `trap DEBUG`, `trap RETURN`, `caller`, `declare -p`, bisecting a failing script - A "bug museum": 16 classic mistakes, each shown broken and then fixed, plus a manual "shellcheck rules" table - Testing: a tiny test framework written in bash, sourcing a library to test functions, mocking commands (functions and `PATH` shims), fixtures, testing exit codes and stderr, golden files, property-style loops, the bats-core idea, and using exit codes in CI |
| [Portability And POSIX sh](04-Scripting-Craft/04-Portability-And-POSIX-sh.ipynb) | - What POSIX `sh` is, and what `/bin/sh` really is on macOS (bash 3.2 in POSIX mode) versus `dash`, the strict reference - A table of bashisms generated from **real runs** in bash, macOS `sh` and `dash` - How to write portable scripts: `printf`, `command -v`, `$(( ))`, `case`, `test` flags, `trap` names, `getopts`, `exec` - Shebang choices and `bash --posix` - GNU versus BSD userland: detection, wrapper functions (`sed_i`, `date_from_epoch`, `stat_mtime`, md5, `readlink_f`), feature detection versus OS detection, `LC_ALL=C` - busybox / alpine / ash notes, and macOS's zsh default versus bash scripts - A portability checklist and a test that runs one script under several shells and compares the outputs |
| [Security And Safe Scripting](04-Scripting-Craft/05-Security-And-Safe-Scripting.ipynb) | - A threat model for shell scripts: what counts as **untrusted input** - Injection through word splitting, globbing, leading `-`, newlines in names, `eval` and `bash -c`, shown with a **harmless canary** (a file that appears only if code ran) - Defences: quoting, `--`, `./` prefixes, `printf %q`, allow-list validation, `find -print0 | xargs -0` - Temp files (`mktemp`, symlink and race attacks shown safely inside the temp dir), `umask`, permissions, secrets in argv / environment / files / stdin - `PATH` hijacking, resetting `IFS` and `PATH`, `BASH_ENV`, `rm -rf` guards, `realpath` traversal checks - Explained only: sudo and setuid scripts, password hashing, `read -s`, shell history, Shellshock (history only), logging without leaking secrets - A checklist of 20 rules |
| [Advanced Bash](04-Scripting-Craft/06-Advanced-Bash.ipynb) | Process substitution, heredocs and herestrings |
| [Performance And Idioms](04-Scripting-Craft/07-Performance-And-Idioms.ipynb) | - How to measure a shell script **without clocks**: count the external processes it starts, using a counting shim first on `PATH` - Builtins versus external commands: `${f##*/}` vs `basename`, `$(( ))` vs `expr`, `[[ ]]` vs `test`, `printf -v` vs `$(printf)`, `read` vs `cut`/`head` - Subshells and pipelines inside loops, `while read` vs `for x in $(cat)`, reading a file once - `xargs` batching, `xargs -P`, `find -exec +`, `sort | uniq -c` vs `awk`, `grep -q`, one `awk` pass vs many `grep`s - String building, arrays, function-call cost, `time`, `ulimit`, fork bombs (explained only), big files, temp files vs pipes, `LC_ALL=C` - A cheat sheet of 30 tested one-liners |
| [Real World Scripts And Recipes](04-Scripting-Craft/08-Real-World-Scripts-And-Recipes.ipynb) | Eleven complete, working scripts and one 30-line mini `make`. Each one is written to a file with a heredoc, then run on fixture data in several scenarios (normal use, repeat run, bad input), with the output shown and a short design explanation: 1. Backup with rotation (keep the last N) 2. Log rotation and compression 3. Batch rename with dry-run and collision handling 4. Duplicate-file finder (by size, then checksum) 5. Disk-usage report with human-readable sizes 6. Project scaffolder (templates in heredocs) 7. Tiny deployment script: release directories, symlink switch, rollback 8. Log summariser (counts by status and hour) 9. Health-check runner with retries and exit status 10. A bounded `watch`-like loop 11. Config-driven task runner (INI file, dependencies) 12. A `make` replacement in about 30 lines |

## Planned next

Practice problems and projects.
