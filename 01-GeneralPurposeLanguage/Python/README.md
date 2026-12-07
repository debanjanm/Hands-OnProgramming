# Python

A from-scratch to advanced Python track. Every topic is one Jupyter notebook:
a short plain-English cheat sheet at the top (what it covers, key points,
gotchas, when it matters), then the runnable code in numbered sections with its
output saved, so it reads well on GitHub and is easy to experiment with.

```bash
pip install -r requirements.txt
jupyter lab "01-Fundamentals/02-Fundamentals.ipynb"
```

## Requirements

- **Python 3.10+** (tested on 3.12). A few files use newer features and print a
  skip message on older versions: `match-case` needs 3.10, `except*` and
  `StrEnum` need 3.11.
- Only the NumPy, Pandas and Visualization folders need third-party packages, and
  `11-Testing-And-Tooling` demos dev tools (pytest, mypy, black, flake8, isort,
  build). Install with `pip install -r requirements.txt`; each file skips a
  tool that is missing instead of failing.
- Everything else uses the standard library only. Notebooks clean up their own
  scratch files and never touch the internet (networking demos stay on
  `127.0.0.1`).

## How to study

1. Read the **Quick notes** cell at the top of a notebook for the idea, then go
   through the sections: run each cell and read it next to its output.
2. Go in folder order; notebooks inside a folder are numbered in reading order.
3. Revisit the **Gotchas** in each note - that is where the bugs live.
4. Edit freely. Your changes are saved in the notebook; use `git restore` to get
   the original back.

## Notebooks and the few scripts

The notebooks are the source - there is no separate `.py` per topic. Outputs are
saved in the files; refresh them after editing with:

```bash
python3 tools/run_notebooks.py                # run every notebook and report failures
python3 tools/run_notebooks.py --save         # ...and save the outputs into the files
python3 tools/run_notebooks.py --only Sets    # just one topic
python3 tools/run_notebooks.py --clear        # remove saved outputs
```

Plain `.py` files exist only where a notebook cannot do the job:

- `06-Iteration-And-Concurrency/04-Multithreading-And-Multiprocessing.py` and
  `06-Iteration-And-Concurrency/07-Multiprocessing-Pool-And-Shared-State.py` - worker processes must re-import
  the code, which functions defined in a notebook cell cannot do. Their
  notebooks run and import the scripts.
- `06-Iteration-And-Concurrency/demo_package/` - a small package that the modules notebook imports.
- `13-Practice-And-Projects/` - exercises and projects are real code with `pytest` tests.
- `tools/run_notebooks.py` - the helper above.

## Learning path

Follow the chapter order. Use practice exercises alongside the relevant lessons; exercise IDs stay unchanged.

- [01 Fundamentals](01-Fundamentals/README.md)
- [02 Data Types](02-Data-Types/README.md)
- [03 Functions](03-Functions/README.md)
- [04 Errors Files And Modules](04-Errors-Files-And-Modules/README.md)
- [05 OOP](05-OOP/README.md)
- [06 Iteration And Concurrency](06-Iteration-And-Concurrency/README.md)
- [07 Standard Library](07-Standard-Library/README.md)
- [08 NumPy](08-NumPy/README.md)
- [09 Pandas](09-Pandas/README.md)
- [10 Visualization](10-Visualization/README.md)
- [11 Testing And Tooling](11-Testing-And-Tooling/README.md)
- [12 Applied Python](12-Applied-Python/README.md)
- [13 Practice And Projects](13-Practice-And-Projects/README.md)

## Progress checklist


**01 Fundamentals**

- [ ] [Setup And Tooling](01-Fundamentals/01-Setup-And-Tooling.ipynb)
- [ ] [Fundamentals](01-Fundamentals/02-Fundamentals.ipynb)
- [ ] [Control Flow](01-Fundamentals/03-Control-Flow.ipynb)

**02 Data Types**

