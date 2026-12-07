# 04 Data Modification

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Data Modification](01-Data-Modification.ipynb) | Changing data: INSERT (all the variants), UPDATE, DELETE, UPSERT, RETURNING, copying data between tables, and changing a table's shape with ALTER TABLE. |
| 2 | [Transactions](02-Transactions.ipynb) | How to group several statements into one all-or-nothing unit (a transaction), how SQLite handles locks and concurrency, and the classic mistakes (lost updates, half-finished work). |
| 3 | [Bulk Loading And Export](03-Bulk-Loading-And-Export.ipynb) | Getting lots of rows IN: CSV, JSON, `INSERT ... SELECT`, `executemany`, staging tables, upserts, deduplication and handling bad rows. |
| 4 | [History Audit And Temporal Data](04-History-Audit-And-Temporal-Data.ipynb) | Keeping the past instead of overwriting it: soft delete, audit-log triggers, history tables, and "valid from / valid to" rows (SCD type 2). |

## Revision progress

All four notebooks begin with revision notes, SQLite examples, interview questions, and practice. The original walkthroughs remain available as optional reference. Use an in-memory database or disposable copy for write exercises. Linked Python/SQLite exercises are run from the Python directory.
