# Helper cores (ARM11)

[Index](README.md)

The console's other ARM11 cores can do the heavy `numpy` maths for you. Only array operations go there: your own loops and functions always run on the main CPU. Without the cores (an emulator, or an older AuroraOS) `cores_start()` returns 0 and everything runs as before. Examples on this page assume `import numpy as np`.

## cores_start

```python
def cores_start() -> int
```

Starts the helper cores. Returns how many are working (1 on an Old 3DS, up to 3 on a New 3DS), or 0 if they are not available - `cores_error()` says why. Call it once, early; the program stops them itself when it ends.

```python
n = cores_start()
if n == 0:
    print("no helper cores:", cores_error())
```

## cores_stop

```python
def cores_stop() -> None
```

Collects any outstanding array job, then stops the helper cores. Array maths goes back to the main CPU.

```python
cores_start()
cores_stop()
print(cores_count())  # 0
```

## cores_count

```python
def cores_count() -> int
```

How many helper cores are working now (0 if none).

```python
print(cores_count())  # 0
```

## cores_jobs

```python
def cores_jobs() -> int
```

How many array operations the helper cores have done since they started.

```python
print(cores_jobs())  # 0
```

## cores_error

```python
def cores_error() -> str
```

Why the last `cores_start()` found no helper cores, or "" if nothing is wrong. Also set if a core stopped answering and the work went back to the main CPU.

```python
print(cores_error() == "")  # True
```

## cores_threshold

```python
def cores_threshold(n: int = -1) -> int
```

The smallest array, in elements, worth sending to the helper cores (smaller ones are faster done here). Starts at 2048; sin, cos, exp and sqrt use a sixteenth of it, `dot()` two times as many multiplications. Pass a number to change it; returns the value now.

```python
print(cores_threshold(4096))  # 4096
print(cores_threshold())  # 4096
```
