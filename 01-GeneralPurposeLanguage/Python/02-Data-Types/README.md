# 02 Data Types

[Language index](../README.md)

| Order | Notebook | Covers |
|---|---|---|
| 1 | [Primitive](01-Primitive.ipynb) | int/float/complex/bool/None, integer caching, float precision, `Decimal`/`Fraction`, bitwise ops, memory size |
| 2 | [Strings](02-Strings.ipynb) | String methods, immutability, interning, `join()` vs concatenation performance, Unicode encode/decode, format mini-language, `translate()`, raw strings |
| 3 | [List](03-List.ipynb) | List methods, mutability, over-allocation internals, shallow vs deep copy, list-as-stack vs deque-as-queue, sort stability, comprehension performance |
| 4 | [Tuples](04-Tuples.ipynb) | Tuple methods, immutability nuances, hashability, tuple vs `namedtuple` vs `dataclass` |
| 5 | [Sets](05-Sets.ipynb) | Set methods, `frozenset`, hash table internals, dedup performance |
| 6 | [Dictionary](06-Dictionary.ipynb) | Dict methods, insertion-order guarantee, internals, `setdefault`/`defaultdict`, merge operators, `__missing__` |
| 7 | [Type Casting](07-Type-Casting.ipynb) | Implicit/explicit conversion, casting gotchas, custom `__int__`/`__float__`/`__str__`/`__bool__` |
| 8 | [Comprehensions](08-Comprehensions.ipynb) | List/dict/set/generator comprehensions, walrus in comprehensions, performance and memory tradeoffs |
| 9 | [Unpacking And Packing](09-Unpacking-And-Packing.ipynb) | Sequence unpacking, `*`/`**` packing, swapping, `zip(*matrix)` transpose |
| 10 | [Bytes And Bytearray](10-Bytes-And-Bytearray.ipynb) | `bytes` vs `str`, `bytearray`, `memoryview`, `struct`, endianness, decode errors |
| 11 | [Range And Slice Objects](11-Range-And-Slice-Objects.ipynb) | `range` internals, `slice` objects, slicing rules, slice assignment, custom `__getitem__` |
| 12 | [Mutability And Memory Model](12-Mutability-And-Memory-Model.ipynb) | Names vs objects, aliasing, refcounts, `gc`, `weakref`, `copy` vs `deepcopy`, `tracemalloc` |

## Revise and practise

Each notebook starts with key points, an example, interview questions, and practice. Attempt questions before opening answers; use the detailed walkthrough when you want more depth. Linked exercises are checked from the Python directory with `python -m pytest 13-Practice-And-Projects/tests/test_ex03_collections.py`; add `--solutions` to check reference answers.
