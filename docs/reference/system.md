# Time and system

[Index](README.md)

Clocks, battery and console information.

## DateTime

The date and time on the console's clock.

| Field | Type | Description |
|---|---|---|
| `year` | `int` | The year, e.g. 2026. |
| `month` | `int` | 1 to 12. |
| `day` | `int` | 1 to 31. |
| `hour` | `int` | 0 to 23. |
| `minute` | `int` | 0 to 59. |
| `second` | `int` | 0 to 59. |
| `weekday` | `int` | 0 Sunday to 6 Saturday. |

```python
t = now()
if t is not None:
    print(t.year, t.month, t.day)
```

## now

```python
def now() -> Optional[DateTime]
```

The date and time now; None if the clock could not be read.

```python
t = now()
if t is not None:
    print(f"{t.hour:02}:{t.minute:02}")
```

## millis

```python
def millis() -> int
```

Milliseconds since the console started.

```python
start = millis()
elapsed = millis() - start
```

## micros

```python
def micros() -> int
```

Microseconds since the console started (it wraps after about 71 minutes).

```python
t0 = micros()
```

## sleep

```python
def sleep(ms: int) -> None
```

Waits that many milliseconds.

```python
sleep(500)
```

## battery

```python
def battery() -> int
```

The battery's charge, 0 to 100, or -1.

```python
text(8, 8, f"{battery()}%", WHITE)
```

## battery_tenths

```python
def battery_tenths() -> int
```

The battery's charge in tenths of a percent.

```python
print(battery_tenths() / 10)
```

## charging

```python
def charging() -> bool
```

Whether it is charging.

```python
if charging():
    print("plugged in")
```

## battery_temperature

```python
def battery_temperature() -> int
```

The battery's temperature in degrees C (-1000 if unknown).

```python
print(battery_temperature(), "C")
```

## battery_millivolts

```python
def battery_millivolts() -> int
```

The battery's voltage.

```python
print(battery_millivolts(), "mV")
```

## is_new3ds

```python
def is_new3ds() -> bool
```

Whether it is a New 3DS or New 2DS XL.

```python
if is_new3ds():
    print("New 3DS")
```

## user_name

```python
def user_name() -> str
```

The name set in AuroraOS ("" if none).

```python
print("Hi,", user_name())
```

## language

```python
def language() -> int
```

The OS's language: 0 English, 1 Spanish, 2 French, 3 Portuguese.

```python
lang = language()
```

## accent

```python
def accent() -> int
```

The accent colour chosen in AuroraOS, 0xRRGGBB.

```python
clear(accent())
```

## power_off

```python
def power_off() -> None
```

Turns the console off.

```python
power_off()
```

## reboot

```python
def reboot() -> None
```

Restarts the console.

```python
reboot()
```
