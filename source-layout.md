# Source layout

Where the code for each part of Pyxis lives. Paths are relative to the
Pyxis 1.0.12 source release. Back to the [README](../README.md).

| Area | Source | What it does |
|------|--------|--------------|
| Front end | `compiler/front.c` | Reads indentation, tokens and expressions into a syntax tree |
| Types and imports | `compiler/check.c`, `compiler/modules.inc` | Infers and checks types, binds module names and selects each function specialization |
| ARM9 code | `compiler/gen.c` | Writes ARMv5TE instructions, branches and constants |
| App image | `compiler/image.c` | Packs the runtime, code, icon, banner, and optional data into an AURC file |
| API | `compiler/api.def`, `compiler/api.c` | Describes the calls used by the checker, generator and reference output |
| Runtime | `runtime/pyx_rt.c` | Supplies values, collections, formatting, memory management and the SDK bindings |
| Binary sequences and ZIP | `runtime/pyx_binary.inc`, `runtime/pyx_view.inc`, `runtime/pyx_zip.inc` | Implements bytes, mutable buffers, memory views and ZIP entries |
| Modules | `runtime/pyx_regex.inc`, `runtime/pyx_collections.inc`, `runtime/pyx_iter.inc`, `runtime/pyx_pathlib.inc` | Runs regular expressions, typed collections, lazy iterators and path operations |
| Bundled data | `runtime/pyx_data.c` | Looks up a file in the index and reads its range from the app on SD |
| GPU | `runtime/pyx3d.c` | Draws through AuroraOS's PICA200 path |
| Helper cores | `runtime/pyx_smp.c`, `runtime/pyx_k11.c`, `runtime/pyx_kern.h` | Runs supported array jobs on ARM11 and handles fallback on ARM9 |
| Native libraries | `vendor/pcre2/`, `vendor/zlib/` | Regex matching and Deflate compression |
| Builds and verification | `tools/build_runtime.py`, `tools/build_win.sh`, `tests/` | Builds the runtime image and compiler, and exercises apps on a PC |

## How it works

~~~text
one .px file
  -> lexer and parser
  -> type checker and module resolution
  -> ARMv5TE machine code
  -> AURC .bin with the runtime, icon, banner, and optional data
~~~

The checker works out how a function is called and generates a version
for each argument type combination it needs. The app's generated code
calls the prebuilt runtime by address. The compiler includes that
runtime from `compiler/rt_blob.c`, so a normal app build has no external
link step.

## What goes in the app

| Part | When AuroraOS reads it |
|------|------------------------|
| Runtime, machine code and data index | When the app starts |
| Icon and banner | When the Home Menu needs them |
| Asset contents | When the app asks the runtime for a bundled file |

The ARM9 runs the generated program and the SDK runtime. Values use
one 32-bit word for an integer, floating point bits, a boolean or a
reference. The runtime's garbage collector manages Pyxis objects in an
8 MiB heap by default. The CPU executes floating point operations in
software. Supported array jobs can use the auxiliary ARM11 cores.
See [Helper cores](helper-cores.md) for which calls can use them.

The 1.0.12 bundled runtime grew by about 382 KiB compared with 1.0.11.
That update added binary sequences and modules including PCRE2 and zlib.
The compiler embeds the runtime in each rebuilt app.