- [ ] [Primitive](02-Data-Types/01-Primitive.ipynb)
- [ ] [Strings](02-Data-Types/02-Strings.ipynb)
- [ ] [List](02-Data-Types/03-List.ipynb)
- [ ] [Tuples](02-Data-Types/04-Tuples.ipynb)
- [ ] [Sets](02-Data-Types/05-Sets.ipynb)
- [ ] [Dictionary](02-Data-Types/06-Dictionary.ipynb)
- [ ] [Type Casting](02-Data-Types/07-Type-Casting.ipynb)
- [ ] [Comprehensions](02-Data-Types/08-Comprehensions.ipynb)
- [ ] [Unpacking And Packing](02-Data-Types/09-Unpacking-And-Packing.ipynb)
- [ ] [Bytes And Bytearray](02-Data-Types/10-Bytes-And-Bytearray.ipynb)
- [ ] [Range And Slice Objects](02-Data-Types/11-Range-And-Slice-Objects.ipynb)
- [ ] [Mutability And Memory Model](02-Data-Types/12-Mutability-And-Memory-Model.ipynb)

**03 Functions**

- [ ] [Functions](03-Functions/01-Functions.ipynb)
- [ ] [Scope And Namespaces](03-Functions/02-Scope-And-Namespaces.ipynb)
- [ ] [Built in Functions](03-Functions/03-Built-in-Functions.ipynb)
- [ ] [Functional Programming](03-Functions/04-Functional-Programming.ipynb)
- [ ] [Decorators](03-Functions/05-Decorators.ipynb)

**04 Errors Files And Modules**

- [ ] [Error And Exception Handling](04-Errors-Files-And-Modules/01-Error-And-Exception-Handling.ipynb)
- [ ] [Context Managers](04-Errors-Files-And-Modules/02-Context-Managers.ipynb)
- [ ] [File Handling](04-Errors-Files-And-Modules/03-File-Handling.ipynb)
- [ ] [Modules And Packages](04-Errors-Files-And-Modules/04-Modules-And-Packages.ipynb)

**05 OOP**

- [ ] [Class Object](05-OOP/01-Class-Object.ipynb)
- [ ] [Encapsulation](05-OOP/02-Encapsulation.ipynb)
- [ ] [Inheritance](05-OOP/03-Inheritance.ipynb)
- [ ] [Polymorphism](05-OOP/04-Polymorphism.ipynb)
- [ ] [Abstraction](05-OOP/05-Abstraction.ipynb)
- [ ] [Dataclasses And Operator Overloading](05-OOP/06-Dataclasses-And-Operator-Overloading.ipynb)
- [ ] [Custom Containers And ABCs](05-OOP/07-Custom-Containers-And-ABCs.ipynb)
- [ ] [SOLID Principles](05-OOP/08-SOLID-Principles.ipynb)
- [ ] [Descriptors And Properties](05-OOP/09-Descriptors-And-Properties.ipynb)
- [ ] [Attribute Access Hooks](05-OOP/10-Attribute-Access-Hooks.ipynb)
- [ ] [Metaclasses And Class Creation](05-OOP/11-Metaclasses-And-Class-Creation.ipynb)
- [ ] [Object Lifecycle Copy And Serialization](05-OOP/12-Object-Lifecycle-Copy-And-Serialization.ipynb)
- [ ] [Composition Vs Inheritance](05-OOP/13-Composition-Vs-Inheritance.ipynb)
- [ ] [Creational Design Patterns](05-OOP/14-Creational-Design-Patterns.ipynb)
- [ ] [Structural Design Patterns](05-OOP/15-Structural-Design-Patterns.ipynb)
- [ ] [Behavioral Design Patterns](05-OOP/16-Behavioral-Design-Patterns.ipynb)
- [ ] [Pythonic Patterns And Anti Patterns](05-OOP/17-Pythonic-Patterns-And-Anti-Patterns.ipynb)

**06 Iteration And Concurrency**

- [ ] [Iterators](06-Iteration-And-Concurrency/01-Iterators.ipynb)
- [ ] [Generators](06-Iteration-And-Concurrency/02-Generators.ipynb)
- [ ] [Itertools And Functools](06-Iteration-And-Concurrency/03-Itertools-And-Functools.ipynb)
- [ ] [Multithreading And Multiprocessing](06-Iteration-And-Concurrency/04-Multithreading-And-Multiprocessing.ipynb)
- [ ] [Async Await](06-Iteration-And-Concurrency/05-Async-Await.ipynb)
- [ ] [Threading Primitives](06-Iteration-And-Concurrency/06-Threading-Primitives.ipynb)
- [ ] [Multiprocessing Pool And Shared State](06-Iteration-And-Concurrency/07-Multiprocessing-Pool-And-Shared-State.ipynb)
- [ ] [Asyncio Advanced](06-Iteration-And-Concurrency/08-Asyncio-Advanced.ipynb)

