# SQL

Dialect: **SQLite** (3.45 here). It needs no server, so every notebook is self-contained
and runs for real. Each topic is a Jupyter notebook: a plain-English cheat sheet at the
top, then numbered sections with the SQL and its printed result next to it.

```bash
pip install jupyterlab
jupyter lab 01-Basics/01-Fundamentals.ipynb
```

Every notebook builds its own tables and seed data and uses its own in-memory
database. SQL cells start with `%%sql` (a tiny helper defined in the first code
cell); each statement that returns rows prints a table. Cells marked
`expect_error` show the error instead of stopping, so mistakes can be demonstrated.

```bash
python3 tools/run_notebooks.py                # run every notebook, report failures
python3 tools/run_notebooks.py --save         # ...and save the outputs into the files
python3 tools/run_notebooks.py --only Joins   # one topic
```

A few notebooks use SQLite features that depend on how your SQLite was built (math
functions, FTS5, R-Tree, `dbstat`) or on a recent version (`group_concat(... ORDER BY)` needs
3.44+, `->>` needs 3.38+). Check yours with `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`.

## Study order

- [01 Basics](01-Basics/README.md)
- [02 Querying](02-Querying/README.md)
- [03 DDL And Integrity](03-DDL-And-Integrity/README.md)
- [04 Data Modification](04-Data-Modification/README.md)
- [05 Window Functions](05-Window-Functions/README.md)
- [06 Patterns](06-Patterns/README.md)
- [07 Design](07-Design/README.md)
- [08 Performance](08-Performance/README.md)
- [09 SQLite Specials](09-SQLite-Specials/README.md)
- [10 Dialects](10-Dialects/README.md)

## Topics (38 notebooks in the local inventory)

