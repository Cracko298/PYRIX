# Strings

[Index](README.md)

Methods of `str`. Strings are UTF-8 and immutable; every method returns a new string.

## str.upper

```python
def upper(self) -> str
```

The text in capitals.

```python
print("winter".upper())  # WINTER
```

## str.lower

```python
def lower(self) -> str
```

The text in small letters.

```python
print("WINTER".lower())  # winter
```

## str.strip

```python
def strip(self, chars: Optional[str] = None) -> str
```

Without white space (or any of chars) at either end.

```python
print("  hi  ".strip(), "--hi--".strip("-"))  # hi hi
```

## str.lstrip

```python
def lstrip(self, chars: Optional[str] = None) -> str
```

Without white space (or any of chars) at the start.

```python
print("xxhi".lstrip("x"))  # hi
```

## str.rstrip

```python
def rstrip(self, chars: Optional[str] = None) -> str
```

Without white space (or any of chars) at the end.

```python
print("hi!!".rstrip("!"))  # hi
```

## str.find

```python
def find(self, sub: str) -> int
```

Where sub first appears, or -1.

```python
print("banana".find("na"), "banana".find("x"))  # 2 -1
```

## str.index

```python
def index(self, sub: str) -> int
```

Where sub first appears; a ValueError if it does not.

```python
print("banana".index("n"))  # 2
```

## str.count

```python
def count(self, sub: str) -> int
```

How many times sub appears, not overlapping.

```python
print("banana".count("a"))  # 3
```

## str.replace

```python
def replace(self, old: str, new: str) -> str
```

Every old replaced by new.

```python
print("a-b-c".replace("-", "+"))  # a+b+c
```

## str.split

```python
def split(self, sep: Optional[str] = None, maxsplit: int = -1) -> list[str]
```

The parts between each sep; with no sep, the words between runs of white space. maxsplit: at most that many splits.

```python
print("a,b,c".split(","))  # ['a', 'b', 'c']
print("one two  three".split())  # ['one', 'two', 'three']
```

## str.join

```python
def join(self, items: list[str]) -> str
```

The items with this text between them: ", ".join(names).

```python
print(", ".join(["ann", "bo"]))  # ann, bo
```

## str.startswith

```python
def startswith(self, prefix: str) -> bool
```

Whether the text starts with prefix.

```python
print("hello".startswith("he"))  # True
```

## str.endswith

```python
def endswith(self, suffix: str) -> bool
```

Whether the text ends with suffix.

```python
print("hello".endswith("lo"))  # True
```

## str.zfill

```python
def zfill(self, width: int) -> str
```

Zeros on the left up to width characters, after any sign: "7".zfill(3) is "007".

```python
print("7".zfill(3))  # 007
```

## str.ljust

```python
def ljust(self, width: int, fill: str = " ") -> str
```

Padded on the right up to width characters.

```python
print("ab".ljust(5, ".") + "|")  # ab...|
```

## str.rjust

```python
def rjust(self, width: int, fill: str = " ") -> str
```

Padded on the left up to width characters.

```python
print("ab".rjust(5, ".") + "|")  # ...ab|
```

## str.center

```python
def center(self, width: int, fill: str = " ") -> str
```

Centred in width characters.

```python
print("ab".center(6, "*"))  # **ab**
```

## str.title

```python
def title(self) -> str
```

Each word with a capital first letter.

```python
print("hello world".title())  # Hello World
```

## str.capitalize

```python
def capitalize(self) -> str
```

The first letter a capital, the rest small.

```python
print("hello WORLD".capitalize())  # Hello world
```

## str.swapcase

```python
def swapcase(self) -> str
```

Capitals small and small letters capitals.

```python
print("Hello".swapcase())  # hELLO
```

## str.format

```python
def format(self, *values: any) -> str
```

Python's "{} and {:.2f}".format(a, b): the text must be written in the code (an f-string does the same).

```python
print("{} has {:.1f}%".format("ann", 92.456))  # ann has 92.5%
```

## str.isdigit

```python
def isdigit(self) -> bool
```

Whether it is all digits (and not empty).

```python
print("123".isdigit(), "12a".isdigit())  # True False
```

## str.isalpha

```python
def isalpha(self) -> bool
```

Whether it is all letters (and not empty).

```python
print("abc".isalpha(), "ab1".isalpha())  # True False
```

## str.isspace

```python
def isspace(self) -> bool
```

Whether it is all white space (and not empty).

```python
print("  ".isspace(), "a ".isspace())  # True False
```

## str.isalnum

```python
def isalnum(self) -> bool
```

Whether it is all letters and digits (and not empty).

```python
print("ab1".isalnum(), "a b".isalnum())  # True False
```

## str.isupper

```python
def isupper(self) -> bool
```

Whether it is all capitals (and not empty).

```python
print("ABC".isupper(), "AbC".isupper())  # True False
```

## str.islower

```python
def islower(self) -> bool
```

Whether it is all small letters (and not empty).

```python
print("abc".islower(), "aBc".islower())  # True False
```

## str.chars

```python
def chars(self) -> list[str]
```

Its characters (bytes), each as a str.

```python
print("abc".chars())  # ['a', 'b', 'c']
```
