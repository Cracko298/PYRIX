# Drawing

[Index](README.md)

`screen` is `TOP` or `BOTTOM`. Colours are `0xRRGGBB` or `rgb(r, g, b)`.

## Constants

| Name | Value | Description |
|---|---|---|
| `TOP` | `0` | The top screen, 400 x 240. |
| `BOTTOM` | `1` | The bottom screen (the touchscreen), 320 x 240. |
| `SCREEN_HEIGHT` | `240` | Both screens' height in pixels. |
| `TOP_WIDTH` | `400` | The top screen's width in pixels. |
| `BOTTOM_WIDTH` | `320` | The bottom screen's width in pixels. |
| `BLACK` | `0x000000` | Black. |
| `WHITE` | `0xFFFFFF` | White. |
| `GRAY` | `0xA0A0A0` | Gray. |
| `DARK_GRAY` | `0x505050` | Dark gray. |
| `RED` | `0xFF0000` | Red. |
| `GREEN` | `0x00FF00` | Green. |
| `BLUE` | `0x0000FF` | Blue. |
| `CYAN` | `0x00FFFF` | Cyan. |
| `MAGENTA` | `0xFF00FF` | Magenta. |
| `YELLOW` | `0xFFFF00` | Yellow. |
| `ORANGE` | `0xFFA000` | Orange. |
| `AURORA` | `0x64E8C8` | AuroraOS's default accent colour. |
| `FONT_MONO` | `0` | The 8 x 8 pixel font. |
| `FONT_SMALL` | `1` | The OS's small font, about 11 pixels high. |
| `FONT_REGULAR` | `2` | The OS's font, about 14 pixels high. |
| `FONT_BOLD` | `3` | The OS's bold font, about 14 pixels high. |
| `FONT_TITLE` | `4` | The OS's title font, about 20 pixels high, bold. |

```python
clear(DARK_GRAY)
rect(0, 0, TOP_WIDTH, 20, AURORA)
text(8, 3, "Title", BLACK, TOP, FONT_BOLD)
```

## width

```python
def width(screen: int = TOP) -> int
```

The screen's width: 400 or 320.

```python
print(width(), width(BOTTOM))  # 400 320
```

## clear

```python
def clear(color: int = BLACK, screen: int = TOP) -> None
```

Fills the whole screen with a colour.

```python
clear(rgb(20, 24, 40))
clear(BLACK, BOTTOM)
```

## pixel

```python
def pixel(x: int, y: int, color: int, screen: int = TOP) -> None
```

Sets one pixel.

```python
pixel(10, 10, WHITE)
```

## get_pixel

```python
def get_pixel(x: int, y: int, screen: int = TOP) -> int
```

The colour of a pixel already drawn.

```python
color = get_pixel(10, 10)
```

## rect

```python
def rect(x: int, y: int, w: int, h: int, color: int, screen: int = TOP) -> None
```

A filled rectangle.

```python
rect(10, 10, 100, 40, RED)
```

## rect_blend

```python
def rect_blend(x: int, y: int, w: int, h: int, color: int, alpha: int, screen: int = TOP) -> None
```

A see-through filled rectangle: alpha 0 (clear) to 255 (solid).

```python
rect_blend(0, 0, 400, 240, BLACK, 128)
```

## rect_outline

```python
def rect_outline(x: int, y: int, w: int, h: int, color: int, thickness: int = 1, screen: int = TOP) -> None
```

A rectangle's outline.

```python
rect_outline(10, 10, 100, 40, WHITE, 2)
```

## round_rect

```python
def round_rect(x: int, y: int, w: int, h: int, radius: int, color: int, screen: int = TOP) -> None
```

A filled rectangle with rounded corners.

```python
round_rect(10, 10, 100, 40, 8, AURORA)
```

## gradient

```python
def gradient(x: int, y: int, w: int, h: int, top: int, bottom: int, screen: int = TOP) -> None
```

A rectangle shading from one colour at the top to another at the bottom.

```python
gradient(0, 0, 400, 240, rgb(20, 30, 60), BLACK)
```

## line

```python
def line(x0: int, y0: int, x1: int, y1: int, color: int, screen: int = TOP) -> None
```

A one-pixel line.

```python
line(0, 0, 399, 239, WHITE)
```

## circle

```python
def circle(x: int, y: int, r: int, color: int, screen: int = TOP) -> None
```

A filled circle around (x, y).

```python
circle(200, 120, 30, YELLOW)
```

## circle_outline

```python
def circle_outline(x: int, y: int, r: int, color: int, screen: int = TOP) -> None
```

A circle's outline.

```python
circle_outline(200, 120, 30, WHITE)
```

## triangle

```python
def triangle(x0: int, y0: int, x1: int, y1: int, x2: int, y2: int, color: int, screen: int = TOP) -> None
```

A filled triangle.

```python
triangle(200, 40, 160, 120, 240, 120, ORANGE)
```

## text

```python
def text(x: int, y: int, text: str, color: int = WHITE, screen: int = TOP, font: int = FONT_REGULAR) -> int
```

Draws text with its top left at (x, y); returns its width. \n starts a new line.

```python
w = text(10, 10, "Hello", WHITE)
text(10, 40, "touchscreen", GRAY, BOTTOM, FONT_SMALL)
```

## text_big

```python
def text_big(x: int, y: int, text: str, scale: int = 2, color: int = WHITE, screen: int = TOP) -> int
```

Draws text in the 8 x 8 font, each pixel scale x scale; returns its width.

```python
text_big(10, 10, "SCORE", 3, YELLOW)
```

## text_width

```python
def text_width(text: str, font: int = FONT_REGULAR) -> int
```

How wide text would be drawn, in pixels.

```python
x = (TOP_WIDTH - text_width("Centred")) // 2
text(x, 100, "Centred", WHITE)
```

## line_height

```python
def line_height(font: int = FONT_REGULAR) -> int
```

How far apart a font's lines are, in pixels.

```python
y = 8 + line_height()
```

## fonts_loaded

```python
def fonts_loaded() -> bool
```

Whether the OS's fonts were found (if not, text uses the 8 x 8 font).

```python
if not fonts_loaded():
    print("using the 8 x 8 font")
```

## present

```python
def present() -> None
```

Shows what was drawn now, without waiting for the next frame (`running()` does this for you).

```python
clear(BLACK)
text(8, 8, "loading...", WHITE)
present()
```
