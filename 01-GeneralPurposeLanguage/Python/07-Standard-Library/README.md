# 07 Standard Library

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Collections Module](01-Collections-Module.ipynb) | `Counter`, `defaultdict`, `deque`, `namedtuple`, `OrderedDict`, `ChainMap` |
| 2 | [Datetime Module](02-Datetime-Module.ipynb) | `date`/`time`/`datetime`/`timedelta`, `strftime`/`strptime`, timezones with `zoneinfo` |
| 3 | [Os And Sys](03-Os-And-Sys.ipynb) | `os.path`, environment variables, `subprocess.run`, `sys.argv`/`sys.path`, `platform` |
| 4 | [Json And Csv](04-Json-And-Csv.ipynb) | `json.dumps`/`loads`, custom encoders, `csv.reader`/`DictWriter`, dialects, `csv.Sniffer` |
| 5 | [Pathlib Module](05-Pathlib-Module.ipynb) | `Path` object, joining, globbing, `stat()`, `with_suffix`/`with_name` |
| 6 | [Typing And Type Hints](06-Typing-And-Type-Hints.ipynb) | `List`/`Dict`/`Optional`/`Union`, `TypeVar`, `Protocol`, `TypedDict`, `Literal`, `Final`, `@overload` |
| 7 | [Logging](07-Logging.ipynb) | Log levels, `basicConfig`, named loggers, handlers, formatters, log rotation |
| 8 | [Enum](08-Enum.ipynb) | `Enum`, `auto()`, `IntEnum`, `Flag`/`IntFlag`, `@unique`, `StrEnum` |
| 9 | [Unittest Basics](09-Unittest-Basics.ipynb) | `unittest.TestCase`, assertions, `setUp`/`tearDown`, `unittest.mock` |
| 10 | [Argparse](10-Argparse.ipynb) | `ArgumentParser`, positional/optional args, flags, subcommands, mutually exclusive groups |
| 11 | [Math And Numeric Modules](11-Math-And-Numeric-Modules.ipynb) | `math`, `cmath`, `decimal`, `fractions`, `statistics`, `numbers`, float vs Decimal vs Fraction |
| 12 | [Random And Secrets](12-Random-And-Secrets.ipynb) | `random` seeding/sampling/distributions, `secrets`, which one is safe for security |
| 13 | [Time Module](13-Time-Module.ipynb) | `time` clocks (`monotonic` vs `perf_counter`), `struct_time`, stopwatch, backoff, rate limiting, `timeit` |
| 14 | [Heapq Bisect Array Queue](14-Heapq-Bisect-Array-Queue.ipynb) | `heapq` priority queues, `bisect`, `array`, thread-safe `queue`, which structure for which job |
| 15 | [Hashing And Encoding](15-Hashing-And-Encoding.ipynb) | `hashlib`, password hashing, `hmac`, `base64`, `uuid`, hashing vs encoding vs encryption |
| 16 | [Serialization And Config](16-Serialization-And-Config.ipynb) | `pickle` (and its security risk), `shelve`, `configparser`, `tomllib`, layered config |
| 17 | [Sqlite3](17-Sqlite3.ipynb) | `sqlite3`: parameters vs SQL injection, transactions, row factories, adapters, custom functions |
| 18 | [Regular Expressions](18-Regular-Expressions.ipynb) | `re` module, groups, lookahead/lookbehind, backreferences, `re.VERBOSE` |
| 19 | [Text Utilities](19-Text-Utilities.ipynb) | `textwrap`, `string.Template`, `difflib`, `pprint`, `unicodedata` normalization, `shlex`, `html` |
| 20 | [File Utils And Archives](20-File-Utils-And-Archives.ipynb) | `shutil`, `tempfile`, `glob`, `scandir`, atomic writes, `filecmp`, `zipfile`/`tarfile` safety, compression |
| 21 | [Subprocess And Signals](21-Subprocess-And-Signals.ipynb) | `subprocess` in depth, pipes and deadlocks, shell injection, `signal`, `atexit`, exit codes |
| 22 | [Inspect AST And Dis](22-Inspect-AST-And-Dis.ipynb) | `inspect`, `types`, function internals, `dis` bytecode, `ast` parse/visit/unparse, `literal_eval` |
| 23 | [Networking Basics](23-Networking-Basics.ipynb) | Localhost-only `socket` TCP/UDP, message framing, `http.server`, `urllib`, `http.client`, URL parsing |
| 24 | [Ctypes And Memory Mapped Files](24-Ctypes-And-Memory-Mapped-Files.ipynb) | `ctypes` (calling C libraries, structures, callbacks), `mmap`, `struct`, safety gotchas |
| 25 | [Graphlib Codecs And Misc Modules](25-Graphlib-Codecs-And-Misc-Modules.ipynb) | `graphlib.TopologicalSorter`, `codecs`, `mimetypes`, `colorsys`, `shlex`, `fileinput`, `importlib.resources`, `tokenize`, `platform`/`sysconfig`, GUI modules explained |
| 26 | [Modern Python Features 3.10 To 3.13](26-Modern-Python-Features-3.10-To-3.13.ipynb) | `match`, `except*`, PEP 695 generics and `type`, `override`/`TypeGuard`/`TypeIs`, f-string 3.12, `itertools.batched`, free-threading and JIT, removals |

## Revision progress

All 26 notebooks now begin with revision notes, examples, interview questions, and practice. The detailed original walkthroughs remain available as optional reference.

For the linked exercises, run the command shown in the notebook from the Python directory; add `--solutions` to check reference answers.
