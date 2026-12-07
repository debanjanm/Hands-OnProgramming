# 13 Practice and Projects

Use these exercises to practise after a lesson and check your work with tests. The 12 exercise sets and four capstones run locally; they use Python files rather than notebooks so you can edit and test real code.

[Python learning path](../README.md)

## Start here

1. From the repository's `01-GeneralPurposeLanguage/Python/` directory, install the dependencies in `requirements.txt` and use the same Python environment for the commands below.
2. Open [the first exercise](exercises/ex01_fundamentals_and_control_flow.py), read `fizzbuzz` and implement it in that file. Its docstring gives the contract, examples, difficulty, and a hint.
3. Run just that problem's tests:

   ```bash
   python -m pytest 13-Practice-And-Projects/tests/test_ex01_fundamentals_and_control_flow.py -k fizzbuzz -q
   ```

4. Check edge cases and explain your solution aloud. If stuck, use the hint before looking at the [reference implementation](solutions/ex01_fundamentals_and_control_flow.py). You can check the reference with the same command plus `--solutions`.

The unfinished stubs intentionally raise `NotImplementedError`. Tests against your work will fail until you implement the relevant functions; a failure is a starting point, not a setup error.

## How the files fit together

Each exercise set has an editable file under `exercises/`, a reference answer under `solutions/`, and checks under `tests/`. By default, tests load **your exercise file**. Passing `--solutions` switches to the reference code; it does not check your implementation.

From the Python directory:

```bash
# Run one exercise set against your work
python -m pytest 13-Practice-And-Projects/tests/test_ex01_fundamentals_and_control_flow.py -q

# Run the same tests against the reference implementation
python -m pytest 13-Practice-And-Projects/tests/test_ex01_fundamentals_and_control_flow.py -q --solutions

# Check all exercise and capstone references
python -m pytest 13-Practice-And-Projects -q --solutions
```

Add `-k fizzbuzz` to select matching test names or `-x` to stop at the first failure. Tests are useful checks, but also consider edge cases, complexity, and how you would explain trade-offs in an interview.

## Exercise route

Follow the linked lesson when you need a refresher, then choose an exercise in that row. Sets vary in size and difficulty; the docstrings specify individual tasks.

| Study area | Exercises | Reference | Tests |
|---|---|---|---|
| [Fundamentals and control flow](../01-Fundamentals/README.md) | [ex01](exercises/ex01_fundamentals_and_control_flow.py) | [solution](solutions/ex01_fundamentals_and_control_flow.py) | [tests](tests/test_ex01_fundamentals_and_control_flow.py) |
| [Strings](../02-Data-Types/README.md) | [ex02](exercises/ex02_strings.py) | [solution](solutions/ex02_strings.py) | [tests](tests/test_ex02_strings.py) |
| [Collections](../02-Data-Types/README.md) | [ex03](exercises/ex03_collections.py) | [solution](solutions/ex03_collections.py) | [tests](tests/test_ex03_collections.py) |
| [Functions and functional programming](../03-Functions/README.md) | [ex04](exercises/ex04_functions_and_functional.py) | [solution](solutions/ex04_functions_and_functional.py) | [tests](tests/test_ex04_functions_and_functional.py) |
| [Object-oriented Python](../05-OOP/README.md) | [ex05](exercises/ex05_oop.py) | [solution](solutions/ex05_oop.py) | [tests](tests/test_ex05_oop.py) |
| [Errors and files](../04-Errors-Files-And-Modules/README.md) | [ex06](exercises/ex06_errors_and_files.py) | [solution](solutions/ex06_errors_and_files.py) | [tests](tests/test_ex06_errors_and_files.py) |
| [Iteration and generators](../06-Iteration-And-Concurrency/README.md), [decorators](../03-Functions/05-Decorators.ipynb) | [ex07](exercises/ex07_iterators_generators_decorators.py) | [solution](solutions/ex07_iterators_generators_decorators.py) | [tests](tests/test_ex07_iterators_generators_decorators.py) |
| [Standard library](../07-Standard-Library/README.md) | [ex08](exercises/ex08_stdlib_toolbox.py) | [solution](solutions/ex08_stdlib_toolbox.py) | [tests](tests/test_ex08_stdlib_toolbox.py) |
| [Concurrency and async](../06-Iteration-And-Concurrency/README.md) | [ex09](exercises/ex09_concurrency_and_async.py) | [solution](solutions/ex09_concurrency_and_async.py) | [tests](tests/test_ex09_concurrency_and_async.py) |
| [NumPy](../08-NumPy/README.md) | [ex10](exercises/ex10_numpy.py) | [solution](solutions/ex10_numpy.py) | [tests](tests/test_ex10_numpy.py) |
| [Pandas](../09-Pandas/README.md) | [ex11](exercises/ex11_pandas.py) | [solution](solutions/ex11_pandas.py) | [tests](tests/test_ex11_pandas.py) |
| [SQLite and data access](../12-Applied-Python/05-SQLite-With-Python.ipynb) | [ex12](exercises/ex12_sql_and_data_access.py) | [solution](solutions/ex12_sql_and_data_access.py) | [tests](tests/test_ex12_sql_and_data_access.py) |

## Capstone projects

Choose a project after the relevant exercises. Each project has a goal, milestones, a `starter/` for your implementation, a `reference/` solution, and tests. Read the project guide for its complete contract and dependencies.

| Project | Build | Practise |
|---|---|---|
| [Task manager](projects/p1_task_manager/README.md) | A SQLite-backed CLI | Arguments, files, dates, SQL, and testing |
| [Log analyzer](projects/p2_log_analyzer/README.md) | A streaming access-log report | Regex, generators, statistics, and CLI design |
| [Inventory API](projects/p3_inventory_api/README.md) | A small REST API | FastAPI, validation, SQLite, and API tests |
| [Sales analysis](projects/p4_sales_analysis/README.md) | A data analysis pipeline | Pandas, metrics, charts, and reporting |

For example, from the Python directory:

```bash
python -m pytest 13-Practice-And-Projects/projects/p1_task_manager -q              # starter
python -m pytest 13-Practice-And-Projects/projects/p1_task_manager -q --solutions  # reference
```

Work through one milestone at a time, rerun the related tests, and explain your design and edge cases. The starter code is intentionally incomplete. The reference and starter are separate: changes to one do not update the other.