**07 Standard Library**

- [ ] [Collections Module](07-Standard-Library/01-Collections-Module.ipynb)
- [ ] [Datetime Module](07-Standard-Library/02-Datetime-Module.ipynb)
- [ ] [Os And Sys](07-Standard-Library/03-Os-And-Sys.ipynb)
- [ ] [Json And Csv](07-Standard-Library/04-Json-And-Csv.ipynb)
- [ ] [Pathlib Module](07-Standard-Library/05-Pathlib-Module.ipynb)
- [ ] [Typing And Type Hints](07-Standard-Library/06-Typing-And-Type-Hints.ipynb)
- [ ] [Logging](07-Standard-Library/07-Logging.ipynb)
- [ ] [Enum](07-Standard-Library/08-Enum.ipynb)
- [ ] [Unittest Basics](07-Standard-Library/09-Unittest-Basics.ipynb)
- [ ] [Argparse](07-Standard-Library/10-Argparse.ipynb)
- [ ] [Math And Numeric Modules](07-Standard-Library/11-Math-And-Numeric-Modules.ipynb)
- [ ] [Random And Secrets](07-Standard-Library/12-Random-And-Secrets.ipynb)
- [ ] [Time Module](07-Standard-Library/13-Time-Module.ipynb)
- [ ] [Heapq Bisect Array Queue](07-Standard-Library/14-Heapq-Bisect-Array-Queue.ipynb)
- [ ] [Hashing And Encoding](07-Standard-Library/15-Hashing-And-Encoding.ipynb)
- [ ] [Serialization And Config](07-Standard-Library/16-Serialization-And-Config.ipynb)
- [ ] [Sqlite3](07-Standard-Library/17-Sqlite3.ipynb)
- [ ] [Regular Expressions](07-Standard-Library/18-Regular-Expressions.ipynb)
- [ ] [Text Utilities](07-Standard-Library/19-Text-Utilities.ipynb)
- [ ] [File Utils And Archives](07-Standard-Library/20-File-Utils-And-Archives.ipynb)
- [ ] [Subprocess And Signals](07-Standard-Library/21-Subprocess-And-Signals.ipynb)
- [ ] [Inspect AST And Dis](07-Standard-Library/22-Inspect-AST-And-Dis.ipynb)
- [ ] [Networking Basics](07-Standard-Library/23-Networking-Basics.ipynb)
- [ ] [Ctypes And Memory Mapped Files](07-Standard-Library/24-Ctypes-And-Memory-Mapped-Files.ipynb)
- [ ] [Graphlib Codecs And Misc Modules](07-Standard-Library/25-Graphlib-Codecs-And-Misc-Modules.ipynb)
- [ ] [Modern Python Features 3.10 To 3.13](07-Standard-Library/26-Modern-Python-Features-3.10-To-3.13.ipynb)

**08 NumPy**

- [ ] [Array Basics](08-NumPy/01-Array-Basics.ipynb)
- [ ] [Indexing And Slicing](08-NumPy/02-Indexing-And-Slicing.ipynb)
- [ ] [Reshaping And Manipulation](08-NumPy/03-Reshaping-And-Manipulation.ipynb)
- [ ] [Operations And Broadcasting](08-NumPy/04-Operations-And-Broadcasting.ipynb)
- [ ] [Statistical And Math Functions](08-NumPy/05-Statistical-And-Math-Functions.ipynb)
- [ ] [Linear Algebra](08-NumPy/06-Linear-Algebra.ipynb)
- [ ] [Random Module](08-NumPy/07-Random-Module.ipynb)
- [ ] [Performance And Vectorization](08-NumPy/08-Performance-And-Vectorization.ipynb)
- [ ] [File IO](08-NumPy/09-File-IO.ipynb)
- [ ] [Advanced NumPy](08-NumPy/10-Advanced-NumPy.ipynb)
- [ ] [Strides And Memory Layout](08-NumPy/11-Strides-And-Memory-Layout.ipynb)
- [ ] [Advanced Indexing Ufuncs And Sorting](08-NumPy/12-Advanced-Indexing-Ufuncs-And-Sorting.ipynb)
- [ ] [NumPy Recipes And Real Patterns](08-NumPy/13-NumPy-Recipes-And-Real-Patterns.ipynb)

