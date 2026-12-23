# Buttons and touch

[Index](README.md)

`running()` reads the buttons, Circle Pad and touchscreen once per frame.

## Constants

| Name | Value | Description |
|---|---|---|
| `KEY_A` | `0x1` | The A button. |
| `KEY_B` | `0x2` | The B button. |
| `KEY_SELECT` | `0x4` | SELECT. |
| `KEY_START` | `0x8` | START. |
| `KEY_RIGHT` | `0x10` | The +Control Pad's right. |
| `KEY_LEFT` | `0x20` | The +Control Pad's left. |
| `KEY_UP` | `0x40` | The +Control Pad's up. |
| `KEY_DOWN` | `0x80` | The +Control Pad's down. |
| `KEY_R` | `0x100` | The R button. |
| `KEY_L` | `0x200` | The L button. |
| `KEY_X` | `0x400` | The X button. |
| `KEY_Y` | `0x800` | The Y button. |
| `KEY_TOUCH` | `0x100000` | The touchscreen, as a button. |
| `KEY_CPAD_RIGHT` | `0x10000000` | The Circle Pad pushed right. |
| `KEY_CPAD_LEFT` | `0x20000000` | The Circle Pad pushed left. |
| `KEY_CPAD_UP` | `0x40000000` | The Circle Pad pushed up. |
| `KEY_CPAD_DOWN` | `0x80000000` | The Circle Pad pushed down. |
| `KEY_DPAD` | `0xF0` | Any of the +Control Pad's directions. |

```python
if pressed(KEY_A | KEY_B):
    print("A or B")
if held(KEY_DPAD):
    print("a direction")
```

## pressed

```python
def pressed(keys: int) -> bool
```

Whether any of keys went down this frame: if pressed(KEY_A):

```python
if pressed(KEY_A):
    print("jump")
```

## held

```python
def held(keys: int) -> bool
```

Whether any of keys is down now.

```python
x = 100
if held(KEY_LEFT):
    x -= 2
```

## released

```python
def released(keys: int) -> bool
```

Whether any of keys came up this frame.

```python
if released(KEY_B):
    print("let go")
```

## keys_down

```python
def keys_down() -> int
```

The buttons that went down this frame, as KEY_ bits.

```python
if keys_down() & KEY_X:
    print("X went down")
```

## keys_held

```python
def keys_held() -> int
```

The buttons down now, as KEY_ bits.

```python
if keys_held() & KEY_R:
    print("R is down")
```

## keys_up

```python
def keys_up() -> int
```

The buttons that came up this frame, as KEY_ bits.

```python
if keys_up() & KEY_L:
    print("L came up")
```

## wait_key

```python
def wait_key(keys: int = 0xFFF) -> int
```

Waits until one of keys is pressed and returns which (for menus and pauses, outside the main loop).

```python
key = wait_key(KEY_A | KEY_B)
```

## touching

```python
def touching() -> bool
```

Whether the touchscreen is being touched.

```python
if touching():
    circle(touch_x(), touch_y(), 6, RED, BOTTOM)
```

## touch_down

```python
def touch_down() -> bool
```

Whether a touch started this frame.

```python
if touch_down():
    print("tap")
```

## touch_up

```python
def touch_up() -> bool
```

Whether a touch ended this frame.

```python
if touch_up():
    print("lifted")
```

## touch_x

```python
def touch_x() -> int
```

Where the touch is across, 0 to 319.

```python
x = touch_x()
```

## touch_y

```python
def touch_y() -> int
```

Where the touch is down, 0 to 239.

```python
y = touch_y()
```

## touch

```python
def touch() -> tuple[int, int]
```

The touch's (x, y).

```python
tx, ty = touch()
```

## touch_in

```python
def touch_in(x: int, y: int, w: int, h: int) -> bool
```

Whether a touch started this frame inside the rectangle: a tapped button.

```python
if touch_in(20, 20, 100, 40):
    print("button tapped")
```

## cpad

```python
def cpad() -> tuple[int, int]
```

The Circle Pad's (x, y), each about -156 to 156; up is positive y.

```python
cx, cy = cpad()
player_x = 200 + cx // 4
```
