# Pyxis

Python-style language that compiles to native ARM code for AuroraOS on the Nintendo 3DS. Version 1.0.12, built for AuroraOS Beta 8.

```sh
pyxc new hello
pyxc build hello/hello.px --name Hello
```

Copy `hello/hello.bin` to `SD:/Aurora/Apps/C/` and start it from the Home Menu.

```python
x = 200.0
while running():
    if held(KEY_RIGHT):
        x += 2.5
    clear(BLACK)
    circle(int(x), 120, 10, AURORA)
```

Built-ins are available without imports. See [module support](../modules.md) for supported imports and module APIs.

## Guides

| Page | Contents |
|---|---|
| [cli.md](cli.md) | `pyxc` commands and build options |
| [Language reference](../language.md) | Types, syntax and what is left out |
| [Binary data and modules](../binary.md) | Bytes, bytearray, memoryview, regex, collections, iterators, paths, and ZIP |
| [../HELPER-CORES.md](../helper-cores.md) | Using the other ARM11 cores for `numpy` maths |

## Reference

| Page | Contents |
|---|---|
| [builtins.md](builtins.md) | `print`, `len`, `range`, conversions, `rgb` |
| [strings.md](strings.md) | `str` methods |
| [lists.md](lists.md) | `list` methods |
| [dicts.md](dicts.md) | `dict` methods |
| [math.md](math.md) | `sqrt`, trigonometry, rounding, random numbers |
| [app.md](app.md) | The frame loop, app paths, memory |
| [drawing.md](drawing.md) | Screens, colours, shapes and text |
| [images.md](images.md) | Loading, creating and drawing pictures |
| [input.md](input.md) | Buttons, Circle Pad and touchscreen |
| [sound.md](sound.md) | Sound effects and music |
| [files.md](files.md) | SD card files and folders |
| [system.md](system.md) | Clock, battery and console information |
| [network.md](network.md) | Wi-Fi, HTTP, TCP and UDP |
| [json.md](json.md) | Reading JSON |
| [3d.md](3d.md) | Hardware 3D on the PICA200 |
| [numpy.md](numpy.md) | 1-D and 2-D float arrays |
