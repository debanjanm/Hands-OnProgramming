# 09 SQLite Specials

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [JSON In SQLite](01-JSON-In-SQLite.ipynb) | SQLite's built-in JSON functions: reading (`json_extract`, `->`, `->>`), writing (`json_set`, `json_insert`, `json_replace`, `json_remove`, `json_patch`), building (`json_object`, `json_array`, `json_group_array`,... |
| 2 | [Full Text Search FTS5](02-Full-Text-Search-FTS5.ipynb) | Creating FTS5 virtual tables, loading them, and searching with `MATCH`. |
| 3 | [Attach Backup And The CLI](03-Attach-Backup-And-The-CLI.ipynb) | `ATTACH DATABASE` to work with several database files (or in-memory databases) on one connection, schema-qualified names (`main.`, `temp.` and the name you give in `ATTACH`), and cross-database joins and copies. |
| 4 | [SQLite With Python](04-SQLite-With-Python.ipynb) | Using Python's built-in `sqlite3` module as a SQL playground: parameters, cursors, row factories, type adapters. |
| 5 | [RTree Virtual Tables And Extensions](05-RTree-Virtual-Tables-And-Extensions.ipynb) | Virtual tables: tables that look normal in SQL but are backed by code (R-Tree, FTS5, DBSTAT, GEOPOLY, `json_each`, `pragma_*`). |

## Revision progress

All five notebooks begin with revision notes, SQLite examples, interview questions, and practice. The original walkthroughs remain available as optional reference. SQLite modules vary by build; test availability before using optional features.
