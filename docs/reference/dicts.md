# Dicts

[Index](README.md)

Methods of `dict`. Keys are `int` or `str`; values share one type.

## dict.get

```python
def get(self, key: K, default: V = None) -> V
```

The value for key, or default if it is not there.

```python
scores = {"ann": 10}
print(scores.get("ann"), scores.get("bo", 0))  # 10 0
```

## dict.keys

```python
def keys(self) -> list[K]
```

The keys, in the order they were added.

```python
d = {"a": 1, "b": 2}
print(d.keys())  # ['a', 'b']
```

## dict.values

```python
def values(self) -> list[V]
```

The values, in the order their keys were added.

```python
d = {"a": 1, "b": 2}
print(d.values())  # [1, 2]
```

## dict.items

```python
def items(self) -> list[tuple[K, V]]
```

Key and value pairs, for "for k, v in d.`items()`:".

```python
d = {"a": 1, "b": 2}
print(d.items())  # [('a', 1), ('b', 2)]
```

## dict.pop

```python
def pop(self, key: K) -> V
```

Removes key and returns its value; a KeyError if it is not there.

```python
d = {"a": 1, "b": 2}
print(d.pop("a"), d)  # 1 {'b': 2}
```

## dict.clear

```python
def clear(self) -> None
```

Removes every key.

```python
d = {"a": 1}
d.clear()
print(len(d))  # 0
```

## dict.copy

```python
def copy(self) -> dict[K, V]
```

A new dict with the same keys and values.

```python
a = {"x": 1}
b = a.copy()
b["y"] = 2
print(a, b)  # {'x': 1} {'x': 1, 'y': 2}
```
