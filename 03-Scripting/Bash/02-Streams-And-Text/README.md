# 02 Streams And Text

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Pipes And Redirection](01-Pipes-And-Redirection.ipynb) | The three standard streams (stdin 0, stdout 1, stderr 2) and file descriptors in general. |
| 2 | [Text Processing Tools](02-Text-Processing-Tools.ipynb) | The classic Unix text toolbox: `grep`, `sed`, `awk`, `cut`, `paste`, `join`, `sort`, `uniq`, `tr`, `wc`, `head`, `tail`, `rev`, `fold`, `column`, `comm`, `diff`, `nl`, `expand`. |
| 3 | [Regular Expressions](03-Regular-Expressions.ipynb) | - The three regex dialects you meet in shell work: BRE (plain `grep`/`sed`), ERE (`grep -E`, `sed -E`, `awk`) and bash's own `[[ s =~ re ]]` with `BASH_REMATCH`. - Glob vs regex (they look alike and are NOT), anchors, character classes, quantifiers, greedy matching, groups, alternation, backreferences. - What is NOT portable (`\d`, `\s`, `\b`, lookahead, `grep -P`) and what to use instead (`[[:digit:]]`, POSIX classes, `perl -ne` when perl exists). - A tested cookbook (IPv4, dates, emails, log levels, key=value, URLs, hex, semver) and how to extract fields with `sed` capture groups. |
| 4 | [Structured Data CSV JSON And Tables](04-Structured-Data-CSV-JSON-And-Tables.ipynb) | - Why `cut -d,` and plain `awk -F,` break on real CSV (quoted commas), and three correct ways to parse it: a small awk state machine, `python3 -c` with the `csv` module, and (for JSON) `jq`. - Delimited text the shell handles well: TSV, fixed-width columns, `paste`, `join`, `sort -t`, `column -t`, `printf` tables. - JSON with `jq`: filters, `select`, `map`, `-r`, `--arg`, `@csv`, `group_by`, building objects/arrays, reading JSON in a pipeline; `python3 -m json.tool` as a fallback pretty-printer. - Converting CSV <-> JSON, INI/`key=value` config files (parse vs `source`), notes on XML and YAML, and a mini ETL pipeline. |

## Revision progress

All four notebooks begin with revision notes, examples, interview questions, and practice. Their original walkthroughs remain available as optional reference. The existing untracked notebooks 03–04 retain their original cells and outputs.
