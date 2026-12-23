# Pyxis

Pyxis is a statically typed, Python-style language for AuroraOS apps on the
Nintendo 3DS. **Version documented: 1.0.12.** You write a `.px` file and `pyxc`
turns it into an AURC app. The compiler emits ARM9 machine code and puts the
runtime, icon, banner and optional data files in the same `.bin`.

~~~python
print("Hello from Pyxis!")
print("Press A to quit.")
wait_key(KEY_A)
~~~

AuroraOS lists the result as a **C SDK** app. Pyxis uses the SDK for the
screens, buttons, sound, SD card and network. It has its own compiler and
runtime, with a subset of the Python library. See [What works](docs/features.md)
for what the release supports and where it was checked.

## Contents

* [Quick start](#quick-start)
* [Running it on a 3DS](#running-it-on-a-3ds)
* [Writing an app](#writing-an-app)
* [The API at a glance](#the-api-at-a-glance)
* [Documentation](#documentation)

## Quick start

Extract the Pyxis 1.0.12 release and open PowerShell in that folder. The
Windows compiler ships with its runtime and API database built in. You can
compile apps with it without installing Python or devkitARM.

~~~powershell
.\pyxc.exe version
.\pyxc.exe new Hello
.\pyxc.exe check .\Hello\Hello.px
.\pyxc.exe build .\Hello\Hello.px --name Hello
~~~

The build writes `Hello.bin` next to `Hello.px`. Use `-o` to choose a different
output path, or see [Building](docs/building.md) for packaging flags and the
source build commands.

## Running it on a 3DS

* Copy `Hello.bin` to `SD:/Aurora/Apps/C/`.
* Start AuroraOS and select **Hello** on the Home Menu.
* Press **HOME** to return to the Home Menu.

The 1.0.12 release was built with the Beta 8 SDK. For the status of
console and Beta 9 checks, see [What works](docs/features.md).

## Writing an app

A program starts at its first top-level statement. For a game, put input,
simulation and drawing inside the frame loop.

~~~python
x = 200
while running():
    if held(KEY_LEFT):
        x -= 2
    if held(KEY_RIGHT):
        x += 2
    clear(BLACK)
    circle(x, 120, 10, AURORA)
    text(8, 8, "Circle demo", WHITE)
~~~

Each call to `running()` presents the previous drawing, waits for the next
frame and reads the buttons. It returns `False` when the app is asked to
quit. See [Apps](docs/apps.md) for screens, saves and bundled data.

## The API at a glance

| Area | Start with |
|------|------------|
| Screens and drawing | `TOP`, `BOTTOM`, `clear()`, `text()`, `draw()`, `load_image()` |
| Input | `pressed()`, `held()`, `touch()`, `cpad()`, `wait_key()` |
| Sound | `load_sound()`, `play()`, `music()`, `stop_music()` |
| Files | `app_dir()`, `read_file()`, `read_bytes()`, `write_bytes()`, `pathlib.Path` |
| Network | `net_connect()`, `http_get()`, `http_post()`, TCP and UDP helpers |
| 3D | `gpu3d()`, `scene3d()`, `camera3d()`, `draw3d()` |
| Arrays | `import numpy as np`, `cores_start()`, array jobs |
| Python-style modules | `import math`, `from collections import Counter`, `from zipfile import ZipFile` |

## Documentation

| Page | What it covers |
|------|----------------|
| [What works](docs/features.md) | Feature status, platform requirements and the release's verification |
| [Language reference](docs/language.md) | Types, inference, operators, functions, classes and errors |
| [Modules](docs/modules.md) | Imports and the Python library coverage |
| [Binary data and modules](docs/binary.md) | Bytes, memory views, regular expressions, collections, iterators, paths and ZIP |
| [Apps](docs/apps.md) | The frame loop, the SDK, SD paths, assets and app packaging |
| [Helper cores](docs/helper-cores.md) | Array jobs on ARM11 and fallback to ARM9 |
| [Building](docs/building.md) | The compiler commands and how to rebuild from source |
| [Source layout](docs/source-layout.md) | The compiler, runtime and where the code lives |
| [API reference](docs/api/api.html) | Searchable signatures, also in [text](docs/api/api.txt) and [JSON](docs/api/api.json) |
