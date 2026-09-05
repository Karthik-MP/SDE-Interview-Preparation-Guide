# Python Complete Notes

*A single-file reference covering Python from basics to advanced/interview-depth topics. Convert this `.md` to PDF using any Markdown-to-PDF tool (VS Code "Markdown PDF" extension, Pandoc, Typora, or an online converter).*

---

## Table of Contents

1. [Basics & Syntax](#1-basics--syntax)
2. [Data Types & Variables](#2-data-types--variables)
3. [Operators](#3-operators)
4. [Control Flow](#4-control-flow)
5. [Strings Deep Dive](#5-strings-deep-dive)
6. [Data Structures: List, Tuple, Dict, Set](#6-data-structures-list-tuple-dict-set)
7. [Functions](#7-functions)
8. [Comprehensions](#8-comprehensions)
9. [Iterators & Generators](#9-iterators--generators)
10. [Decorators](#10-decorators)
11. [Context Managers](#11-context-managers)
12. [OOP — Classes & Objects](#12-oop--classes--objects)
13. [OOP — Inheritance & Polymorphism](#13-oop--inheritance--polymorphism)
14. [Dunder (Magic) Methods](#14-dunder-magic-methods)
15. [Static vs Class vs Instance Methods](#15-static-vs-class-vs-instance-methods)
16. [Advanced OOP: Abstract Classes, Mixins, Metaclasses](#16-advanced-oop-abstract-classes-mixins-metaclasses)
17. [Error & Exception Handling](#17-error--exception-handling)
18. [File I/O](#18-file-io)
19. [Modules & Packages](#19-modules--packages)
20. [Memory Model — Copies & the Mutable Default Trap](#20-memory-model--copies--the-mutable-default-trap)
21. [Concurrency: GIL, Threading, Multiprocessing, Asyncio](#21-concurrency-gil-threading-multiprocessing-asyncio)
22. [Performance & Profiling](#22-performance--profiling)
23. [Standard Library Power Tools](#23-standard-library-power-tools)
24. [Type Hints](#24-type-hints)
25. [Testing](#25-testing)
26. [Common "Gotchas" / Anomalies (Interview Traps)](#26-common-gotchas--anomalies-interview-traps)
27. [Best Practices / PEP 8 Cheatsheet](#27-best-practices--pep-8-cheatsheet)

---

## 1. Basics & Syntax

- Python is **interpreted**, **dynamically typed**, and **garbage collected**.
- Indentation (whitespace) defines blocks — no `{}`. Standard is **4 spaces**.
- Statements normally end at a newline; `\` or brackets `()[]{}` allow continuation.
- Comments: `# single line`, `"""docstring / multi-line"""`.
- Entry point convention:

```python
def main():
    print("Hello, World!")

if __name__ == "__main__":
    main()
```

`__name__ == "__main__"` is `True` only when the file is run directly, not when imported.

---

## 2. Data Types & Variables

| Category | Types |
|---|---|
| Numeric | `int`, `float`, `complex` |
| Text | `str` |
| Sequence | `list`, `tuple`, `range` |
| Mapping | `dict` |
| Set | `set`, `frozenset` |
| Boolean | `bool` |
| Binary | `bytes`, `bytearray`, `memoryview` |
| None | `NoneType` |

- Variables are **names bound to objects**, not boxes holding values. `a = b` makes `a` point to the same object as `b`.
- Everything is an object — even functions and classes.
- Check type: `type(x)`, `isinstance(x, int)`.
- Dynamic typing: a name can be rebound to any type at any time.
- Mutable types: `list`, `dict`, `set`, `bytearray`, custom objects (by default).
- Immutable types: `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`.

### Variable scope (LEGB rule)
Python resolves names in this order: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in.

```python
x = "global"
def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)
    inner()
outer()
```

Use `global` to modify a global variable inside a function, `nonlocal` for an enclosing (non-global) variable.

---

## 3. Operators

- Arithmetic: `+ - * / // % **`
- `/` always returns float; `//` is floor division; `%` is modulo.
- Comparison: `== != > < >= <=`
- Logical: `and or not` (short-circuit evaluate)
- Identity: `is`, `is not` — compares **object identity** (memory location), not value.
- Membership: `in`, `not in`
- Bitwise: `& | ^ ~ << >>`
- Assignment operators: `+= -= *= /= //= **= %= &= |= ^= >>= <<=`
- Walrus operator (assignment expression, 3.8+): `if (n := len(data)) > 10:`

**`==` vs `is`:** `==` checks value equality (calls `__eq__`); `is` checks whether two names refer to the *same object*. Small ints (-5 to 256) and interned strings may be cached by CPython, so `is` can appear `True` for equal small ints — never rely on this.

---

## 4. Control Flow

```python
if condition:
    ...
elif other:
    ...
else:
    ...

for item in iterable:
    ...
else:                 # runs if loop completes without `break`
    ...

while condition:
    ...
else:                 # runs if loop completes without `break`
    ...

for i in range(10):
    if i == 5:
        break
    if i % 2 == 0:
        continue
```

- `match` / `case` (structural pattern matching, 3.10+):

```python
match command.split():
    case ["go", direction]:
        move(direction)
    case ["look"]:
        look_around()
    case _:
        print("unknown command")
```

---

## 5. Strings Deep Dive

- Strings are **immutable** sequences of Unicode code points.
- Creation: `'single'`, `"double"`, `'''triple'''`, f-strings `f"{x}"`, raw `r"\n"`, bytes `b"data"`.
- f-strings support expressions and format specs: `f"{value:.2f}"`, `f"{value=}"` (debug, 3.8+).
- Common methods: `.strip() .split() .join() .replace() .lower() .upper() .find() .format() .startswith() .endswith() .encode()`.
- Slicing: `s[start:stop:step]`, negative indices count from the end, `s[::-1]` reverses.
- String concatenation in a loop is O(n²) due to immutability — prefer `''.join(list_of_strings)`.
- `str` vs `bytes`: `str.encode()` → `bytes`, `bytes.decode()` → `str`.

---

## 6. Data Structures: List, Tuple, Dict, Set

### List — mutable, ordered, allows duplicates
```python
lst = [1, 2, 3]
lst.append(4)          # O(1) amortized
lst.insert(0, 0)        # O(n)
lst.pop()                # O(1) from end, O(n) from middle/front
lst.extend([5, 6])
lst.sort(key=lambda x: -x, reverse=False)
sorted(lst)              # returns new list; .sort() mutates in place
```
Implemented as a dynamic array — indexing is O(1), insert/delete in the middle is O(n).

### Tuple — immutable, ordered
```python
t = (1, 2, 3)
t = 1, 2, 3          # parentheses optional
single = (1,)         # trailing comma required for 1-element tuple
```
Used for fixed collections, dict keys (if all elements are hashable), and function return of multiple values (`return a, b`).

### Dict — mutable, ordered (insertion order guaranteed since 3.7), key-value
```python
d = {"a": 1, "b": 2}
d.get("c", 0)          # default without KeyError
d.setdefault("c", 0)
d.items(), d.keys(), d.values()
{k: v for k, v in d.items() if v > 1}
```
Implemented as a hash table — average O(1) lookup/insert/delete. Keys must be **hashable** (immutable).

### Set — mutable, unordered, unique elements
```python
s = {1, 2, 3}
s.add(4); s.discard(2)
s1 | s2   # union
s1 & s2   # intersection
s1 - s2   # difference
s1 ^ s2   # symmetric difference
```
Backed by a hash table too — O(1) average membership test, which is why `in` checks on a `set` beat `in` checks on a `list`.

---

## 7. Functions

```python
def greet(name, greeting="Hello"):     # default argument
    return f"{greeting}, {name}!"

def variadic(*args, **kwargs):          # *args -> tuple, **kwargs -> dict
    print(args, kwargs)

def keyword_only(a, *, b):              # b must be passed as keyword
    ...

def positional_only(a, b, /, c):        # a, b cannot be passed as keyword (3.8+)
    ...
```

- Functions are **first-class objects** — can be assigned, passed, returned.
- **Closures**: an inner function that captures variables from an enclosing scope.

```python
def make_counter():
    count = 0
    def counter():
        nonlocal count
        count += 1
        return count
    return counter

c = make_counter()
c()  # 1
c()  # 2
```

- `lambda` — anonymous, single-expression function: `square = lambda x: x ** 2`.
- Argument unpacking: `func(*list_args, **dict_kwargs)`.

---

## 8. Comprehensions

```python
squares = [x**2 for x in range(10)]                  # list comprehension
evens   = [x for x in range(20) if x % 2 == 0]
sq_dict = {x: x**2 for x in range(5)}                  # dict comprehension
uniq    = {x % 3 for x in range(10)}                    # set comprehension
gen     = (x**2 for x in range(10))                     # generator expression (lazy)
```
Comprehensions are generally faster and more idiomatic ("Pythonic") than an equivalent `for` loop with `.append()`. Nested comprehensions are possible but hurt readability past 2 levels — prefer a loop.

---

## 9. Iterators & Generators

- An **iterable** implements `__iter__`; an **iterator** implements `__iter__` and `__next__` and raises `StopIteration` when exhausted.

```python
class Counter:
    def __init__(self, limit):
        self.limit = limit
        self.n = 0
    def __iter__(self):
        return self
    def __next__(self):
        if self.n >= self.limit:
            raise StopIteration
        self.n += 1
        return self.n
```

- **Generators** — functions using `yield` — are the easy way to build iterators. State is paused/resumed automatically.

```python
def count_up_to(limit):
    n = 1
    while n <= limit:
        yield n
        n += 1

for i in count_up_to(5):
    print(i)
```

- Generators are **memory-efficient**: values are produced lazily, one at a time, instead of building the whole sequence in memory — critical for large/streamed data (e.g. reading a huge file line by line).
- `yield from` delegates to a sub-generator.
- `next(gen)`, `iter(obj)` are the low-level building blocks behind `for` loops.

---

## 10. Decorators

A decorator is a function that **wraps another function** to extend its behavior without modifying its source.

```python
import functools

def deco(fn):
    @functools.wraps(fn)          # preserves fn.__name__, __doc__, etc.
    def wrapper(*args, **kwargs):
        print(f"Calling {fn.__name__}")
        result = fn(*args, **kwargs)
        print(f"{fn.__name__} returned {result}")
        return result
    return wrapper

@deco
def add(a, b):
    return a + b

add(2, 3)
```

`@deco` on `add` is exactly `add = deco(add)`.

- **Decorators with arguments** need an extra wrapping layer:

```python
def repeat(times):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = fn(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def hello():
    print("hi")
```

- Without `functools.wraps`, `wrapper.__name__` becomes `"wrapper"` instead of the original function's name — breaks introspection, debugging tools, and documentation generators.
- Common built-ins: `@staticmethod`, `@classmethod`, `@property`, `@functools.lru_cache`.

---

## 11. Context Managers

Used with `with` to guarantee setup/teardown (e.g. closing files, releasing locks) even if an exception occurs.

### Class-based
```python
class ManagedFile:
    def __init__(self, name):
        self.name = name
    def __enter__(self):
        self.file = open(self.name, "w")
        return self.file
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.file.close()
        return False   # False (or None) re-raises any exception; True suppresses it

with ManagedFile("out.txt") as f:
    f.write("hello")
```

### Generator-based (`contextlib`)
```python
from contextlib import contextmanager

@contextmanager
def managed_file(name):
    f = open(name, "w")
    try:
        yield f          # exactly one yield: code before = __enter__, after = __exit__
    finally:
        f.close()

with managed_file("out.txt") as f:
    f.write("hello")
```

---

## 12. OOP — Classes & Objects

```python
class Dog:
    species = "Canis familiaris"        # class attribute (shared)

    def __init__(self, name, age):       # constructor / instance attributes
        self.name = name
        self.age = age

    def bark(self):                       # instance method (self = the instance)
        return f"{self.name} says Woof!"

d = Dog("Rex", 3)
d.bark()
```
- `self` is the instance, passed automatically — it's a naming convention, not a keyword.
- Class attributes are shared across all instances until an instance attribute of the same name shadows them.
- `__init__` is the initializer (not technically the constructor — that's `__new__`, rarely overridden).

---

## 13. OOP — Inheritance & Polymorphism

```python
class Animal:
    def __init__(self, name):
        self.name = name
    def speak(self):
        raise NotImplementedError

class Cat(Animal):
    def speak(self):
        return f"{self.name} says Meow"

class Puppy(Animal):
    def __init__(self, name, breed):
        super().__init__(name)          # call parent constructor
        self.breed = breed
    def speak(self):
        return f"{self.name} says Yip"

for a in [Cat("Tom"), Puppy("Rex", "Lab")]:
    print(a.speak())                     # polymorphism: same call, different behavior
```
- `super()` gives access to the parent class's methods.
- Python supports **multiple inheritance**: `class C(A, B):`. Method resolution order (MRO) follows the **C3 linearization** algorithm — inspect with `C.__mro__`.
- Duck typing: Python cares whether an object *behaves* like the expected type ("if it quacks like a duck..."), not its declared type — this is why `speak()` above works polymorphically without a common interface being enforced.

---

## 14. Dunder (Magic) Methods

| Method | Purpose |
|---|---|
| `__init__` | Object initialization |
| `__repr__` | Unambiguous debug string (`repr(obj)`, shown in REPL) |
| `__str__` | Human-readable string (`str(obj)`, `print(obj)`) |
| `__eq__`, `__lt__`, `__le__`... | Comparison operators |
| `__len__` | `len(obj)` |
| `__getitem__` / `__setitem__` | `obj[key]` access/assignment |
| `__iter__` / `__next__` | Makes object iterable |
| `__call__` | Makes instance callable like a function |
| `__enter__` / `__exit__` | Context manager protocol |
| `__add__`, `__sub__`... | Operator overloading (`+`, `-`, etc.) |
| `__hash__` | Enables use as dict key / set member |

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __repr__(self):
        return f"Point({self.x}, {self.y})"
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)
    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)
```
If `__repr__` is defined but not `__str__`, Python falls back to `__repr__` for `print()`.

---

## 15. Static vs Class vs Instance Methods

```python
class MyClass:
    count = 0

    def instance_method(self):            # takes self, accesses/modifies instance state
        return self

    @classmethod
    def class_method(cls):                 # takes cls, accesses/modifies class state
        cls.count += 1
        return cls

    @staticmethod
    def static_method(x, y):                # no self/cls — just namespaced under the class
        return x + y
```
- **Instance method**: operates on a specific object (`self`).
- **Class method**: operates on the class itself; commonly used as an **alternate constructor**, e.g. `Date.from_string(...)`.
- **Static method**: doesn't touch instance or class state — it's just a regular function grouped inside the class for organizational purposes.

---

## 16. Advanced OOP: Abstract Classes, Mixins, Metaclasses

### Abstract Base Classes
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        ...

class Circle(Shape):
    def __init__(self, r):
        self.r = r
    def area(self):
        return 3.14159 * self.r ** 2
```
`Shape` cannot be instantiated directly; subclasses **must** implement `area()`.

### Mixins
Small classes meant to be combined via multiple inheritance to add reusable behavior, not meant to stand alone:
```python
class JSONMixin:
    def to_json(self):
        import json
        return json.dumps(self.__dict__)

class User(JSONMixin):
    def __init__(self, name):
        self.name = name
```

### Metaclasses
A metaclass is "the class of a class" — it controls how classes themselves are created (`type` is the default metaclass). Used for things like enforcing coding conventions or building ORMs/frameworks.
```python
class Meta(type):
    def __new__(mcs, name, bases, namespace):
        namespace["created_by"] = "Meta"
        return super().__new__(mcs, name, bases, namespace)

class Foo(metaclass=Meta):
    pass

Foo.created_by   # "Meta"
```

---

## 17. Error & Exception Handling

```python
try:
    risky()
except ValueError as e:
    print(f"Value error: {e}")
except (TypeError, KeyError) as e:
    print(f"Type/Key error: {e}")
else:
    print("Runs if no exception was raised")
finally:
    print("Always runs (cleanup)")
```

- Raise your own: `raise ValueError("bad input")`.
- Custom exceptions:
```python
class InsufficientFundsError(Exception):
    pass

raise InsufficientFundsError("balance too low")
```
- Exception chaining: `raise NewError("...") from original_exception`.
- `assert condition, "message"` — for debugging invariants, stripped out when running with `-O` (don't use for validating user input).
- Exception hierarchy: all exceptions derive from `BaseException`; most user code should derive custom exceptions from `Exception`, not `BaseException` (which also covers `SystemExit`, `KeyboardInterrupt`).

---

## 18. File I/O

```python
with open("file.txt", "r") as f:        # modes: r, w, a, r+, rb, wb...
    content = f.read()
    # or: f.readline(), f.readlines(), or iterate: for line in f:

with open("file.txt", "w") as f:
    f.write("hello\n")

import json
with open("data.json") as f:
    data = json.load(f)
with open("out.json", "w") as f:
    json.dump(data, f, indent=2)

import csv
with open("data.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```
Always prefer `with` — it guarantees the file is closed via `__exit__`, even on exceptions.

---

## 19. Modules & Packages

- A **module** is a single `.py` file; a **package** is a directory with an `__init__.py` (implicit "namespace packages" also allowed since 3.3).
- Import forms: `import module`, `from module import name`, `from module import name as alias`, `from package import submodule`.
- `__init__.py` runs when the package is first imported; can be used to control the public API via `__all__`.
- `sys.path` determines where Python looks for modules; `pip` installs into `site-packages`.
- Virtual environments (`python -m venv env`) isolate project dependencies.

---

## 20. Memory Model — Copies & the Mutable Default Trap

### Shallow vs deep copy
```python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)      # or original[:] / list(original)
deep = copy.deepcopy(original)

shallow[0].append(99)   # affects `original` too — nested lists are SHARED
deep[0].append(99)       # does NOT affect original — fully independent copy
```
Shallow copy duplicates only the **outer** container; nested/mutable elements inside are still references to the same objects. Deep copy recursively duplicates everything.

### The mutable default argument trap
```python
def add_item(item, bucket=[]):     # BUG: default list created ONCE at def time
    bucket.append(item)
    return bucket

add_item(1)   # [1]
add_item(2)   # [1, 2]  <- unexpected! same list reused across calls
```
Default argument values are evaluated **once**, when the function is defined — not on every call. A mutable default (list/dict/set) therefore persists and accumulates state across unrelated calls.

**Fix:**
```python
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

### Garbage collection
CPython uses **reference counting** as the primary mechanism (object freed when refcount hits 0) plus a **cyclic garbage collector** (`gc` module) to detect and clean up reference cycles that refcounting alone can't resolve (e.g. two objects referencing each other).

---

## 21. Concurrency: GIL, Threading, Multiprocessing, Asyncio

### The GIL (Global Interpreter Lock)
CPython's GIL allows only **one thread to execute Python bytecode at a time**, even on multi-core machines. This means:
- **Threads do NOT give true parallelism for CPU-bound work** in CPython.
- Threads *do* help for **I/O-bound work** (network calls, disk reads, DB queries) because the GIL is **released while waiting on I/O**, letting other threads run during that wait.

### When to use what

| Workload | Tool | Why |
|---|---|---|
| I/O-bound, need OS-thread-based concurrency | `threading` | GIL released during I/O wait; simple to reason about with blocking libraries |
| CPU-bound (heavy computation) | `multiprocessing` | Each process has its own interpreter + own GIL → true parallel execution across cores |
| High-concurrency I/O (thousands of connections) | `asyncio` | Single-threaded event loop, cooperative multitasking — avoids thread overhead (memory per thread, context-switch cost) entirely |

```python
# threading — good for I/O-bound (e.g. many HTTP requests)
import threading
t = threading.Thread(target=fetch_url, args=(url,))
t.start(); t.join()

# multiprocessing — good for CPU-bound (e.g. crunching numbers)
from multiprocessing import Pool
with Pool(4) as p:
    results = p.map(cpu_heavy_fn, data_chunks)

# asyncio — good for high-concurrency I/O without per-thread overhead
import asyncio
async def fetch(url):
    async with session.get(url) as resp:
        return await resp.text()

async def main():
    results = await asyncio.gather(*(fetch(u) for u in urls))
```
- `asyncio` workers (e.g. async job queues like Faktory) can handle thousands of concurrent I/O-bound tasks on a single thread because tasks **yield control** at `await` points instead of blocking — no OS thread context-switching cost, no GIL contention between them.
- `multiprocessing` sidesteps the GIL entirely since each process is a separate Python interpreter with its own memory space and its own GIL — but comes with higher memory usage and slower inter-process communication (pickling data across processes).

---

## 22. Performance & Profiling

- **Vectorize over loops**: prefer NumPy/pandas bulk operations over explicit Python `for` loops — bulk ops run in optimized C, avoiding per-element Python bytecode overhead.
```python
# slow
result = [x * 2 for x in big_list]
# fast (NumPy)
import numpy as np
arr = np.array(big_list)
result = arr * 2
```
- **Generators (`yield`)** for memory efficiency when processing large/streamed data — avoid materializing the full dataset in memory.
- **`chunksize`** — when a file/dataset is bigger than available RAM, process it in fixed-size chunks (e.g. `pandas.read_csv(path, chunksize=10000)`) instead of loading everything at once.
- **Measure before optimizing** — don't guess:
```python
import cProfile
cProfile.run("my_function()")

import timeit
timeit.timeit("my_function()", globals=globals(), number=1000)
```
- Other tips: use built-ins (`sum`, `min`, `max`, `sorted`) which are implemented in C; use `set`/`dict` for membership tests instead of `list`; use `str.join()` instead of `+=` in a loop; use `functools.lru_cache` to memoize expensive pure functions.

---

## 23. Standard Library Power Tools

```python
from collections import Counter, defaultdict, namedtuple, deque, OrderedDict

Counter("aabbbcc")                 # {'b': 3, 'a': 2, 'c': 2}
defaultdict(list)                    # auto-creates missing keys with a default factory
namedtuple("Point", "x y")           # lightweight immutable record type
deque(maxlen=5)                       # O(1) append/pop from both ends

import itertools
itertools.chain([1,2], [3,4])          # flatten iterables
itertools.combinations([1,2,3], 2)
itertools.permutations([1,2,3])
itertools.groupby(sorted_data, key=fn)
itertools.count(), itertools.cycle(), itertools.islice()

import functools
functools.reduce(lambda a, b: a + b, [1,2,3,4])
functools.lru_cache(maxsize=None)       # memoization decorator
functools.partial(func, fixed_arg=1)     # pre-fill arguments

import re
re.match(), re.search(), re.findall(), re.sub(), re.compile()

import datetime, os, sys, pathlib, json, logging, random, math, statistics
```

---

## 24. Type Hints

```python
from typing import List, Dict, Optional, Union, Callable, Any, Tuple

def greet(name: str, times: int = 1) -> str:
    return (name + " ") * times

def process(items: List[int]) -> Dict[str, int]:
    ...

def maybe(x: Optional[int] = None) -> Union[int, str]:
    ...

Handler = Callable[[int, int], int]
```
- Type hints are **not enforced at runtime** by default — they're for readability, IDEs, and static checkers like `mypy`.
- Modern syntax (3.9+): `list[int]`, `dict[str, int]` instead of importing from `typing`.
- `dataclasses` reduce boilerplate for typed data containers:
```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int
```

---

## 25. Testing

```python
import unittest

class TestMath(unittest.TestCase):
    def test_add(self):
        self.assertEqual(1 + 1, 2)

if __name__ == "__main__":
    unittest.main()
```

```python
# pytest (more concise, widely used)
def test_add():
    assert 1 + 1 == 2

def test_raises():
    import pytest
    with pytest.raises(ValueError):
        int("not a number")
```
- Fixtures (`@pytest.fixture`) provide reusable setup/teardown.
- Mocking external dependencies: `unittest.mock.patch`, `MagicMock`.

---

## 26. Common "Gotchas" / Anomalies (Interview Traps)

1. **Mutable default arguments** — see [Section 20](#20-memory-model--copies--the-mutable-default-trap).
2. **Late binding closures in loops:**
```python
funcs = [lambda: i for i in range(3)]
[f() for f in funcs]   # [2, 2, 2] not [0, 1, 2] — `i` is looked up at call time
# fix:
funcs = [lambda i=i: i for i in range(3)]
```
3. **`is` vs `==`** — identity vs equality; small-int/string caching makes `is` misleadingly work sometimes for literals — never use `is` for value comparison (except `is None`).
4. **Modifying a list while iterating over it** causes skipped elements:
```python
for x in lst:
    if cond(x):
        lst.remove(x)   # BUG — iterate over lst[:] or build a new list instead
```
5. **Chained comparisons** behave like math notation: `1 < 2 < 3` is `True`, evaluated as `1 < 2 and 2 < 3`.
6. **Integer division truncation**: `-7 // 2` is `-4` (floors toward negative infinity), not `-3`.
7. **`==` on floats**: `0.1 + 0.2 == 0.3` is `False` due to floating-point representation — use `math.isclose()`.
8. **Variable scope in exception blocks**: the exception variable in `except Exc as e:` is deleted automatically at the end of the block (Python 3).
9. **String interning**: not all strings are interned/cached — don't rely on `is` for string equality.
10. **Circular imports**: two modules importing each other can partially fail depending on import order — restructure code or import inside functions to break the cycle.

---

## 27. Best Practices / PEP 8 Cheatsheet

- 4 spaces per indent level, no tabs.
- `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants.
- Max line length ~79–99 chars (project dependent — Black formatter defaults to 88).
- One import per line; group as: stdlib, third-party, local — separated by blank lines.
- Avoid bare `except:` — catch specific exceptions.
- Prefer f-strings over `%` formatting or `.format()`.
- Use `is None` / `is not None`, not `== None`.
- Write docstrings for public modules, classes, and functions.
- Use a linter/formatter: `black`, `flake8`/`ruff`, `isort`, `mypy`.

---

*End of notes. To generate a PDF: open this file in VS Code with the "Markdown PDF" extension and export, or run `pandoc python_complete_notes.md -o python_notes.pdf` if you have Pandoc + a LaTeX engine installed.*