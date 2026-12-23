# Pyxis 1.0.12: language reference

Back to the [README](../README.md).

Pyxis compiles a statically typed subset of Python-style source to ARM9
machine code. It supports indentation, `def`, `class`, lists, dicts, tuples,
f-strings, comprehensions, loops, slicing and sorting by a key. The compiler
infers a type for every expression before writing the app.

**A variable keeps one type.**
`score = 0` makes `score` an int for good; `name = "Winter"` makes `name` a
str. Python would let you put a str in `score` later; Pyxis reports a type error with the line number.

- [A first app](#a-first-app)
- [Types](#types)
- [Variables and type inference](#variables-and-type-inference)
- [Numbers](#numbers)
- [Strings](#strings)
- [Binary sequences](#binary-sequences)
- [Lists, tuples and dicts](#lists-tuples-and-dicts)
- [Control flow](#control-flow)
- [Functions](#functions)
- [Classes](#classes)
- [Sorting](#sorting)
- [The app: frames, buttons, screens](#the-app-frames-buttons-screens)
- [Files, the network and JSON](#files-the-network-and-json)
- [Errors at run time](#errors-at-run-time)
- [Memory](#memory)
- [What Pyxis leaves out](#what-pyxis-leaves-out)
- [Speed](#speed)

## A first app

```python
# hello.px
print("Hello from Pyxis!")
wait_key(KEY_A)
```

`pyxc build hello.px --name Hello` makes `hello.bin`. A program runs from the top. Programs that
draw use a frame loop:

```python
x = 200.0
while running():                # once a frame, 60 a second
    if held(KEY_RIGHT):
        x += 2.5
    clear(BLACK)
    circle(int(x), 120, 10, AURORA)
```

`running()` shows what was drawn, waits for the next frame, reads the buttons
and returns `True`, until the app is asked to end (HOME, or your `quit()`).

Built-ins remain available without an import. Imports at the top of a .px
file resolve supported module members and aliases at compile time. See
[Module support](modules.md) for examples and compatibility limits.

## Types

| Type | Written | Notes |
|---|---|---|
| `int` | `42`, `-7`, `0xFF`, `0b101`, `1_000` | 32-bit, wraps around past ±2,147,483,647 |
| `float` | `2.5`, `1e-3` | 32-bit (about 7 digits) |
| `bool` | `True`, `False` | |
| `str` | `"text"`, `'text'`, `"""lines"""`, `f"{x}"` | UTF-8, never changes |
| `list[T]` | `[1, 2, 3]` | items of one type |
| `dict[K, V]` | `{"a": 1}` | keys are ints or strs; insertion order kept |
| `tuple[A, B, ...]` | `(1, "a")` | fixed size, items of any types |
| `bytes` | `b"ABC"` | immutable bytes with integer indexing |
| `bytearray` | `bytearray(b"ABC")` | mutable bytes with integer indexing |
| `memoryview` | `memoryview(buf)` | view into one byte buffer |
| a class | `Player(...)` | |
| `None` | `None` | for strs, lists, dicts, tuples and objects |

Built-in classes come from the API: `Image`, `DateTime`, `Response`,
`JsonValue`.

## Variables and type inference

You rarely write a type. The compiler reads the whole program first:

```python
names = []              # a list of... something
names.append("Ann")     # ...strs: names is list[str]
scores = {}             # dict[str, int], from the line below
scores["Ann"] = 10
speed = 0               # a number: int or float, not yet known
speed += 0.5            # a float, so speed is a float from the start
```

An int written in the code becomes a float wherever a float is needed
(`x: float = 0`, `speed = 0` followed by `speed += 0.5`, `max(0.0, 5)`).
A float never turns into an int by itself: use `int(x)`, `round(x)`,
`floor(x)`.

Annotations are optional and are checked when given; `typing` names work too:

```python
lives: int = 3
grid: list[list[str]] = []
best: Optional[Player] = None
def area(w: float, h: float) -> float:
    return w * h
```

A `for` loop's variable may take a new type in a later loop
(`for row in grid:` then `for row in names:`), and a list comprehension's
variable belongs to the comprehension, as in Python 3.

`None` can stand in for a str, list, dict, tuple or object (an `Optional`).
**Numbers and bools cannot be `None`**: they are plain machine words. Use a
value such as `-1` for "nothing yet", or keep the number in a list. The
compiler says so when it happens.

## Numbers

All of Python's operators work: `+ - * / // % **`, `& | ^ ~ << >>`,
comparisons (chained, as in `0 <= x < 400`), `and`, `or`, `not`.

- `/` always gives a float; `//` and `%` round toward minus infinity, as in
  Python (`-7 // 2` is `-4`, `-7 % 2` is `1`).
- `2 ** 10` is an int; `2 ** -1` is `0.5`.
- ints are 32-bit: `2147483647 + 1` is `-2147483648`. Python's ints never
  overflow; Pyxis's do. Keep big counts under two billion.
- floats are 32-bit: `str(1 / 3)` is `0.33333334`, where Python, with 64-bit
  floats, shows `0.3333333333333333`. `str()` and `print()` show the shortest
  text that reads back as the same float (`0.1`, `3.14`, `1e-05`).
- Division by zero stops the app with a ZeroDivisionError.
- `round()` rounds halves to even, like Python; `round(x, 2)` keeps 2 digits.
- Math: `sqrt sin cos tan asin acos atan atan2 hypot exp log floor ceil
  radians degrees abs min max sum pow divmod`, and `pi`, `e`.
  `random()`, `randint(a, b)`, `seed(n)`.

## Strings

Strings work as in Python: `+`, `*`, `in`, indexing, slicing with steps,
comparison, `len`, `for ch in s`, and the methods `upper lower strip lstrip
rstrip split join replace find index count startswith endswith isdigit
isalpha isspace isalnum isupper islower zfill ljust rjust center title
capitalize swapcase format`.

f-strings take Python's format specs:

```python
f"{score:05}"     f"{ratio:.2f}"     f"{name:>10}"     f"{n:,}"
f"{255:x}"        f"{5:b}"           f"{x:^8.1f}"       f"{{literal}}"
```

`"{} has {:.1f}%".format(name, pct)` works when the text is written in the
code. `%`-formatting (`"%d" % n`) does not: use an f-string.

Strings are UTF-8 bytes. `len()` and indexes count bytes, so `"café"` has
length 5; ASCII text behaves exactly as in Python.

## Binary sequences

A byte has a value from 0 to 255. Indexing `bytes` and `bytearray` returns
that value. A `memoryview` can share writable storage with a `bytearray`.
Use `read_bytes()` for packed save data stored on SD.
See [Binary data](binary.md) for examples and limits.

## Lists, tuples and dicts

Lists: `append insert pop remove index count sort reverse clear copy extend`,
`del xs[i]`, slicing (`xs[1:-1]`, `xs[::-1]`), `+`, `*`, `in`, `==`,
`len min max sum sorted reversed any all enumerate zip list`. A list holds one
type of item: `[1, "a"]` is an error. A list of ints and floats is a list of
floats.

Tuples: `(x, y)`, unpacking (`x, y = pos`, `for k, v in pairs:`), returning
several values from a function, indexing with a number written in the code
(`pos[0]`), `==`. A tuple's types are fixed: `(int, str)` is not `(str, int)`.

Dicts: `d[k]`, `d[k] = v`, `del d[k]`, `in`, `len`, `get(k, default)`,
`keys() values() items() pop clear copy`, `for k in d`,
`for k, v in d.items()`. Keys are ints or strs. A missing key is a KeyError.

Printing a list, tuple or dict shows it as Python does (`[1, 2]`,
`{'a': 1}`, `('x', 2.5)`).

There is no `set`: use a dict with `True` values, or a list and `in`.

## Control flow

`if/elif/else`, `while`, `for x in <list | str | dict | range(...) |
enumerate(...) | zip(...)>`, `break`, `continue`, `pass`, the conditional
expression `a if cond else b`, `assert cond, "message"`, `global`.
`range`, `enumerate` and `zip` in a `for` loop make no list.

Truth tests follow Python: `0`, `0.0`, `""`, `[]`, `{}` and `None` are false,
so `if not name:` and `while items:` work. `a or b` and `a and b` give one of
their values, as in `title = name or "anonymous"` (both sides must be of one
type).

## Functions

```python
def greet(name, greeting="Hello", punct="!"):
    return f"{greeting}, {name}{punct}"

greet("Winter")
greet("you", punct="?")
```

Default values, keyword arguments, several return values (a tuple),
recursion and `global` all work. A function's parameters take the types of
the arguments it is called with; called with different types
(`twice(4)`, `twice(1.5)`, `twice("ab")`), it is compiled once for each.

A function with no `return` value returns nothing; using its result is an
error. A function can't return a number on one path and nothing on another.

Not supported: `def` inside a `def` (closures), `*args`, `**kwargs`,
generators (`yield`), decorators, and functions as values, except as a sort
key (below).

## Classes

```python
class Player:
    hp: int = 100               # a field with a default
    def __init__(self, name):
        self.name = name        # fields can come from __init__ too
        self.items = []
        self.target = None      # an Optional: given a Player later

    def hurt(self, n):
        self.hp = max(0, self.hp - n)

    def __str__(self):          # used by print() and str()
        return f"{self.name} ({self.hp} hp)"

p = Player("Winter")
p.hurt(30)
print(p)                        # Winter (70 hp)
```

Fields are the class's annotated names plus what `__init__` gives `self`.
A class with fields and no `__init__` takes them as arguments in order or by
name: `Point(3, 4)`, `Point(y=4)`. Objects are references, as in Python:
`a = b` shares one object. `is` / `is not` compare identity; `obj is None`
tests for no object.

Not yet supported: inheritance (`class B(A)`), `@property`, `@staticmethod`,
operator methods (`__add__`, `__eq__`...). An object printed inside a list
shows as `<Player object>`.

## Sorting

```python
names.sort()
scores = sorted(scores, reverse=True)
players.sort(key=lambda p: p.score)
words = sorted(words, key=len)
def by_name(p):
    return p.name.lower()
team.sort(key=by_name)
```

`sort` and `sorted` are stable. A key is a `def`, a built-in function such
as `len` or `abs`, or a `lambda`. A lambda is allowed only as a `key=`, and it
sees its own parameters and the program's global variables, not the local
variables of the function it is written in.

## The app: frames, buttons, screens

The top screen is 400 x 240 (`TOP`) and the bottom screen, the touchscreen,
320 x 240 (`BOTTOM`). Drawing functions take `screen=` (the top screen if
left out): `clear rect rect_blend rect_outline round_rect gradient line
circle circle_outline triangle pixel text text_big draw draw_part
draw_scaled`. Colours are `0xRRGGBB`, `rgb(r, g, b)`, or a constant such as
`AURORA` or `WHITE`.

Buttons: `pressed(KEY_A)` (went down this frame), `held(KEY_LEFT)`,
`released(...)`; several at once: `pressed(KEY_A | KEY_B)`. The Circle Pad:
`cx, cy = cpad()`. Touch: `touching()`, `touch_down()`, `touch()` gives
`(x, y)`, `touch_in(x, y, w, h)` is a tapped button.

`print()` writes to a text console on the top screen (`console(BOTTOM)` moves
it), for tools and quick tests; games use `text()`.

Pictures: `load_image("/Aurora/Apps/C/MyGame/hero.png")` (PNG, JPEG, BMP),
`new_image(w, h)` to draw into with `img.set(x, y, colour)`.
Sound: `load_sound(path)` (WAV), `play(s)`, `music(s)`.

Every function, constant and class, with its parameters, defaults and
return type, is in `docs/api/api.html`.

## Files, the network and JSON

```python
save = app_dir() + "/save.txt"
write_file(save, str(best))
data = read_file(save)          # None if there is no such file
if data is not None:
    best = int(data)
```

`read_file write_file append_file exists is_dir mkdir list_dir file_size
remove_file`. Use an SD path such as `/Aurora/Apps/C/MyGame/save.txt` for
writable files. The compiler automatically bundles a source-adjacent `data/`
folder. At runtime, paths like `data/maps/harbor.json` resolve to that read-only
folder. `load_image` and `load_sound` accept the same paths.

Network: `net_connect()`, then `http_get(url)` / `http_post` /
`http_request` give a `Response` (`.status`, `.body`, `.header(name)`), or
`None` (`net_error()` says why). HTTPS works. There are TCP and UDP sockets
too, and `stream_get` for reading a long download a piece at a time.

JSON: `doc = parse_json(text)`, then `doc.get("name").str()`,
`doc.get("list").at(0).int()`, `.count()`, `.keys()`, `.float()`,
`.bool()`, `.type()`. A missing member gives `None`.

## Errors at run time

Mistakes the compiler can see (a wrong type, a misspelt name, a missing
argument) stop the build with the line and a caret under the spot. Mistakes it
can't see, such as an index out of range, a missing dict key, division by zero
or a field read through `None`, stop the app with a red screen naming the
error and the line (`IndexError`, `KeyError`, `ZeroDivisionError`,
`AttributeError`, `ValueError`, `AssertionError`, `MemoryError`,
`RecursionError`). START leaves.

There is no `try`/`except`. Check before acting instead: `if k in d:`,
`if i < len(xs):`, `if data is not None:`.

## Memory

Strings, lists, dicts and objects live in an 8 MB heap (`--heap KB` changes
it) and are freed by a garbage collector when nothing refers to them, as in
Python. The collector runs when needed; `collect()` runs it now, and
`memory_used()` says how much is in use. Creating many short-lived strings
every frame is fine, but a game runs smoother if it reuses its lists and
objects instead of rebuilding them each frame.

## What Pyxis leaves out

- A variable, list or dict holds one type (a for loop's variable excepted).
- ints and floats are 32-bit; a number can't be `None`.
- `try`/`except`/`raise`, `with`, `yield`, `async def`/`await`, decorators.
- Inheritance and operator methods.
- `def` inside `def`, lambdas outside `key=`, `*args`, `**kwargs`.
- `set`, `%`-formatting, `str` methods on non-ASCII letters.
- One `.px` file per app. Imports bind the built-in modules documented in [Module support](modules.md).

When the compiler meets one of these it says so and points at the line.

## Speed

[Background array jobs](helper-cores.md#run-array-jobs-in-the-background)
can overlap eligible NumPy work on the ARM11 helpers with Pyxis code
on the ARM9. Use an `_async` array method and collect its result later.

Pyxis compiles to machine code, so loops, arithmetic and function calls run
tens of times faster than an interpreter would on the same console. Some
things cost more than they look:

- floats: the ARM9 has no floating-point unit, so each float operation is a
  short routine. Ints are faster where they will do (pixel positions, timers).
- `//` and `%` are a routine too (no hardware divider); `x & 15` instead of
  `x % 16` is quicker for powers of two.
- f-strings and `+` on strings make new strings; drawing text that changes
  every frame is fine, but avoid building long strings in inner loops.
- Every statement records its line number for error messages (a store each);
  `--no-lines` leaves that out for a finished app.
