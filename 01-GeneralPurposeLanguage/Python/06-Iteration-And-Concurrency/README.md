# 06 Iteration And Concurrency

Iterators, generators, functional tools, threads, processes, and async execution. Follow the numbered order; the later concurrency notebooks build on the overview.

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Iterators](01-Iterators.ipynb) | Iterator protocol (`__iter__`/`__next__`), `StopIteration`, custom iterators, `itertools.tee` |
| 2 | [Generators](02-Generators.ipynb) | `yield`, generator expressions, `send`/`throw`/`close`, `yield from`, lazy pipelines |
| 3 | [Itertools And Functools](03-Itertools-And-Functools.ipynb) | `itertools`/`functools` toolbox — `chain`, `groupby`, `reduce`, `lru_cache`, `partial`, `singledispatch` |
| 4 | [Multithreading And Multiprocessing](04-Multithreading-And-Multiprocessing.ipynb) | `threading`, `multiprocessing`, the GIL, locks, deadlocks, `queue.Queue`, executors |
| 5 | [Async Await](05-Async-Await.ipynb) | `asyncio`, coroutines, `gather`/`create_task`, async context managers, `asyncio.Lock`, cancellation |
| 6 | [Threading Primitives](06-Threading-Primitives.ipynb) | Race conditions, `Lock`/`RLock`/`Event`/`Condition`/`Semaphore`/`Barrier`, futures in depth, deadlock detection |
| 7 | [Multiprocessing Pool And Shared State](07-Multiprocessing-Pool-And-Shared-State.ipynb) | Start methods, `Pool`, `Value`/`Array`/`shared_memory`/`Manager`, pickling limits, serial vs pool |
| 8 | [Asyncio Advanced](08-Asyncio-Advanced.ipynb) | `TaskGroup`, `timeout`, `Semaphore`, cancellation, async mistakes, localhost streams, async subprocess, `contextvars` |

## Revise and practise

Start with iterators, generators, thread/process basics, and async/await. The detailed threading primitives, process-pool shared state, and advanced asyncio notebooks are advanced. Each notebook includes revision notes, an example, interview questions, and practice.

From the Python directory run `python -m pytest 13-Practice-And-Projects/tests/test_ex07_iterators_generators_decorators.py 13-Practice-And-Projects/tests/test_ex09_concurrency_and_async.py` to check your work; add `--solutions` to check reference answers. The multiprocessing scripts remain beside their notebooks.
