# Apps

Pyxis packages a `.px` program as an AuroraOS C SDK app. The `.bin` goes in
`SD:/Aurora/Apps/C/`. Back to the [README](../README.md).

## The frame loop

Drawing defaults to `TOP` (400 by 240). Pass `screen=BOTTOM` for the bottom
screen (320 by 240). Keep input, game state and drawing inside the same
`running()` loop so each update sees the current buttons and touch state.

~~~python
while running():
    clear(BLACK)
    clear(BLACK, screen=BOTTOM)
    text(8, 8, "Top screen", WHITE)
    if touching():
        x, y = touch()
        circle(x, y, 6, AURORA, screen=BOTTOM)
    if pressed(KEY_START):
        quit()
~~~

Use `wait_key()` for simple console apps that show a message and then wait
for a button. Use `fps()` inside a game to see the measured rate. The frame
wait does not guarantee that your own update and draw work complete at
60 FPS.

## Drawing in 3D

GPU 3D is available through `gpu3d()` when the app starts from the Home Menu.
Set up the view with `scene3d()` and `camera3d()`, submit geometry, then call
`draw3d()`. Put a 2D HUD on `BOTTOM` while GPU 3D owns `TOP`. The exact call
signatures are in [3D](reference/3d.md). The release's `examples/cube3d_gpu/` example
shows the whole frame loop.

## Files and data

Use `app_dir()` for the app's writable folder. Use `data/` for resources you
ship with the program.

~~~text
MyGame/
  game.px
  data/
    images/title.png
    music/battle.wav
    maps/harbor.json
~~~

pyxc includes the adjacent `data/` folder when it builds `game.px`. Its
filenames are case sensitive. Use `--data DIR` to select a different folder
or `--no-data` to skip it. The runtime paths still start with `data/` when
you use `--data`.

~~~python
title = load_image("data/images/title.png")
battle = load_sound("data/music/battle.wav")
if battle >= 0:
    music(battle)
save_path = app_dir() + "/progress.dat"
saved = write_bytes(save_path, b"\x01\x00\xff")
if not saved:
    print("Could not save.")
~~~

The bundled data folder is read only. Saves and settings go beside it,
for example `app_dir() + "/progress.dat"`. `read_file()` reads text,
`read_bytes()` reads the raw bytes, and `list_dir()` and `file_size()`
work on both SD files and bundled data. See [Binary data](binary.md)
for `bytes`, Path and ZIP.

### What loads at startup

The runtime, compiled program and asset index share the 12 MiB ARM9 image
limit. Asset contents stay in the `.bin` on the SD card. The runtime opens
the app file and reads the range for a requested resource. The whole file
must still fit on FAT32, up to 4 GiB minus one byte.

An individual `read_bytes()` loads the entire file it was asked for.
`load_sound()` decodes a WAV into the SDK's sound pool. Keep only the tracks
you need loaded and use `unload_sounds()` when switching sets.

## Icon and banner

The required `--name` sets the Home Menu name. Set `--icon` to a `.png`, `.bmp` or
`.icon` to choose an icon. Set `--banner` to a BannerStudio `.bnr` to embed it in
the app. The default banner is a spinning Pyxis star with the app name.

~~~powershell
.\pyxc.exe build .\game.px --name "My Game" --icon .\icon.png --banner .\game.bnr
~~~

## SDK features

* **Camera** uses AuroraOS's camera permission setting. Start with
  `cam_allowed()`, then use `cam_start()`, `cam_ready()`, `cam_draw()` and
  `cam_stop()`. `cam_save_bmp()` takes a writable SD path.
* **Network** uses the saved Wi-Fi network. Start with `net_connect()`.
  HTTP(S) and socket helpers are in the [network reference](reference/network.md).
* **Helper cores** are for supported NumPy-style array operations. Use
  `cores_start()` to try them. See [Helper cores](helper-cores.md).

The Pyxis API does not bind every feature in AuroraOS's current C SDK.
Video, Aurora Menu plugins and raw camera frame buffers are outside the
1.0.12 bindings.
