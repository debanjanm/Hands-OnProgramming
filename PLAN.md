# Interview study reorganization

Goal: learn, revise, and practise Python, SQL, and Bash for an AI Engineer role. ML, DL, GenAI, DSA, and system design remain in separate repositories.

## Phase 1 — Inventory and correctness

- [x] Inventory all 182 notebooks and record destinations, priorities, prerequisites, and practice links in [the notebook map](docs/notebook-map.csv).
- [x] Fix the 12 audited defects and add focused regression checks.
- [x] Validate the reference solutions and affected notebooks on supported environments.

## Phase 2 — Physical reorganization

- [x] Move notebooks and companion files using the map.
- [x] Repair links, runner exclusions, imports, and instructions.
- [x] Document the migration and validate all destinations.

## Phase 3 — Reference notebook pattern

- [x] Refactor Python Functions, SQL Joins, and Bash Fundamentals.
- [x] Verify rendered structure, questions, answers, and fresh-kernel execution.

## Phase 4 — Chapter batches

- [x] Python: 01 Fundamentals (setup, fundamentals, control flow).
- [x] Python: 02 Data Types.
- [x] Python: 03 Functions.
- [x] Python: 04 Errors, Files, and Modules.
- [x] Python: 05 OOP.
- [x] Python: 06 Iteration and Concurrency.
- [x] Python: 07 Standard Library, notebooks 01–08.
- [x] Python: 07 Standard Library, notebooks 09–16.
- [x] Python: 07 Standard Library, notebooks 17–26.
- [x] Python: 08 NumPy, notebooks 01–06.
- [x] Python: 08 NumPy, notebooks 07–13.
- [x] Python: 09 Pandas, notebooks 01–06.
- [x] Python: 09 Pandas, notebooks 07–15.
- [x] Python: 10 Visualization.
- [x] Python: 11 Testing and Tooling.
- [x] Python: 12 Applied Python, notebooks 01–05.
- [x] Python: 12 Applied Python, notebooks 06–09.
- [x] Python: 13 Practice and Projects.
- [x] SQL: 01 Basics.
- [x] SQL: 02 Querying.
- [x] SQL: 03 DDL and Integrity.
- [x] SQL: 04 Data Modification.
- [x] SQL: 05 Window Functions.
- [x] SQL: 06 Patterns, notebooks 01–04.
- [x] SQL: 06 Patterns, notebooks 05–08.
- [x] SQL: 07 Design.
- [x] SQL: 08 Performance.
- [x] SQL: 09 SQLite Specials.
- [x] SQL: 10 Dialects.
- [x] SQL: 11 Practice.
- [x] Bash: 01 Basics (remaining notebooks).
- [x] Bash: 02 Streams and Text, notebooks 01–02.
- [x] Bash: 02 Streams and Text, notebooks 03–04.
- [x] Bash: 03 Files and System, notebooks 01–02.
- [x] Bash: 03 Files and System, notebooks 03–05.
- [x] Bash: 04 Scripting Craft, notebooks 01–04.
- [x] Bash: 04 Scripting Craft, notebooks 05–08.

- [x] Apply layered lessons to Python.
- [x] Apply layered lessons to SQL.
- [x] Apply layered lessons to Bash.
- [ ] Split long demonstrations, review repeated teaching, and retain useful advanced material.

## Phase 5 — Study experience and final checks

- [ ] Publish learn, revise, and practise routes and chapter indexes.
- [ ] Connect lessons to existing exercises and capstones.
- [ ] Validate all notebooks, local links, reference tests, and compatibility.

## Notebook contract

Start here → Quick revision → Core lesson → Interview questions → Practice → Answers → Advanced reference → Completion check.

Use Essential, Useful, and Advanced as editorial priorities. Keep outputs concise and local, preserve useful examples, and avoid duplicate curriculum copies. Ordinary teaching cells should be 5–25 lines where possible; review those over 40. Runtime setup is labelled separately.

## Safeguards

Preserve the 12 user-created untracked Bash notebooks. Do not stage or commit automatically. Record completed work and validation honestly; an unchecked phase is unfinished. Python 3.10 support is retained with feature guards, and tests should cover compatible NumPy 1.26/2 and Pandas 2/3 environments.

## Current checkpoint

Phases 1–3 are complete. Phase 4 is in progress: Python 01 Fundamentals, 02 Data Types, 03 Functions, 04 Errors, Files, and Modules, 05 OOP, 06 Iteration and Concurrency, 07 Standard Library, 08 NumPy, 09 Pandas, 10 Visualization, 11 Testing and Tooling, 12 Applied Python, and 13 Practice and Projects have been revised and validated. See [Phase 4 validation](docs/PHASE4_VALIDATION.md). SQL 01 Basics, 02 Querying, 03 DDL and Integrity, 04 Data Modification, 05 Window Functions, 06 Patterns, 07 Design, 08 Performance, 09 SQLite Specials, 10 Dialects, and 11 Practice have also been revised and validated. Bash 01 Basics, 02 Streams and Text, 03 Files and System, and 04 Scripting Craft have also been revised and validated, including the earlier Fundamentals pilot. All 182 notebooks contain the layered lesson headings. The long-demonstration review has covered inheritance and selected data-type examples (strings, lists, sets, tuples, dictionaries, and type casting), debugging examples, code-quality examples, a functional-programming comparison, the SQLite repository example, and executor futures. Stop at this batch checkpoint; continue the Phase 4 review with the remaining long demonstrations and repeated teaching.

Phase 2 is on `phase-2-reorganization`, based on merged Phase 1 commit `143f20c`. Phase 2, Phase 3, and this Phase 4 batch are uncommitted. See [the migration guide](docs/MIGRATION.md), [Phase 2 validation](docs/PHASE2_VALIDATION.md), and [Phase 3 validation](docs/PHASE3_VALIDATION.md).

The `original_path` column in the notebook map records the location before Phase 2; `path` is the current location. Preserve the 12 user-created untracked Bash notebooks. Do not commit or push unless requested.
