# Lists

[Index](README.md)

Methods of `list`. A list holds items of one type.

## list.append

```python
def append(self, item: T) -> None
```

Adds an item at the end.

```python
xs = [1, 2]
xs.append(3)
print(xs)  # [1, 2, 3]
```

## list.pop

```python
def pop(self, index: int = -1) -> T
```

Removes and returns the item at index (the last one if none is given).

```python
xs = [1, 2, 3]
print(xs.pop(), xs)  # 3 [1, 2]
```

## list.insert

```python
def insert(self, index: int, item: T) -> None
```

Puts item before index.

```python
xs = [1, 3]
xs.insert(1, 2)
print(xs)  # [1, 2, 3]
```

## list.remove

```python
def remove(self, item: T) -> None
```

Removes the first item equal to item; a ValueError if there is none.

```python
xs = [1, 2, 3]
xs.remove(2)
print(xs)  # [1, 3]
```

## list.index

```python
def index(self, item: T) -> int
```

Where item first is; a ValueError if it is not there.

```python
xs = [10, 20, 30]
print(xs.index(20))  # 1
```

## list.count

```python
def count(self, item: T) -> int
```

How many items equal item.

```python
xs = [1, 2, 1, 1]
print(xs.count(1))  # 3
```

## list.sort

```python
def sort(self, key: any = None, reverse: bool = False) -> None
```

Sorts the list in place (ints, floats or strs), smallest first; key as for `sorted()`.

```python
words = ["pear", "fig", "apple"]
words.sort(key=len)
print(words)  # ['fig', 'pear', 'apple']
```

## list.reverse

```python
def reverse(self) -> None
```

Reverses the list in place.

```python
xs = [1, 2, 3]
xs.reverse()
print(xs)  # [3, 2, 1]
```

## list.clear

```python
def clear(self) -> None
```

Removes every item.

```python
xs = [1, 2, 3]
xs.clear()
print(len(xs))  # 0
```

## list.copy

```python
def copy(self) -> list[T]
```

A new list with the same items.

```python
a = [1, 2]
b = a.copy()
b.append(3)
print(a, b)  # [1, 2] [1, 2, 3]
```

## list.extend

```python
def extend(self, other: list[T]) -> None
```

Adds other's items at the end.

```python
xs = [1]
xs.extend([2, 3])
print(xs)  # [1, 2, 3]
```
