# Module support in Pyxis 1.0.12

Back to the [README](../README.md).

Pyxis compiles one .px source file to native ARM9 code. Imports bind a fixed set
of native or compile-time APIs. The compiler diagnoses unknown modules and
unknown exports with a source location.

## Imports

```python
import math as m, random as rng
from math import sqrt as root, tau
from os import path
from datetime import datetime as DateTime
import json
import aurora as aos

print(root(144), m.hypot(3, 4, 12), tau)
print(path.join(aos.app_dir(), "save.json"))
stamp = DateTime(2026, 12, 6, 9)
print(json.dumps({"updated": stamp.isoformat()}))
```

Use `import module`, `import module as alias`, `from module import name`,
and `from module import name as alias` at the top level. Imports support
comma-separated names, parenthesized from-lists, and wildcard imports from
native modules. Dotted namespaces include `os.path` and `datetime.datetime`.
Names bind statically across the translation unit. Function-local,
conditional and relative imports, package search, dynamic imports and
loading other .px or .py files are unavailable. Namespaces and functions
are not runtime objects. Qualified shortcuts from existing Pyxis programs
and the original bare built-ins continue to work.

| Module | Exports and behavior |
|---|---|
| `math` | Public Python 3.14 names, including `comb`, `factorial`, `perm`, `gcd`, `lcm`, `fsum`, `sumprod`, `fma`, `erf`, `gamma`, `nextafter`, and `ulp`. |
| `random` | `seed`, `random`, `randint`, `randrange`, `getrandbits` (0–31 bits), `uniform`, `choice`, `shuffle`, `sample`, `gauss`, `normalvariate`, `expovariate`. Sequence methods take typed lists. The PRNG is Pyxis's own and seeded streams don't match CPython. `Random`, `SystemRandom`, state transfer, bytes, weighted choices, and the remaining distributions are unavailable. |
| `os` | `getcwd`, `chdir`, `listdir`, `mkdir`, `remove`, `unlink`, `rename`, `rmdir`. Most operations return status flags. Rename requires a free destination on SD. Low level descriptors, stat objects, recursive walking, permission and environment APIs, subprocess creation, and platform-specific exports are unavailable from Pyxis. |
| `os.path` | `exists`, `isdir`, `isfile`, `getsize`, `join`, `split`, `basename`, `dirname`, `splitext`, `isabs`. Path helpers use forward slashes. `getsize` returns -1 on failure. |
| `shutil` | `copyfile`, `copy`, `move`, and `rmtree`. Copies and moves require a new destination and return the resulting path or None. A loose SD file can be copied in chunks. A bundled source is read into memory first. Destination paths inside app data are read only. Metadata copying, archives, recursive copying, and overwriting destinations are unavailable. `rmtree` is destructive and returns a success flag. |
| `json` | `loads` (or the original `parse_json`) returns a `JsonValue` or None. `load_file` is a Pyxis extension that takes a path. `dumps` serializes supported scalars, typed containers, tuples, and JsonValue values. It has no custom encoder, decoder, hooks, formatting keywords, or open file object support. |
| `datetime` | `datetime.datetime(...)` and `datetime.datetime.now()` produce Pyxis's `DateTime` with calendar fields, `isoformat()`, and `isoweekday()`. Resolution is one second. No time zones, `date`, `time`, `timedelta`, date arithmetic, parsing, or standard formatting protocol. |
| `time` | `sleep` in seconds, `time`, `monotonic`, and `perf_counter`. Return values are float32. Use Aurora's `millis`/`micros` for short timing intervals when binary32 rounding would matter. Unix time in float32 is coarse on modern dates. |
| `re`, `collections`, `itertools`, `pathlib`, `zipfile` | Regular expressions, typed containers, lazy sequences, SD paths and ZIP archives. See [Binary data and modules](binary.md#module-coverage). |
| `aurora`, `pyxis` | Native 3DS app APIs for drawing, input, SD, sound, clocks, networking, GPU 3D and helper cores. New camera calls cover selection, capture readiness, drawing, saving BMP, and the light request through the existing SDK. The console's camera permission setting still applies. SDK video, app-menu integration and raw camera buffers are not bound. |
| `typing`, `__future__`, `numpy` | `typing` supplies annotation names `Any`, `Optional`, `List`, `Dict`, `Tuple` and `Iterator`. `__future__.annotations` is recognized because type annotations already resolve during compilation. `numpy` exposes the existing 1-D/2-D array implementation. |

## Numbers, errors and platform limits

Math accepts Pyxis's 32-bit signed integers and 32-bit floats. A result beyond
the integer range can stop the app. The list-based math functions take typed
numeric lists instead of arbitrary iterables. Optional arguments and error
behavior use Pyxis conventions. Domain or range errors stop the app. CPython
uses arbitrary-precision integers and typically 64-bit floats.

[Binary data and modules](binary.md) describes re, collections,
itertools, pathlib, zipfile, and binary sequences added in 1.0.12.

Other standard library modules are unavailable, including functools, io,
socket, ssl, asyncio, threading, multiprocessing, sqlite3, subprocess,
logging, struct, and unittest. Some still need language or runtime features such as exceptions,
context managers, callable objects or dynamic values. Others need
additional native libraries or OS services. AuroraOS's C app SDK offers SD
files and networking. It does not supply the desktop process, shell, or POSIX
permissions and symlink model those CPython APIs rely on. Pyxis's own network
functions and helper-core array jobs remain available through `aurora`.
