# What works

Pyxis 1.0.12 by area. **Checked on a PC** refers to the compiler, the ARM
emulator or an emulated SD card. Console timing and driver behavior were
outside those checks. Back to the [README](../README.md).

| Area | State | Notes |
|------|-------|-------|
| Compiler | built | Windows x64 `pyxc.exe` and a native host compiler. One `.px` file builds one AURC `.bin`. The Windows executable was cross-built. See [Building](building.md). |
| Language | checked on a PC | Inferred static types, functions, classes, loops, comprehensions, tuples, typed lists and dicts. All 13 language fixtures passed. See [Language](language.md). |
| Imports | checked on a PC | Top-level import and from-import bind built-in module names at compile time. Aliases work. See [Modules](modules.md#imports). |
| Math | checked on a PC | Public Python 3.14 `math` names with signed 32-bit ints and 32-bit floats. Operations can differ from CPython in precision and overflow. See [Modules](modules.md). |
| Random, dates and JSON | available | Random generation with Pyxis's own seed behavior, calendar time to the second, and JSON over typed values. See [Modules](modules.md). |
| Binary data | checked on a PC | `bytes`, `bytearray`, one-dimensional `memoryview`, encodings, integer packing and binary SD I/O. See [Binary data](binary.md). |
| Regex, collections, iterators | checked on a PC | UTF-8 regex through PCRE2, four typed collection kinds and lazy iterator adapters and selections. See [Binary data and modules](binary.md#module-coverage). |
| Files and paths | checked on a PC | A writable FatFs image covered binary SD I/O. Bundled data is read from the app file on demand. See [Apps](apps.md#files-and-data). |
| ZIP | checked on a PC | Stored and Deflate entries, with reading and writing checked both ways against CPython. Extraction and its path checks were covered on an emulated SD card. See [Binary data and modules](binary.md#zip-files). |
| Drawing and input | available through the SDK | Both screens, shapes, text, images, buttons, touch and Circle Pad. The emulator stands in for hardware calls. See [Apps](apps.md). |
| Sound | available through the SDK | WAV sound and music. Bundled WAV access passed in the emulator. Console audio was outside the 1.0.12 checks. |
| GPU 3D | available from the Home Menu | Top-screen PICA200 drawing. Check `gpu3d()` before drawing. See [Apps](apps.md#drawing-in-3d). |
| Camera | available through the SDK | Camera start, readiness, drawing and BMP saves use the console's existing camera permission setting. Console camera behavior was outside the 1.0.12 checks. |
| Network | available through the SDK | Saved Wi-Fi connection, HTTP(S), TCP and UDP. See the [API reference](api/api.html). |
| ARM11 helper cores | checked in emulation | Supported NumPy-style array operations can run on helpers. Main-CPU fallback and the helper regression suite passed. Console timings depend on the hardware. See [Helper cores](helper-cores.md). |

## What still needs a console check

The 1.0.12 report records host and ARM emulator results. It does not claim a
run of Windows `pyxc.exe` or a hardware run on either Old or New 3DS. The Beta 9
archive used as the style reference was not used to rebuild 1.0.12. See
[Verification](verification.md) for the test details.
