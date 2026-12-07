# 07 Design

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Normalization And Design](01-Normalization-And-Design.ipynb) | How to decide which tables and columns you need: normal forms (1NF, 2NF, 3NF, BCNF), the problems bad design causes (anomalies), keys, relationships, and practical column-type choices (money, dates, enums, JSON).... |
| 2 | [Dimensional Modeling And Star Schemas](02-Dimensional-Modeling-And-Star-Schemas.ipynb) | How to shape data for reporting (OLAP) instead of for day-to-day writes (OLTP): facts, dimensions, grain, star vs snowflake. |
| 3 | [Schema Design Case Studies](03-Schema-Design-Case-Studies.ipynb) | Three complete designs, each walked through the same way: plain-English requirements, entities, a text ER sketch, `CREATE TABLE` with constraints and indexes, seed data, the queries the app really needs, and... |

## Revision progress

All three notebooks begin with revision notes, SQLite examples, interview questions, and practice. The original walkthroughs remain available as optional reference. Test schema exercises in an in-memory database or disposable copy.
