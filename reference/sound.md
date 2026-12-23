# Sound

[Index](README.md)

WAV sound effects and music.

## load_sound

```python
def load_sound(path: str) -> int
```

Loads a WAV file from embedded data or SD and returns its number, or -1.

```python
hit = load_sound(app_dir() + "/hit.wav")
```

## play

```python
def play(sound: int, volume: int = 100) -> None
```

Plays a sound once, at volume 0 to 100.

```python
hit = load_sound(app_dir() + "/hit.wav")
play(hit, 80)
```

## music

```python
def music(sound: int, volume: int = 100) -> None
```

Plays a sound over and over, as music.

```python
song = load_sound(app_dir() + "/theme.wav")
music(song, 60)
```

## stop_music

```python
def stop_music() -> None
```

Stops the music.

```python
stop_music()
```

## stop_sounds

```python
def stop_sounds() -> None
```

Stops every sound effect.

```python
stop_sounds()
```

## unload_sounds

```python
def unload_sounds() -> None
```

Frees every loaded sound.

```python
unload_sounds()
```

## sound_available

```python
def sound_available() -> bool
```

Whether the sound hardware is there to play to.

```python
if not sound_available():
    print("no sound hardware")
```
