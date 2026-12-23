# Images

[Index](README.md)

PNG, JPEG and BMP files, or pictures made in code.

## Image

A picture in memory. It is freed when nothing uses it any more, or with `free()`.

| Field | Type | Description |
|---|---|---|
| `width` | `int` | Its width in pixels. |
| `height` | `int` | Its height in pixels. |

```python
img = new_image(16, 16)
print(img.width, img.height)  # 16 16
```

## load_image

```python
def load_image(path: str) -> Optional[Image]
```

Loads a PNG, JPEG or BMP from embedded data or SD. Returns None on failure (`image_error()` says why).

```python
img = load_image("/Aurora/Apps/C/MyGame/hero.png")
if img is not None:
    draw(img, 20, 20)
```

## new_image

```python
def new_image(w: int, h: int) -> Image
```

A new, clear picture to draw into with `set()`.

```python
img = new_image(16, 16)
img.fill(rgba(255, 0, 0, 255))
```

## image_error

```python
def image_error() -> str
```

Why the last `load_image()` failed.

```python
if load_image("/missing.png") is None:
    print(image_error())
```

## draw

```python
def draw(image: Image, x: int, y: int, screen: int = TOP) -> None
```

Draws a picture with its top left at (x, y), with its transparency.

```python
img = new_image(8, 8)
draw(img, 20, 20)
```

## draw_part

```python
def draw_part(image: Image, sx: int, sy: int, sw: int, sh: int, x: int, y: int, screen: int = TOP) -> None
```

Draws the part of a picture from (sx, sy), sw x sh pixels: one frame of a sprite sheet.

```python
sheet = new_image(64, 16)
draw_part(sheet, 16, 0, 16, 16, 100, 100)
```

## draw_scaled

```python
def draw_scaled(image: Image, x: int, y: int, w: int, h: int, screen: int = TOP) -> None
```

Draws a picture stretched to w x h.

```python
icon = new_image(16, 16)
draw_scaled(icon, 20, 20, 64, 64)
```

## Image.get

```python
def get(self, x: int, y: int) -> int
```

A pixel's colour, 0xAARRGGBB.

```python
img = new_image(4, 4)
print(img.get(0, 0))  # 0
```

## Image.set

```python
def set(self, x: int, y: int, color: int) -> None
```

Sets a pixel (0xAARRGGBB: use `rgba()`, or a colour | 0xFF000000 for a solid one).

```python
img = new_image(4, 4)
img.set(1, 1, rgba(255, 0, 0, 255))
```

## Image.fill

```python
def fill(self, color: int) -> None
```

Sets every pixel.

```python
img = new_image(4, 4)
img.fill(rgba(0, 0, 0, 255))
```

## Image.free

```python
def free(self) -> None
```

Frees the picture's memory now; drawing it afterwards is an error.

```python
img = new_image(64, 64)
img.free()
```
