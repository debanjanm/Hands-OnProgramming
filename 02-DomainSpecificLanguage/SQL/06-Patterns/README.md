# 06 Patterns

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Top N And Ranking Patterns](01-Top-N-And-Ranking-Patterns.ipynb) | Top-N overall and top-N per group with `ROW_NUMBER`, `RANK`, `DENSE_RANK`. |
| 2 | [Gaps Islands And Sessions](02-Gaps-Islands-And-Sessions.ipynb) | Islands (unbroken runs) and gaps (the holes between runs) in numbers, dates and statuses. |
| 3 | [Pivot Unpivot And Crosstabs](03-Pivot-Unpivot-And-Crosstabs.ipynb) | Turning rows into columns (pivot) and columns into rows (unpivot) in SQLite, which has no `PIVOT` keyword. |
| 4 | [Time Series Patterns](04-Time-Series-Patterns.ipynb) | Calendar (date spine) tables built with a recursive CTE, so days with no data show up as zero. |
| 5 | [Cohorts Retention And Funnels](05-Cohorts-Retention-And-Funnels.ipynb) | Signup cohorts, the retention matrix (month 0, 1, 2, ...), churn, rolling retention, new vs returning vs resurrected users. |
| 6 | [Hierarchies And Graphs](06-Hierarchies-And-Graphs.ipynb) | Trees stored as an adjacency list (`id`, `parent_id`) and queried with recursive CTEs: descendants, ancestors, depth, paths, leaves, subtree totals, level by level. |
| 7 | [Data Cleaning And Quality In SQL](07-Data-Cleaning-And-Quality-In-SQL.ipynb) | Profiling a table: row counts, NULLs, distinct values, min/max, lengths and shapes. |
| 8 | [Analytics Recipes](08-Analytics-Recipes.ipynb) | Customer analytics: RFM segmentation (`NTILE`), customer lifetime value, basket size and AOV. |

## Revision progress

All eight notebooks begin with revision notes, SQLite examples, interview questions, and practice. The original walkthroughs remain available as optional reference. Run linked store problems from the SQL directory; add `--solutions` to check reference queries.
