# Command line

[Index](README.md)

```sh
pyxc build game.px --name Game [options]   # build an AuroraOS app
pyxc check game.px                         # check it without building
pyxc new NAME                              # start a new project
pyxc api [--html|--json|--text] [-o FILE]  # print the API reference
pyxc version
```

## build

```sh
pyxc build game.px --name "Space Game" --icon icon.png
```

| Option | Description |
|---|---|
| `--name NAME` | The app's name. Required. Drawn on the default banner. |
| `-o FILE` | Where to write the app. Default: next to the source, with a `.bin` extension. |
| `--icon FILE` | Home Menu icon: a `.icon` text file, `.png` or `.bmp`. Default: a file named like the source with one of those extensions, otherwise the Pyxis logo. |
| `--banner FILE` | A BannerStudio `.bnr` to embed. Default: the spinning Pyxis banner. |
| `--data DIR` | Bundle a different asset folder. Defaults to the `data/` folder next to the source. |
| `--no-data` | Skip embedding. File operations keep using the SD card. |
| `--heap KB` | Memory for strs, lists, dicts and objects. Default 8192. |
| `--no-lines` | Leave out the line numbers used in run-time error messages. |
| `-v` | Print where the code and globals are placed. |

The icon, banner, and bundled data are embedded in the `.bin`. Put the file in `SD:/Aurora/Apps/C/` and start it from the Home Menu.

## Embedded data

Put assets next to the source file in `data/`. Subfolders are included
recursively. They keep their names, and paths are case-sensitive.

```text
MyGame/
  game.px
  data/
    images/title.png
    music/battle.wav
    maps/harbor.json
```

```python
title = load_image("data/images/title.png")
battle = load_sound("data/music/battle.wav")
map_text = read_file("data/maps/harbor.json")
if battle >= 0:
    music(battle)
```

`--data DIR` changes which host folder to use, while the app still reads
`data/...` at runtime. Paths built with `app_dir() + "/data/..."` also work.
The embedded folder is read-only. Keep saves under a separate path such as
`app_dir() + "/save.txt"`. Use `exists`, `is_dir`, `list_dir`, and
`file_size` to inspect bundled contents. Builds without a data folder
continue to read their files from SD.

AuroraOS loads the runtime, code, and a compact file index at startup. They
share the 12 MiB ARM9 image limit. The asset contents stay in the `.bin`
on the SD card and are read when requested. The complete `.bin` must fit
within the FAT32 file-size limit of 4 GiB minus one byte. Keep generated
`.bin` files outside the folder being bundled.

`load_sound` decodes the selected PCM WAV into AuroraOS's existing shared
sound pool. The archive can hold more music than the pool can hold at once.
Load the tracks you need and call `unload_sounds()` when switching sets.

Try `examples/embedded_data/embedded_data.bin` with only the `.bin` copied to
the SD card. It loads text, a PNG, and a WAV from the app image.

## Banner

The default banner shows a spinning star and 3D PYXIS text, with the `--name` you gave drawn along the bottom. A banner passed with `--banner` is embedded as it is, so `--name` is not drawn on it.

```sh
pyxc build game.px --name Game --banner mybanner.bnr
```

## check

Reports the first error with its line and a caret under the spot.

```sh
pyxc check game.px
```

```text
game.px:2: error: giving 'x' a new value: number and str do not go together (expected a number, not str)
    x = "a"
        ^
```

## new

Makes `NAME/NAME.px` and `NAME/NAME.icon`.

```sh
pyxc new hello
pyxc build hello/hello.px --name Hello
```

## api

Prints the reference this folder is built from. The format is plain text unless you ask for `--html` or `--json`.

```sh
pyxc api --json -o api.json
```
