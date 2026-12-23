# Built-in functions

[Index](README.md)

Available everywhere, with no import.

## print

```python
def print(*values: any, sep: str = " ", end: str = "\n") -> None
```

Writes the values to the console (the top screen unless `console()` chose another), separated by sep and followed by end. Lists, tuples and dicts print as Python shows them.

```python
print("score:", 120)  # score: 120
print("a", "b", sep="-", end="!\n")  # a-b!
```

## len

```python
def len(x: any) -> int
```

The number of items in a str, list, tuple or dict.

```python
print(len("abc"), len([1, 2]), len({"a": 1}))  # 3 2 1
```

## range

```python
def range(start: int, stop: int = 0, step: int = 1) -> list[int]
```

The integers from start up to (not including) stop. With one argument, from 0 to it. In a for loop no list is made.

```python
print(list(range(2, 8, 2)))  # [2, 4, 6]
print(list(range(3)))  # [0, 1, 2]
```

## str

```python
def str(x: any) -> str
```

A value as text: str(42) is "42", str(1.5) is "1.5", str(True) is "True".

```python
print(str(42) + "!", str(1.5))  # 42! 1.5
```

## int

```python
def int(x: any) -> int
```

A float rounded toward zero, a bool as 0 or 1, or a str's number ("42", "-7", "0x1F"). A str that is not a number stops the program with a ValueError.

```python
print(int("42"), int(3.9), int(True))  # 42 3 1
```

## float

```python
def float(x: any) -> float
```

An int or a str ("3.25") as a float.

```python
print(float(3), float("3.25"))  # 3.0 3.25
```

## bool

```python
def bool(x: any) -> bool
```

False for 0, 0.0, "", an empty list or dict, and None; True otherwise.

```python
print(bool(0), bool("a"), bool([]))  # False True False
```

## abs

```python
def abs(x: any) -> any
```

The value without its sign (int or float).

```python
print(abs(-7), abs(-2.5))  # 7 2.5
```

## min

```python
def min(a: any, b: any = None) -> any
```

The smallest of the values (any number of them), or the smallest item of a list.

```python
print(min(4, 9), min([5, 2, 8]))  # 4 2
```

## max

```python
def max(a: any, b: any = None) -> any
```

The largest of the values (any number of them), or the largest item of a list.

```python
print(max(4, 9), max([5, 2, 8]))  # 9 8
```

## sum

```python
def sum(items: list[T]) -> T
```

The total of a list of ints or floats.

```python
print(sum([1, 2, 3, 4]))  # 10
```

## sorted

```python
def sorted(items: list[T], key: any = None, reverse: bool = False) -> list[T]
```

A sorted copy of a list (ints, floats or strs), smallest first. key: a def or lambda giving each item's sort value, as in sorted(players, key=lambda p: p.score). The sort is stable.

```python
print(sorted([3, 1, 2], reverse=True))  # [3, 2, 1]
print(sorted(["pear", "fig"], key=len))  # ['fig', 'pear']
```

## pow

```python
def pow(x: any, y: any) -> any
```

x ** y: an int for ints, else a float.

```python
print(pow(2, 10), pow(9.0, 0.5))  # 1024 3.0
```

## reversed

```python
def reversed(items: list[T]) -> list[T]
```

A copy of a list in the opposite order.

```python
print(reversed([1, 2, 3]))  # [3, 2, 1]
```

## any

```python
def any(items: list[bool]) -> bool
```

Whether any item is True: any([e.hp == 0 for e in enemies]).

```python
print(any([False, True, False]))  # True
```

## all

```python
def all(items: list[bool]) -> bool
```

Whether every item is True (also for an empty list).

```python
print(all([True, True, False]))  # False
```

## divmod

```python
def divmod(a: int, b: int) -> tuple[int, int]
```

(a // b, a % b).

```python
q, r = divmod(17, 5)
print(q, r)  # 3 2
```

## enumerate

```python
def enumerate(items: list[T]) -> list[tuple[int, T]]
```

Index and item pairs, for "for i, item in enumerate(items):". In a for loop no list is made.

```python
for i, name in enumerate(["ann", "bo"]):
    print(i, name)
```

## zip

```python
def zip(a: list[T], b: list[U]) -> list[tuple[T, U]]
```

Pairs of items from two lists, as long as the shorter.

```python
for name, score in zip(["ann", "bo"], [10, 20]):
    print(name, score)
```

## list

```python
def list(items: any = None) -> list[T]
```

A new list: empty, a copy of a list, the characters of a str, or a range's numbers.

```python
print(list("abc"))  # ['a', 'b', 'c']
print(list(range(3)))  # [0, 1, 2]
```

## dict

```python
def dict() -> dict[K, V]
```

A new, empty dict (give its type: d: dict[str, int] = `dict()`).

```python
ages: dict[str, int] = dict()
ages["ann"] = 31
print(ages)  # {'ann': 31}
```

## chr

```python
def chr(code: int) -> str
```

The character with that code (UTF-8, up to U+FFFF).

```python
print(chr(65))  # A
```

## ord

```python
def ord(ch: str) -> int
```

The code of a str's first character.

```python
print(ord("A"))  # 65
```

## rgb

```python
def rgb(r: int, g: int, b: int) -> int
```

A colour from red, green and blue, each 0 to 255.

```python
clear(rgb(20, 24, 40))
```

## rgba

```python
def rgba(r: int, g: int, b: int, a: int) -> int
```

A colour with alpha (0 clear to 255 solid), for images.

```python
tint = rgba(255, 255, 255, 128)
```

## isinstance

```python
def isinstance(x: any, t: any) -> bool
```

Always known when compiling: whether x's type is t.

```python
xs = [1, 2]
print(isinstance(3, int), isinstance(xs, list[int]), isinstance("a", int))  # True True False
```

## console

```python
def console(screen: int = TOP) -> None
```

Puts `print()`'s console on a screen and clears it.

```python
console(BOTTOM)
print("log lines go to the touchscreen")
```

## assert_true

```python
def assert_true(cond: bool, message: str = None) -> None
```

Stops the program with an AssertionError when cond is false (the assert statement does the same).

```python
lives = 3
assert_true(lives > 0, "out of lives")
```
