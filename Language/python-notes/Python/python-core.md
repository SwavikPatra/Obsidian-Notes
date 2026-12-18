---
tags: [python, interview, core]
status: learning
last-reviewed: 2026-11-05
---
---

## title: Python Core Mechanics & Memory Model aliases: [Python Memory Model, Python Core Interview Notes] tags: [python, interview, core, memory-model] status: learning created: 2026-11-05 last-reviewed: 2026-12-16

# Deep-Dive Guide to Python Core Mechanics & Memory Model

Understanding how Python handles memory, object identity, data structures, and function parameters is critical for writing bug-free code and for acing interviews.

> [!abstract] Map of this note
> 
> 1. [[#1. Reference Mechanics & Memory Architecture]]
> 2. [[#2. Mutability vs. Immutability]]
> 3. [[#3. Value Equality (==) vs. Identity (is)]]
> 4. [[#4. Shallow Copy vs. Deep Copy]]
> 5. [[#5. Pass-by-Object-Reference]]
> 6. [[#6. The Mutable Default Argument Bug]]
> 7. [[#7. Collection Internals & Hashability]]
> 8. [[#8. Slicing, Unpacking & Variadic Parameters]]
> 9. [[#9. `+=` vs `+` on Lists]]
> 10. [[#10. Memory Management: Reference Counting & Garbage Collection]]
> 11. [[#11. Late-Binding Closures]]
> 12. [[#12. Further Reading (Hints Only)]]

---

## 1. Reference Mechanics & Memory Architecture

In Python, variables are not named storage boxes containing raw values. Instead, **variables are references (pointers) to objects stored on the heap**.

### 1.1 Variables as References

When you write `x = [1, 2, 3]`, Python performs three distinct actions:

1. Allocates a `list` object in memory containing references to the integer objects `1`, `2`, and `3`.
2. Determines the identity of this new list object (in CPython, its memory address, retrievable via `id(x)`).
3. Binds the name `x` in the local/global namespace dictionary to that object.

```python
a = [10, 20, 30]
b = a  # Copying the REFERENCE, not the list!

# 'a' and 'b' now point to the exact same object
print(id(a) == id(b))  # True

# Modifying the underlying object through 'b' impacts 'a'
b.append(40)
print(a)  # [10, 20, 30, 40]
```

### 1.2 Reassignment vs. Mutation

It is crucial to distinguish between **mutating an object** and **rebinding a name**:

- **Mutation:** Alters the contents of the existing object without changing its identity (`id()`).
- **Reassignment (rebinding):** Binds the name to a completely different object, leaving the original untouched (or eligible for garbage collection if no references remain).

```python
# --- Mutation ---
lst = [1, 2]
old_id = id(lst)
lst.append(3)
print(id(lst) == old_id)  # True (same object, modified in place)

# --- Reassignment ---
lst = [1, 2, 3]
print(id(lst) == old_id)  # False (new object bound to 'lst')
```

---

## 2. Mutability vs. Immutability

Every object in Python has three core properties:

1. **Identity (`id`)**: unique for the object's lifetime, never changes.
2. **Type (`type`)**: defines supported operations, never changes.
3. **Value**: the data contained within the object.

Whether an object's **value** can change decides if it is **mutable** or **immutable**.

### 2.1 Overview of Built-in Types

|Category|Data Types|Behavior on Modification|
|:--|:--|:--|
|**Mutable**|`list`, `dict`, `set`, `bytearray`, most custom objects|Modified in place. Identity stays constant.|
|**Immutable**|`int`, `float`, `complex`, `str`, `tuple`, `frozenset`, `bytes`, `bool`|Cannot be altered. Any operation returns a _new_ object.|

### 2.2 Immutable Reassignment Mechanics

Integer arithmetic or string concatenation creates a new object rather than altering the existing one:

```python
count = 5
print(id(count))  # identity A

count += 1        # equivalent to: count = count + 1
print(id(count))  # identity B (a new int object 6 was bound to 'count')
```

### 2.3 Edge Case: Immutable Containers with Mutable Elements

A `tuple` is immutable, meaning its **array of references** cannot change. But if one reference points to a mutable object (like a list), that nested object _can_ still be modified.

```python
tup = (1, [10, 20])

# tup[0] = 2  # TypeError: cannot reassign tuple elements

tup[1].append(30)  # works: we mutate the list, not the tuple
print(tup)  # (1, [10, 20, 30])
```

> [!note] Hashability link A tuple containing a list is **unhashable**, because its hash depends on its contents. See [[#7.3 Hashability & Dictionary Keys]].

---

## 3. Value Equality (`==`) vs. Identity (`is`)

### 3.1 Detailed Comparison

- **`==` (value equality)** asks: _"Do these two objects hold equivalent data?"_
    - Calls the left operand's `__eq__()` under the hood: `a.__eq__(b)`.
    - Can be overridden in custom classes.
- **`is` (identity)** asks: _"Are these two names bound to the exact same object?"_
    - Compares identities: `id(a) == id(b)`.
    - Cannot be overridden. It is a fast pointer comparison in CPython.

```python
list_a = [1, 2, 3]
list_b = [1, 2, 3]

print(list_a == list_b)  # True  -> equal values
print(list_a is list_b)  # False -> distinct list objects
```

### 3.2 Integer & String Interning (CPython Optimization)

CPython reuses certain small, immutable objects to save memory and time.

```python
# Integers from -5 to 256 (inclusive) are pre-allocated by CPython
x = 256
y = 256
print(x is y)  # True (shared cached object)

# Outside that range, behavior is NOT something to rely on
a = int("1000")
b = int("1000")
print(a is b)  # False (two separate int objects)
```

> [!warning] Don't rely on `is` for numbers Whether `a = 1000; b = 1000; a is b` is `True` or `False` depends on context. In a single script or function, CPython may fold identical constants into **one** object and print `True`. In the REPL, separate lines usually print `False`. This is an **implementation detail**. The takeaway is: never use `is` to compare numbers or strings.

> [!tip] Best practice Use `is` only for singletons: `None`, and rarely `True`/`False`. Write `if var is None:`. For booleans, prefer plain `if flag:`.

---

## 4. Shallow Copy vs. Deep Copy

### 4.1 Shallow Copy (`copy.copy`)

A **shallow copy** creates a new outer container, but fills it with **references to the same nested objects** from the original.

```python
import copy

original = [[1, 2], [3, 4]]
shallow = copy.copy(original)  # also: original.copy() or original[:]

print(original is shallow)         # False (outer containers differ)
print(original[0] is shallow[0])   # True  (inner lists are shared)

shallow[0].append(99)
print(original)  # [[1, 2, 99], [3, 4]]  <- original affected!
```

### 4.2 Deep Copy (`copy.deepcopy`)

A **deep copy** recursively duplicates the outer container **and** every nested object, creating a fully isolated structure.

```python
import copy

original = [[1, 2], [3, 4]]
deep = copy.deepcopy(original)

print(original[0] is deep[0])  # False

deep[0].append(888)
print(original)  # [[1, 2], [3, 4]]
print(deep)      # [[1, 2, 888], [3, 4]]
```

---

## 5. Pass-by-Object-Reference

> [!question] Classic interview question _"Is Python pass by value or pass by reference?"_
> 
> **Answer:** Neither, strictly. Python passes **a copy of the reference to the object** (also called _pass by assignment_ or _pass by object reference_). The parameter name inside the function is a new name bound to the **same object** the caller passed.

This gives two behaviors, and they follow directly from [[#1.2 Reassignment vs. Mutation]]:

- **Mutating** the object inside the function is visible to the caller (same object).
- **Rebinding** the parameter inside the function is NOT visible to the caller (only the local name moves).

```python
def mutate(items):
    items.append(99)   # mutation: caller sees this

def rebind(items):
    items = [0, 0, 0]  # rebinding: only the local name changes

nums = [1, 2, 3]
mutate(nums)
print(nums)  # [1, 2, 3, 99]

rebind(nums)
print(nums)  # [1, 2, 3, 99]  <- unchanged
```

> [!info] Immutable arguments For immutable objects (`int`, `str`, `tuple`), you cannot mutate them, so any "change" inside a function is always a rebind and never affects the caller.

---

## 6. The Mutable Default Argument Bug

One of the most common Python bugs: using a mutable object (`list`, `dict`, `set`) as a default parameter value.

### 6.1 Why the Bug Happens

Default parameter expressions are **evaluated once, when the `def` statement runs** (at module load), _not_ on each call. The default value is stored on the function object in its `__defaults__` attribute.

```python
# BUGGY
def add_item(item, item_list=[]):
    item_list.append(item)
    return item_list

print(add_item("Apple"))   # ['Apple']
print(add_item("Banana"))  # ['Apple', 'Banana']  <- UNEXPECTED!

print(add_item.__defaults__)  # (['Apple', 'Banana'],)  <- the shared list
```

### 6.2 The Idiomatic Fix: Sentinel `None`

Use `None` as the default and create a fresh object inside the function body:

```python
# CORRECT
def add_item_fixed(item, item_list=None):
    if item_list is None:
        item_list = []  # fresh list on every call
    item_list.append(item)
    return item_list

print(add_item_fixed("Apple"))   # ['Apple']
print(add_item_fixed("Banana"))  # ['Banana']
```

> [!tip] Related trap The same "evaluated once" idea explains [[#11. Late-Binding Closures]]: both bugs come from expecting something to be evaluated _per call_ when it is not.

---

## 7. Collection Internals & Hashability

### 7.1 `list` vs. `tuple` Memory Mechanics

Both store a contiguous array of **pointers** to objects.

- **`list` (dynamic pointer array)**
    - To make `append()` amortized $O(1)$, Python **over-allocates** spare slots.
    - When the array fills, CPython allocates a larger block and copies the pointers over.
    - Inserting or deleting at arbitrary positions (e.g. `insert(0, val)`) shifts all later pointers: $O(n)$.
- **`tuple` (fixed pointer array)**
    - Fixed size at creation, no over-allocation.
    - Smaller memory footprint and faster creation than a list.

### 7.2 `dict` and `set` Mechanics (Hash Tables)

`dict` and `set` are built on **hash tables**. Since Python 3.6 (guaranteed in the language from **3.7**), dicts use a compact two-array layout (an `indices` array plus an `entries` array) that **preserves insertion order** while keeping $O(1)$ average lookups.

#### How a lookup works

1. **Compute hash:** Python calls `hash(key)` to get an integer hash code.
2. **Find the slot:** The table size is always a power of two, so the slot index is computed with a bitmask: `index = hash(key) & (table_size - 1)`.
3. **Verify the match:** Go to that slot. If the slot is occupied by a different key (a _collision_), Python uses **open addressing with probing** to find the next candidate slot. A match is confirmed with identity first, then `==`.

> [!info] Worst case $O(1)$ is the _average_. With many collisions, lookups can degrade to $O(n)$, which is why good hash functions matter.

### 7.3 Hashability & Dictionary Keys

Because hash tables place objects by hash code, **a key's hash must stay constant for its entire lifetime**. If a key's data changed after insertion, its hash would change and the key would be stranded in the wrong slot, effectively unfindable.

#### The Hash Contract

For an object to be a valid dict key or set element:

1. It implements `__hash__()` returning an integer that never changes during its lifetime.
2. It implements `__eq__()` to resolve collisions.
3. **Invariant:** if `a == b`, then `hash(a) == hash(b)` **must** be true. (The reverse is not required.)

```python
bad_dict = {}
try:
    bad_dict[[1, 2]] = "data"
except TypeError as e:
    print(e)  # unhashable type: 'list'
```

#### Custom Hashable Class

```python
class UserIdentifier:
    def __init__(self, user_id: int):
        self._user_id = user_id  # treat as read-only after creation

    def __hash__(self):
        return hash(self._user_id)  # hash from the immutable attribute

    def __eq__(self, other):
        return isinstance(other, UserIdentifier) and self._user_id == other._user_id

user_key = UserIdentifier(101)
user_db = {user_key: "Alice"}
print(user_db[user_key])  # Alice
```

> [!warning] The silent `__hash__ = None` trap If you define `__eq__` in a class **without** defining `__hash__`, Python automatically sets `__hash__` to `None`, making instances **unhashable**. If you want a class with custom equality to be usable as a dict key, define both.
> 
> ```python
> class P:
>     def __eq__(self, other):
>         return True
> 
> {P(): 1}  # TypeError: unhashable type: 'P'
> ```

### 7.4 Time Complexity Cheat Sheet

|Data Structure|Access by Index|Search (`x in container`)|Insert / Append|Delete|
|:--|:--|:--|:--|:--|
|**`list`**|$O(1)$|$O(n)$|Amortized $O(1)$ at end; $O(n)$ at arbitrary index|$O(n)$|
|**`tuple`**|$O(1)$|$O(n)$|N/A (immutable)|N/A (immutable)|
|**`dict`**|N/A|$O(1)$ avg by key; $O(n)$ by value|$O(1)$ avg|$O(1)$ avg|
|**`set`**|N/A|$O(1)$ avg|$O(1)$ avg|$O(1)$ avg|

---

## 8. Slicing, Unpacking & Variadic Parameters

### 8.1 Slicing (`sequence[start:stop:step]`)

Slicing creates a **shallow copy** of a sub-sequence.

- `start`: where the slice begins (inclusive). Default `0`.
- `stop`: where the slice ends (**exclusive**). Default: length.
- `step`: stride between items. Default `1`.

```python
numbers = [0, 10, 20, 30, 40, 50]

print(numbers[1:4])   # [10, 20, 30]
print(numbers[::2])   # [0, 20, 40]
print(numbers[::-1])  # [50, 40, 30, 20, 10, 0]  (reversed)
```

Under the hood, bracket notation calls `__getitem__()` with a `slice` object:

```python
sub_1 = numbers[1:4:2]
sub_2 = numbers.__getitem__(slice(1, 4, 2))
print(sub_1 == sub_2)  # True
```

### 8.2 Unpacking Operators (`*` and `**`)

#### Extended iterable unpacking

```python
first, *middle, last = [1, 2, 3, 4, 5]
print(first)   # 1
print(middle)  # [2, 3, 4]  (always captured as a list)
print(last)    # 5
```

#### Merging literals

```python
list1 = [1, 2]
list2 = [3, 4]
combined_list = [*list1, *list2]  # [1, 2, 3, 4]

dict1 = {"a": 1, "b": 2}
dict2 = {"b": 99, "c": 3}
merged_dict = {**dict1, **dict2}  # {'a': 1, 'b': 99, 'c': 3}  (rightmost wins)
merged_dict = dict1 | dict2       # same result, Python 3.9+
```

### 8.3 Variadic Parameters (`*args` and `**kwargs`)

- `*args` captures extra **positional** arguments into a **`tuple`**.
- `**kwargs` captures extra **keyword** arguments into a **`dict`**.

```python
def process_data(primary_id, *args, **kwargs):
    print(f"Primary ID: {primary_id}")
    print(f"Extra positional (tuple): {args}")
    print(f"Extra keywords (dict): {kwargs}")

process_data(101, "extra1", "extra2", verbose=True, environment="prod")
# Primary ID: 101
# Extra positional (tuple): ('extra1', 'extra2')
# Extra keywords (dict): {'verbose': True, 'environment': 'prod'}
```

### 8.4 Parameter Ordering Rule

Python requires a strict ordering in function signatures:

1. Positional-only parameters (before `/`, Python 3.8+)
2. Standard positional-or-keyword parameters
3. `*args`
4. Keyword-only parameters (after `*args` or a bare `*`)
5. `**kwargs`

```python
def correct_signature(p1, p2, *args, kw_only_param, **kwargs):
    pass

def strict_signature(pos_only, /, normal, *, kw_only):
    pass  # pos_only can't be passed by name; kw_only must be
```

---

## 9. `+=` vs `+` on Lists

For **mutable** types, `+=` and `+` behave differently:

- `a += b` calls `a.__iadd__(b)`, which **mutates `a` in place** (same object).
- `a = a + b` calls `a.__add__(b)`, which builds a **new list** and rebinds `a`.

```python
a = [1, 2]
b = a            # b and a share the same list

a += [3]         # in-place: b sees it too
print(b)         # [1, 2, 3]

a = a + [4]      # new list: a is rebound, b keeps the old one
print(a)         # [1, 2, 3, 4]
print(b)         # [1, 2, 3]
```

For **immutable** types (`int`, `str`, `tuple`) there is no `__iadd__`, so `+=` falls back to `+` and rebinds, creating a new object.

> [!bug] Gotcha: `+=` on a list inside a tuple
> 
> ```python
> t = (1, [2])
> t[1] += [3]   # raises TypeError, BUT...
> print(t)      # (1, [2, 3])  <- the list WAS mutated before the error
> ```
> 
> The in-place `__iadd__` succeeds on the list, then the tuple item assignment fails.

---

## 10. Memory Management: Reference Counting & Garbage Collection

CPython manages memory with **two cooperating mechanisms**.

### 10.1 Reference Counting (primary)

Every object stores a **reference count**: how many references point to it. When the count drops to **0**, the object is freed _immediately_.

```python
import sys

x = []
print(sys.getrefcount(x))  # 2 (the name 'x' + the temporary argument reference)

y = x
print(sys.getrefcount(x))  # 3

del y
print(sys.getrefcount(x))  # 2
```

> [!note] `sys.getrefcount()` always reports **one more** than you expect, because passing the object as an argument adds a temporary reference.

### 10.2 The Cyclic Garbage Collector (backup)

Reference counting cannot free **reference cycles**: objects that reference each other keep each other's counts above zero.

```python
a = []
b = []
a.append(b)   # a -> b
b.append(a)   # b -> a  (cycle)
del a, b      # refcounts never hit 0, so refcounting alone can't free them
```

CPython's separate **cyclic GC** (the `gc` module) periodically finds unreachable cycles and frees them. It is generational: it tracks objects in 3 generations, scanning younger objects more often than older ones.

```python
import gc
gc.collect()  # manually trigger a collection (rarely needed)
```

---

## 11. Late-Binding Closures

A closure looks up the variable **when the inner function is called**, not when it is defined. So functions created in a loop all see the loop variable's **final** value.

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])  # [2, 2, 2]   <- NOT [0, 1, 2]
```

All three lambdas share the same `i`, which ends at `2` after the loop.

### Fix: bind the value at definition time

```python
# Option 1: default argument (evaluated at definition, like the default-arg bug in section 6)
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])  # [0, 1, 2]

# Option 2: functools.partial
from functools import partial
funcs = [partial(lambda i: i, i) for i in range(3)]
print([f() for f in funcs])  # [0, 1, 2]
```

> [!tip] Connection to section 6 Here the _default-argument_ "evaluated once at definition" behavior is used as a **feature** to freeze the value. In section 6 the same behavior is the **bug**.

---

## 12. Further Reading (Hints Only)

Topics worth looking up later, not covered in depth here:

- **[[Python GIL]]**: the Global Interpreter Lock; why CPython threads don't give CPU parallelism. _(interview-relevant)_
- **[[Python **slots**]]**: restricts instance attributes to save memory by skipping the per-instance `__dict__`.
- **[[Python weakref]]**: references that don't increase the refcount, useful for caches.

---

## Quick Interview Cheat Sheet

| Question                                       | One-line answer                                                           |
| :--------------------------------------------- | :------------------------------------------------------------------------ |
| Pass by value or reference?                    | Neither; pass by object reference (see [[#5. Pass-by-Object-Reference]]). |
| `==` vs `is`?                                  | Value equality vs same object identity.                                   |
| Why is `def f(x=[])` bad?                      | Default evaluated once, so the list is shared across calls.               |
| Shallow vs deep copy?                          | Shallow copies the outer container only; deep copies nested objects too.  |
| Why can't a list be a dict key?                | It's mutable, so it's unhashable.                                         |
| `a += b` vs `a = a + b` on lists?              | In-place mutation vs new object.                                          |
| How does CPython free memory?                  | Reference counting, plus a cyclic GC for cycles.                          |
| Why do loop lambdas all return the last value? | Late-binding closures.                                                    |