**09 Pandas**

- [ ] [Series And DataFrame Basics](09-Pandas/01-Series-And-DataFrame-Basics.ipynb)
- [ ] [Selection And Indexing](09-Pandas/02-Selection-And-Indexing.ipynb)
- [ ] [Data Cleaning](09-Pandas/03-Data-Cleaning.ipynb)
- [ ] [Data Transformation](09-Pandas/04-Data-Transformation.ipynb)
- [ ] [GroupBy And Aggregation](09-Pandas/05-GroupBy-And-Aggregation.ipynb)
- [ ] [Merging And Joining](09-Pandas/06-Merging-And-Joining.ipynb)
- [ ] [Reshaping](09-Pandas/07-Reshaping.ipynb)
- [ ] [Time Series](09-Pandas/08-Time-Series.ipynb)
- [ ] [Input Output](09-Pandas/09-Input-Output.ipynb)
- [ ] [Performance And Best Practices](09-Pandas/10-Performance-And-Best-Practices.ipynb)
- [ ] [MultiIndex And Advanced Indexing](09-Pandas/11-MultiIndex-And-Advanced-Indexing.ipynb)
- [ ] [Dtypes Categorical And Nullable](09-Pandas/12-Dtypes-Categorical-And-Nullable.ipynb)
- [ ] [Advanced GroupBy Window And Method Chaining](09-Pandas/13-Advanced-GroupBy-Window-And-Method-Chaining.ipynb)
- [ ] [Text And Datetime Deep Dive](09-Pandas/14-Text-And-Datetime-Deep-Dive.ipynb)
- [ ] [End To End Data Analysis](09-Pandas/15-End-To-End-Data-Analysis.ipynb)

**10 Visualization**

- [ ] [Matplotlib Basics](10-Visualization/01-Matplotlib-Basics.ipynb)
- [ ] [Matplotlib Advanced](10-Visualization/02-Matplotlib-Advanced.ipynb)
- [ ] [Pandas Plotting And Seaborn](10-Visualization/03-Pandas-Plotting-And-Seaborn.ipynb)
- [ ] [Visualization Best Practices](10-Visualization/04-Visualization-Best-Practices.ipynb)

**11 Testing And Tooling**

- [ ] [Pytest In Depth](11-Testing-And-Tooling/01-Pytest-In-Depth.ipynb)
- [ ] [Debugging With Pdb](11-Testing-And-Tooling/02-Debugging-With-Pdb.ipynb)
- [ ] [Profiling And Benchmarking](11-Testing-And-Tooling/03-Profiling-And-Benchmarking.ipynb)
- [ ] [Packaging And Pyproject](11-Testing-And-Tooling/04-Packaging-And-Pyproject.ipynb)
- [ ] [Code Quality](11-Testing-And-Tooling/05-Code-Quality.ipynb)
- [ ] [Documentation And Doctest](11-Testing-And-Tooling/06-Documentation-And-Doctest.ipynb)
- [ ] [Security Basics](11-Testing-And-Tooling/07-Security-Basics.ipynb)

**12 Applied Python**

- [ ] [HTTP Clients And Local Servers](12-Applied-Python/01-HTTP-Clients-And-Local-Servers.ipynb)
- [ ] [Building REST APIs](12-Applied-Python/02-Building-REST-APIs.ipynb)
- [ ] [Async HTTP And Concurrency](12-Applied-Python/03-Async-HTTP-And-Concurrency.ipynb)
- [ ] [Web Scraping On Local HTML](12-Applied-Python/04-Web-Scraping-On-Local-HTML.ipynb)
- [ ] [SQLite With Python](12-Applied-Python/05-SQLite-With-Python.ipynb)
- [ ] [SQLAlchemy Core And ORM](12-Applied-Python/06-SQLAlchemy-Core-And-ORM.ipynb)
- [ ] [Data Validation And Serialization](12-Applied-Python/07-Data-Validation-And-Serialization.ipynb)
- [ ] [CLI Apps And Configuration](12-Applied-Python/08-CLI-Apps-And-Configuration.ipynb)
- [ ] [Automation And Scripting](12-Applied-Python/09-Automation-And-Scripting.ipynb)

[Practice exercises and projects](13-Practice-And-Projects/README.md).
