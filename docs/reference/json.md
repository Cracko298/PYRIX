# JSON

[Index](README.md)

Reading JSON text, such as a web API's response.

## Constants

| Name | Value | Description |
|---|---|---|
| `JSON_OBJECT` | `1` | JsonValue.`type()`: an object. |
| `JSON_ARRAY` | `2` | An array. |
| `JSON_STRING` | `3` | A string. |
| `JSON_NUMBER` | `4` | A number. |
| `JSON_TRUE` | `5` | true. |
| `JSON_FALSE` | `6` | false. |
| `JSON_NULL` | `7` | null. |

```python
doc = parse_json('{"name": "ann"}')
if doc.type() == JSON_OBJECT:
    print("an object")
```

## JsonValue

A value in a parsed JSON document.

```python
doc = parse_json('{"name": "ann", "tags": ["a", "b"]}')
print(doc.get("name").str(), doc.get("tags").count())  # ann 2
```

## parse_json

```python
def parse_json(text: str) -> Optional[JsonValue]
```

The document's top value, or None if the text is not JSON.

```python
doc = parse_json('{"name": "ann", "age": 31}')
if doc is not None:
    print(doc.get("name").str())  # ann
```

## dumps

```python
def dumps(value: any) -> str
```

Serializes native scalar and container values.

## JsonValue.get

```python
def get(self, key: str) -> Optional[JsonValue]
```

An object's member by name, or None.

```python
doc = parse_json('{"a": {"b": 5}}')
print(doc.get("a").get("b").int())  # 5
```

## JsonValue.at

```python
def at(self, index: int) -> Optional[JsonValue]
```

An array's item, or None.

```python
doc = parse_json('[10, 20, 30]')
print(doc.at(1).int())  # 20
```

## JsonValue.count

```python
def count(self) -> int
```

How many members or items it has.

```python
doc = parse_json('[10, 20, 30]')
print(doc.count())  # 3
```

## JsonValue.type

```python
def type(self) -> int
```

Which kind of value it is: one of JSON_.

```python
doc = parse_json('[1, 2]')
print(doc.type() == JSON_ARRAY)  # True
```

## JsonValue.int

```python
def int(self, default: int = 0) -> int
```

Its number as an int, or default.

```python
doc = parse_json('{"n": 7}')
print(doc.get("n").int())  # 7
```

## JsonValue.float

```python
def float(self, default: float = 0.0) -> float
```

Its number as a float, or default.

```python
doc = parse_json('{"pi": 3.5}')
print(doc.get("pi").float())  # 3.5
```

## JsonValue.bool

```python
def bool(self, default: bool = False) -> bool
```

true or false, or default.

```python
doc = parse_json('{"on": true}')
print(doc.get("on").bool())  # True
```

## JsonValue.str

```python
def str(self) -> str
```

A string's text, escapes undone.

```python
doc = parse_json('{"name": "ann"}')
print(doc.get("name").str())  # ann
```

## JsonValue.text

```python
def text(self) -> str
```

The value's JSON text as it is.

```python
doc = parse_json('{"list": [1, 2]}')
print(doc.get("list").text())  # [1, 2]
```

## JsonValue.keys

```python
def keys(self) -> list[str]
```

An object's member names, in order.

```python
doc = parse_json('{"a": 1, "b": 2}')
print(doc.keys())  # ['a', 'b']
```
