# Skins and hit sounds

A skin is a mod in a folder, with its pictures and sounds next to its `init.lua`:

```
mods/
  myskin/
    init.lua
    tap.png
    drag.png
    tap.wav
```

```lua
-- init.lua
skin.note("tap", "tap.png")      -- tap, drag, flick, or tap_multi for notes hit at the same time
skin.note("drag", "drag.png")
hitsound("tap", "tap.wav")       -- tap (holds too), drag or flick
skin.line({ ap = "#ffd27f", fc = "#7fd4ff", normal = "#ffffff" }) -- the judge line's colours
```

- Pictures are PNG or JPG, scaled to fit inside the game's note.
- Sounds must be WAV files in 16-bit PCM. Most audio editors can export that, or with ffmpeg:
  `ffmpeg -i tap.mp3 -c:a pcm_s16le tap.wav`.
- The judge line colours are for an all perfect run (`ap`), a full combo (`fc`) and everything else (`normal`).

A skin only changes how the chart looks and sounds, never what it tells the player: notes stay where the game puts
them.

To turn a skin on and off from the settings, see [[Settings]].
