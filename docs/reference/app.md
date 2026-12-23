# App

[Index](README.md)

The app and its main loop.

## running

```python
def running() -> bool
```

Shows the frame just drawn, waits for the next one (60 a second), reads the buttons and returns True; False once the app should end (HOME, or `quit()`). Write the game as "while `running()`:".

```python
while running():
    clear(BLACK)
    text(8, 8, "hello", WHITE)
```

## quit

```python
def quit() -> None
```

Makes `running()` return False, so the app ends after this frame.

```python
if pressed(KEY_START):
    quit()
```

## fps

```python
def fps() -> int
```

Frames shown in the last second.

```python
text(8, 8, f"{fps()} fps", WHITE)
```

## from_home

```python
def from_home() -> bool
```

Whether the Home Menu started the app.

```python
if not from_home():
    print("start me from the Home Menu")
```

## app_path

```python
def app_path() -> str
```

Where the app's .bin is on the SD card.

```python
print(app_path())
```

## app_dir

```python
def app_dir() -> str
```

The app's own folder, for its saves and files.

```python
save_path = app_dir() + "/save.txt"
```

## memory_used

```python
def memory_used() -> int
```

Bytes in use by strs, lists, dicts and objects after the last collection.

```python
print(memory_used(), "bytes in use")
```

## collect

```python
def collect() -> None
```

Frees unused objects now (it happens on its own as well).

```python
collect()
```