| Notebook | Covers |
|---|---|
| [Fundamentals](01-Basics/01-Fundamentals.ipynb) | Creating tables, SQLite's flexible type system, inserting rows, basic SELECT, filtering, sorting, paging, DISTINCT, and the order in which SQL really runs. |
| [Filtering And Operators](01-Basics/02-Filtering-And-Operators.ipynb) | Comparison and logic operators, NULL and three-valued logic, LIKE/GLOB, IN, BETWEEN, CASE, COALESCE/NULLIF/IIF, operator precedence, and the number/text quirks of SQLite. |
| [String And Text Functions](01-Basics/03-String-And-Text-Functions.ipynb) | Measuring, slicing and searching text: `length`, `substr`, `instr`, `replace`, `trim` and friends. |
| [Math And Numbers](01-Basics/04-Math-And-Numbers.ipynb) | Integer vs real arithmetic, the `/` and `%` operators, and what `CAST` really does. |
| [Dates And Times](01-Basics/05-Dates-And-Times.ipynb) | How SQLite stores dates (it has **no date type**): ISO-8601 TEXT, Julian day REAL, or Unix time INTEGER. |
| [Joins](02-Querying/01-Joins.ipynb) | Combining rows from two or more tables: INNER, LEFT, RIGHT, FULL OUTER, CROSS and self-joins. |
| [Aggregation And Grouping](02-Querying/02-Aggregation-And-Grouping.ipynb) | Aggregate functions (COUNT, SUM, AVG, MIN, MAX, TOTAL, GROUP_CONCAT) that collapse many rows into one value. |
| [Subqueries And CTEs](02-Querying/03-Subqueries-And-CTEs.ipynb) | Subqueries: a SELECT inside another statement (scalar, row, table; in WHERE, FROM, SELECT). |
| [Set Operations](02-Querying/04-Set-Operations.ipynb) | `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT` and how they treat duplicates and NULLs. |
| [Constraints And Keys](03-DDL-And-Integrity/01-Constraints-And-Keys.ipynb) | How a table protects its own data: PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL, DEFAULT. |
| [Views And Triggers](03-DDL-And-Integrity/02-Views-And-Triggers.ipynb) | Views: saved SELECTs you can query like tables, and how to make them writable. |
| [Schema Evolution And Migrations](03-DDL-And-Integrity/03-Schema-Evolution-And-Migrations.ipynb) | Changing a table after it has data: `ALTER TABLE` ADD / RENAME / DROP COLUMN, and what SQLite refuses to do. |
| [Data Modification](04-Data-Modification/01-Data-Modification.ipynb) | Changing data: INSERT (all the variants), UPDATE, DELETE, UPSERT, RETURNING, copying data between tables, and changing a table's shape with ALTER TABLE. |
| [Transactions](04-Data-Modification/02-Transactions.ipynb) | How to group several statements into one all-or-nothing unit (a transaction), how SQLite handles locks and concurrency, and the classic mistakes (lost updates, half-finished work). |
| [Bulk Loading And Export](04-Data-Modification/03-Bulk-Loading-And-Export.ipynb) | Getting lots of rows IN: CSV, JSON, `INSERT ... SELECT`, `executemany`, staging tables, upserts, deduplication and handling bad rows. |
| [History Audit And Temporal Data](04-Data-Modification/04-History-Audit-And-Temporal-Data.ipynb) | Keeping the past instead of overwriting it: soft delete, audit-log triggers, history tables, and "valid from / valid to" rows (SCD type 2). |
| [Window Functions](05-Window-Functions/01-Window-Functions.ipynb) | Window functions vs `GROUP BY`, `OVER (PARTITION BY ... ORDER BY ...)`. |
| [Top N And Ranking Patterns](06-Patterns/01-Top-N-And-Ranking-Patterns.ipynb) | Top-N overall and top-N per group with `ROW_NUMBER`, `RANK`, `DENSE_RANK`. |
| [Gaps Islands And Sessions](06-Patterns/02-Gaps-Islands-And-Sessions.ipynb) | Islands (unbroken runs) and gaps (the holes between runs) in numbers, dates and statuses. |
| [Pivot Unpivot And Crosstabs](06-Patterns/03-Pivot-Unpivot-And-Crosstabs.ipynb) | Turning rows into columns (pivot) and columns into rows (unpivot) in SQLite, which has no `PIVOT` keyword. |
| [Time Series Patterns](06-Patterns/04-Time-Series-Patterns.ipynb) | Calendar (date spine) tables built with a recursive CTE, so days with no data show up as zero. |
| [Cohorts Retention And Funnels](06-Patterns/05-Cohorts-Retention-And-Funnels.ipynb) | Signup cohorts, the retention matrix (month 0, 1, 2, ...), churn, rolling retention, new vs returning vs resurrected users. |
| [Hierarchies And Graphs](06-Patterns/06-Hierarchies-And-Graphs.ipynb) | Trees stored as an adjacency list (`id`, `parent_id`) and queried with recursive CTEs: descendants, ancestors, depth, paths, leaves, subtree totals, level by level. |
| [Data Cleaning And Quality In SQL](06-Patterns/07-Data-Cleaning-And-Quality-In-SQL.ipynb) | Profiling a table: row counts, NULLs, distinct values, min/max, lengths and shapes. |
| [Analytics Recipes](06-Patterns/08-Analytics-Recipes.ipynb) | Customer analytics: RFM segmentation (`NTILE`), customer lifetime value, basket size and AOV. |
| [Normalization And Design](07-Design/01-Normalization-And-Design.ipynb) | How to decide which tables and columns you need: normal forms (1NF, 2NF, 3NF, BCNF), the problems bad design causes (anomalies), keys, relationships, and practical column-type choices (money, dates, enums, JSON).... |
| [Dimensional Modeling And Star Schemas](07-Design/02-Dimensional-Modeling-And-Star-Schemas.ipynb) | How to shape data for reporting (OLAP) instead of for day-to-day writes (OLTP): facts, dimensions, grain, star vs snowflake. |
| [Schema Design Case Studies](07-Design/03-Schema-Design-Case-Studies.ipynb) | Three complete designs, each walked through the same way: plain-English requirements, entities, a text ER sketch, `CREATE TABLE` with constraints and indexes, seed data, the queries the app really needs, and... |
| [Indexes And Query Plans](08-Performance/01-Indexes-And-Query-Plans.ipynb) | What an index is, how SQLite uses it, and how to see that with `EXPLAIN QUERY PLAN`. |
| [Query Optimization Patterns](08-Performance/02-Query-Optimization-Patterns.ipynb) | A catalogue of common slow-query patterns ("anti-patterns"), each with a rewrite that does less work. |
| [Pragmas Storage And Maintenance](08-Performance/03-Pragmas-Storage-And-Maintenance.ipynb) | How SQLite stores a database in one file: fixed-size **pages**, **B-trees** for tables and indexes, and a **freelist** of unused pages. |
| [JSON In SQLite](09-SQLite-Specials/01-JSON-In-SQLite.ipynb) | SQLite's built-in JSON functions: reading (`json_extract`, `->`, `->>`), writing (`json_set`, `json_insert`, `json_replace`, `json_remove`, `json_patch`), building (`json_object`, `json_array`, `json_group_array`,... |
| [Full Text Search FTS5](09-SQLite-Specials/02-Full-Text-Search-FTS5.ipynb) | Creating FTS5 virtual tables, loading them, and searching with `MATCH`. |
| [Attach Backup And The CLI](09-SQLite-Specials/03-Attach-Backup-And-The-CLI.ipynb) | `ATTACH DATABASE` to work with several database files (or in-memory databases) on one connection, schema-qualified names (`main.`, `temp.` and the name you give in `ATTACH`), and cross-database joins and copies. |
| [SQLite With Python](09-SQLite-Specials/04-SQLite-With-Python.ipynb) | Using Python's built-in `sqlite3` module as a SQL playground: parameters, cursors, row factories, type adapters. |
| [RTree Virtual Tables And Extensions](09-SQLite-Specials/05-RTree-Virtual-Tables-And-Extensions.ipynb) | Virtual tables: tables that look normal in SQL but are backed by code (R-Tree, FTS5, DBSTAT, GEOPOLY, `json_each`, `pragma_*`). |
| [SQLite vs PostgreSQL vs MySQL](10-Dialects/01-SQLite-vs-PostgreSQL-vs-MySQL.ipynb) | A side-by-side cheat sheet of the places where SQLite, PostgreSQL and MySQL differ in daily work. |
| [Writing Portable SQL](10-Dialects/02-Writing-Portable-SQL.ipynb) | What the portable core of SQL is, what to avoid, and how to adapt a query for another database. |

The `10-Dialects` notebooks compare SQLite with PostgreSQL and MySQL. Only the SQLite cells
(and SQLAlchemy's compiled SQL text) can run here, so the PostgreSQL 16 and MySQL 8.x
statements come from their documentation, not from a server: check them against your version.

## Practice

[`11-Practice`](11-Practice/README.md) has graded problems you solve in plain `.sql` files,
checked by `pytest` against a seeded dataset. Start with the `store` shop dataset (30 problems,
easy to hard):

```bash
pytest 11-Practice                 # check your answers
pytest 11-Practice --solutions     # check the reference answers
```

## Planned next

More practice datasets (`hr`, `streaming`, `bank`) and three capstone projects in `12-Projects`.
