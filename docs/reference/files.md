# Files

[Index](README.md)

Use `data/...` for read-only bundled files. Use an SD path such as `/Aurora/Apps/C/MyGame/save.txt` for saves.

## read_file

```python
def read_file(path: str) -> Optional[str]
```

A whole file as a str, or None if it could not be read.

```python
data = read_file(app_dir() + "/save.txt")
if data is not None:
    print(data)
```

## write_file

```python
def write_file(path: str, data: str) -> bool
```

Writes a whole file, replacing it; whether it worked.

```python
ok = write_file(app_dir() + "/save.txt", "42")
```

## append_file

```python
def append_file(path: str, data: str) -> bool
```

Adds data to the end of a file, making it if needed.

```python
append_file(app_dir() + "/log.txt", "started\n")
```

## exists

```python
def exists(path: str) -> bool
```

Whether a file or folder is there.

```python
if exists("/Aurora/Apps/C/MyGame"):
    print("found")
```

## is_dir

```python
def is_dir(path: str) -> bool
```

Whether it is a folder.

```python
print(is_dir("/Aurora"))
```

## mkdir

```python
def mkdir(path: str) -> bool
```

Makes a folder (true if it is there afterwards).

```python
mkdir(app_dir() + "/saves")
```

## list_dir

```python
def list_dir(path: str) -> list[str]
```

The names in a folder; folders' names end in "/".

```python
names = list_dir("/Aurora/Apps/C")
```

## file_size

```python
def file_size(path: str) -> int
```

A file's size in bytes, or -1.

```python
size = file_size(app_dir() + "/save.txt")
```

## remove_file

```python
def remove_file(path: str) -> bool
```

Deletes a file.

```python
remove_file(app_dir() + "/save.txt")
```

## sd_available

```python
def sd_available() -> bool
```

Whether the SD card can be read.

```python
if not sd_available():
    print("no SD card")
```
