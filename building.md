# Building

Use the release's `pyxc.exe` to build apps on Windows. Rebuild the compiler
or the ARM runtime only when working on Pyxis itself. Run the commands
below from the extracted Pyxis release. Back to the [README](../README.md).

## Commands

| Command | What it does |
|---------|--------------|
| `pyxc version` | Prints the installed compiler version |
| `pyxc new NAME` | Writes `NAME/NAME.px` and `NAME/NAME.icon` |
| `pyxc check game.px` | Reports source errors without writing an app |
| `pyxc build game.px --name Game` | Writes `game.bin` beside the source |
| `pyxc api --html -o api.html` | Writes the searchable API. Use `--json` for tools or `--text` for a plain listing |

The short form is `pyxc game.px --name Game`. In PowerShell, use
`.\pyxc.exe` if the compiler is in the current directory. See the
[quick start](../README.md#quick-start).

## App options

| Option | What it changes |
|--------|-----------------|
| `--name NAME` | Sets the app name. Required for a build. |
| `-o FILE` | Chooses the output `.bin` path |
| `--icon FILE` | Uses a `.png`, `.bmp` or `.icon` as the Home Menu icon |
| `--banner FILE` | Embeds a BannerStudio `.bnr` |
| `--data DIR` | Bundles this folder in place of the adjacent `data/` directory |
| `--no-data` | Leaves the data directory out |
| `--heap KB` | Sets the Pyxis heap size in KiB. Default 8192. |
| `--no-lines` | Omits line tracking for errors at run time |
| `-v` | Prints where the build places code and globals |

See [Apps](apps.md) for SD paths, icons, banners and bundled data.

## Building the compiler on a PC

The release includes the generated `compiler/rt_blob.c` and `compiler/api_def.c`.
These let you build the host compiler without an ARM toolchain.

~~~sh
cd compiler
gcc -std=gnu11 -O2 -o pyxc front.c check.c gen.c image.c api.c main.c \
    rt_blob.c api_def.c brand.c brandname.c plat_posix.c
./pyxc version
~~~

For a Windows x64 cross-build, run `sh tools/build_win.sh` from the release
root with Clang, lld-link and llvm-dlltool in your path. The script writes
`build/win/pyxc.exe`.

## Rebuilding the ARM runtime

Use the compatible AuroraOS SDK source tree and `arm-none-eabi-gcc`. The
runtime build also builds PCRE2 and zlib from the included `vendor/` directory.

~~~sh
python3 tools/build_runtime.py /path/to/AuroraOS
~~~

That regenerates the runtime image and the embedded API database. Rebuild
the host compiler afterward. If you use the emulator with a regenerated
runtime, regenerate `runtime.syms` from the new runtime ELF as described
in the release's `BUILDING.md`.

## The API reference

The [API reference](api/api.html) here comes from Pyxis 1.0.12. In the
source release, `compiler/api.def` contains the API entries and
`compiler/modules.inc` maps public module names to those entries. Use the
[modules page](modules.md) to see which names can be imported. The generated
listings also include helper functions that the compiler calls internally.
