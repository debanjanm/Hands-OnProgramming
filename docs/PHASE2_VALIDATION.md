# Phase 2 validation — 25 November 2026

Phase 2 changes file locations, numbering, indexes, navigation, and path references. It does not introduce the Phase 3 layered notebook format.

## Layout and content checks

- The map accounts for all 182 notebooks: 123 Python, 38 SQL, and 21 Bash.
- All 367 mapped assets exist at their intended destinations; 269 have different paths.
- Cell counts, order, IDs, notebook metadata, attachments, and execution counts match the Phase 2 starting snapshot.
- Saved outputs are preserved, with one explicit exception: File Handling's displayed scratch filename changes from `temp_demo.txt` to `file_handling_demo.txt`, matching its source. This prevents a collision with Context Managers during parallel execution in the new chapter order.
- Companion multiprocessing scripts were renamed together with their notebooks. Both subprocess filenames and importlib module names point to the new files.
- `demo_package` moved with the Modules and Packages notebook.
- The runner excludes the renamed `13-Practice-And-Projects` directory. Exercise IDs, project package names, and `--solutions` remain unchanged.
- All local Markdown file links resolve; old extensionless cross-notebook references were repaired.
- All 12 pre-existing untracked Bash notebooks remain present and unstaged. Their cells and saved outputs were preserved; only necessary navigation references changed.

## Runtime checks

| Check | Python 3.13.1 / NumPy 2.5.5 / Pandas 3.1.1 | Python 3.10.19 / NumPy 1.26.4 / Pandas 2.2.3 |
|---|---:|---:|
| Python reference tests | 619 passed | 619 passed |
| SQL reference tests | 60 passed | 60 passed |
| Python notebooks | 123 passed | 123 passed |
| SQL notebooks | 38 passed | 38 passed |
| Bash notebooks | 21 passed | 21 passed |

Runs used temporary repository copies and fresh environment-specific kernels. The Python 3.13 full run initially exposed the shared scratch filename in the newly ordered files chapter. After the path fix, all four chapter notebooks were rerun together with three parallel jobs in both environments and passed. The totals include that affected-chapter rerun. Later Markdown-only navigation fixes do not change executable cells.

## Current commands

From `01-GeneralPurposeLanguage/Python`:

```bash
python -m pytest 13-Practice-And-Projects --solutions -q
python tools/run_notebooks.py
python tools/run_notebooks.py --only 04-Errors-Files-And-Modules --jobs 3
```

From `02-DomainSpecificLanguage/SQL`:

```bash
python -m pytest 11-Practice --solutions -q
python tools/run_notebooks.py
```

From `03-Scripting/Bash`:

```bash
python tools/run_notebooks.py
```

Use the Jupyter kernel belonging to the intended virtual environment; a system `python3` kernel may point elsewhere. Omit `--solutions` to test learner assignments, which intentionally fail until completed.

## Limits and checkpoint

Validated on macOS with Bash 3.2/BSD tools. Windows/Linux and intermediate Python versions were not executed. Optional sections may skip when their dependencies are absent. FastAPI emitted an upstream TestClient/httpx deprecation warning; reference tests passed.

No Phase 3 content redesign, staging, commit, or push was performed. Continue with only the three pilot notebooks named in [PLAN.md](../PLAN.md).
