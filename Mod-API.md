# Mod API

A mod is `mods/<name>.lua` or `mods/<name>/init.lua`, run in name order. Names starting with `_` are skipped. Mods
are loaded with `require`, so a mod can `require("other")` and get what it returns. A mod installed from GitHub
([[Publishing a mod]]) is a folder too, in `installed/<owner>/<name>/`, and runs before them.

```lua
local UE = CS.UnityEngine                        -- any class by full name
local go = UE.GameObject("name")                 -- calling a class runs its constructor
local image = go:AddComponent(UE.UI.Image)       -- a class passed for a System.Type becomes that type
image.color = { 1, 1, 1, 0.5 }                   -- structs are tables, by field name or in order
print(image.transform.anchoredPosition.x)        -- fields, properties and methods by name

hook(CS.ScoreControl, "Perfect", {               -- runs around a game method
  before = function(self, noteCode, judgeTime) end,
  after = function(self, noteCode, judgeTime, pos, flag, result) end, -- returning a value replaces the result
})
on("update", function() end)                     -- every frame, also "load" and "unload"

local enabled = setting("Show the thing", true)  -- a toggle in the Phigros++ settings tab, saved
local other = setting("Other thing", false, "My mod") -- or in a tab of its own
local size = setting("Size", 1.0, { 0.5, 2 })    -- a slider, whole numbers when the default is one
local offset = setting("Offset", 0, { -100, 100, step = 5, unit = "ms", hint = "*Shown under it" })
                                                 -- with a step: - and + buttons and the value on the right
local style = setting("Style", "osu", { "osu", "classic" }) -- a choice, tapping it picks the next one
button("Open the log", function() end)           -- a button running a function
link("Open the log", function() end)             -- a label with the game's arrow button, as on its Misc page
button(function() return "Score: " .. n end, fn) -- a label can be a function, the button follows what it returns
button("Reset", fn, "My mod", function() return enabled() end) -- shown only while the function returns true, and
                                                 -- a setting takes the same last argument
button("Delete all", fn, "My mod", nil, true)     -- a red label, for what can't be undone
progress(function() return done, "Downloading" end) -- a bar filled from 0 to 1, with a text in its middle or
                                                 -- { left =, center =, right = }, redrawn every frame
tab("My mod", function() return enabled() end)   -- a tab shown only while the function returns true, the tab
                                                 -- "Profile" puts rows on the game's Profile page
tab("My mod", nil, function(view, font) end)     -- a tab drawing its page itself each time the settings are built:
                                                 -- view is a RectTransform as high as the list, centred on screen
row(190, function(area) end, "My mod")           -- an empty row 190 high that the function fills each time the
                                                 -- settings are built, for a preview
if enabled() then end
enabled(false)                                   -- sets it, as if the player had
on("setting", function(label, value) end)        -- the player changed a setting
```

Everything below hands out plain Lua copies: mods watch the game, they never steer it. Custom charts add songs to
it ([[Custom charts]]), they don't change how the game's own play.

```lua
on("scene", function(name) end)                  -- "ChapterSelector", "SongSelector", "Level"... also once after load
after(2, fn) every(0.5, fn)                      -- both return a function that cancels them
toast("Saved")                                   -- a message at the bottom left of the screen for 4 seconds: three
                                                 -- show at once, the next ones wait their turn. never over a song:
                                                 -- one made meanwhile shows once it's left. one saying what another
                                                 -- on screen or waiting says isn't made, whatever its icon
toast("Saved", 8)                                -- for 8 seconds: 10 at most, a negative time is an error
local dismiss = toast("Update ready", { seconds = 10, icon = "star", tap = function() end })
                                                 -- with one of ui.icon's icons (or avatar = a player's, the game's
                                                 -- key of it), running a function when tapped (as a button's
                                                 -- does). a tap dismisses a toast, and so does the function
                                                 -- toast returns
local sprite = image("logo.png")                 -- a Sprite from a png or jpg next to the mod's file
local util = require("util")                     -- util.lua (or util/init.lua) of the mod's own folder, run once
phigrospp.dir()                                  -- the mod's folder: installed/<owner>/<name>/, mods/<name>/, or
                                                 -- mods/ for a single file
```

Pages over the song list are made of copies of its own parts, so they look and move like the game.

```lua
local ui = phigrospp.ui
ui.icon("trophy")                                -- a Lucide icon (lucide.dev) as a white Sprite tinted by its Image:
                                                 -- arrow-left, badge-check, check, clock, crown, eye, fast-forward,
                                                 -- lock, pause, pencil, play, rewind, send, skip-back, square,
                                                 -- square-check, star, trash-2, trophy, user-plus, users, x, or
                                                 -- another icon's svg
ui.clone(button, { -150, 0 }, fn)                -- a copy of a game button moved by an offset, running fn instead
ui.sideButton(play, 1, sprite, fn)               -- a copy of a play button one slot left of it, showing a sprite
ui.switch("Practice", function() return on end, fn) -- a switch like the song list's Mirror one, after it and those
                                                 -- already there: lit while the function says so, fn runs on a tap
ui.shortcut("users", fn)                         -- a tab left of the chapter screen's settings and of those already
                                                 -- there, showing an icon: asked for at each "ChapterSelector" scene
local page = ui.page()                           -- slides the song list out to the left and an empty page in
page:part("cover")                               -- a copy of a song list part where it is: topbar, shadows,
                                                 -- background (the list's dimming), info (record panel), cover,
                                                 -- selected, up, down, back, play
page:back() page:play(fn)                        -- the back button closes the page, the play button runs fn
page:list({ count = n, row = fn, selected = fn, select = fn }) -- the song list's list: row(row, i) sets a
                                                 -- SongListItem, selected(row, i) the middle one's songName, artist,
                                                 -- level and levelText, select(i) runs when it changes
page:close()                                     -- slides back
if ui.confirm({ title = "Delete replay", message = "...", yes = "Delete", danger = true }) then end
                                                 -- the game's popup, from a button's function or a coroutine:
                                                 -- waits for the choice and returns true for yes, danger makes yes
                                                 -- red, no = false leaves yes alone, yes = false no alone,
                                                 -- grid = { cells = list, columns = n } in aligned columns, a cell
                                                 -- being a text or a tile to tap: { icon = sprite, label = "Hidden",
                                                 -- colour = {1, 0.4, 0.4, 1}, tap = fn, on = function() return lit end,
                                                 -- note = function() return "×1.06" end }, grid.height high
                                                 -- (one column is centered),
                                                 -- input = a placeholder: a text box, its text returned second,
                                                 -- progress = fn returning (0 to 1, message): a bar, redrawn
ui.close(...)                                    -- closes the open popup, its confirm returning what's given
local value = ui.choose("ggmolly#0042", {        -- a popup of tiles to pick one of, called like confirm: returns the
  { icon = "eye", label = "Watch", colour = ui.colours.green, value = "watch" } }) -- value of the one tapped, nothing
                                                 -- when the player backs out
ui.bar(parent, name, { x, y }, { w, h }, colour) -- a bar slanted like the game's, from its top left corner
ui.cover(parent, name, { x, y }, { w, h }, id)   -- a song's illustration cut to fill such a bar, what's put in it
                                                 -- is cut to its shape too
local panel = ui.panel(canvas, name, closed)     -- a screen sliding in over a canvas and its shade: panel.transform
                                                 -- to fill, panel.close() slides it out, then closed() runs
local canvas, width = ui.screen(name, order)     -- a canvas over everything in any scene, 1080 units high like the
                                                 -- game's menus and `width` wide, whose buttons take taps
local view = ui.view("my-mod")                   -- a screen of its own over the menus, like the rooms: view.show(
                                                 -- "list") slides a panel in (another one's out), view.hide() out,
                                                 -- view.shown() names the one showing. the song list under it
                                                 -- takes no touch meanwhile. view.part(name, key, draw)
                                                 -- draws a part of it again only when its key changed, placed in
                                                 -- units from its bottom left: view.height (1080), view.width
view.text(parent, { x, y }, 40, "Text", colour)  -- its pieces: a text, view.icon(parent, pos, size, "crown", colour),
                                                 -- view.plate(parent, pos, size, colour, fontSize, label, ink) a
                                                 -- slanted bar with a centred text, view.action(parent, pos, width,
                                                 -- label, fn, lit) a button, view.back(root, fn) the back arrow,
                                                 -- view.tappable(shape, fn) makes anything a button,
                                                 -- view.checkbox(parent, pos, label, checked, fn) a checkbox ending
                                                 -- at pos (ui.checkbox takes a name, a font and a size too),
                                                 -- view.titles(root, { "Rooms", "Friends" }, "Rooms", pick) the top
                                                 -- bar's titles for screens that go together: pick(title) runs
                                                 -- when another one's is tapped
ui.colours                                       -- what they're drawn in: white, dim, faint, dark, gold, green, red,
                                                 -- and EZ, HD, IN, AT for a level's plate
ui.toasted(x, y)                                 -- whether a point of the screen (pixels) is on a toast, for what
                                                 -- reads the touches itself
ui.avatar(parent, name, pos, size, key)          -- a player's avatar in a square, from the game's key of it
local list = ui.list(parent, name, pos, size, w) -- a list scrolling like the game's: bars w wide go in list.rows at
                                                 -- { -y * slope, -y }, list.content.sizeDelta's y is their height
ui.video(parent, name, pos, size, url, poster)   -- a RawImage looping a video of a url or a file without sound,
                                                 -- showing poster (a Texture) until it plays
ui.fit(rawImage, texture)                        -- shows a texture, the image shrinking to its shape
phigrospp.texture(bytes)                         -- a Texture2D of a png's or jpg's bytes
phigrospp.share("https://phigros.tools")         -- Android's share sheet for a text, the clipboard on iOS
local data, name = phigrospp.pick("application/zip") -- Android's file picker for mime types, from a button's function
                                                 -- or a coroutine: waits and returns the file's bytes (32 MB at
                                                 -- most) and name, nothing when the player backs out, nil and why
                                                 -- when it can't be read
on("link", function(url) end)                    -- the app was opened or brought back by a phigrospp:// link
phigrospp.feature("android.hardware.telephony")  -- whether the device has an Android hardware feature, false on iOS
phigrospp.private()                              -- the app's own folder, which no other app can read
phigrospp.frameRate(120)                         -- asks Android to keep the screen at 120 Hz when idle, none for the fastest
phigrospp.refreshRate() phigrospp.thermal()      -- the screen's rate now (Hz), Android's thermal status (0 none to 6)
phigrospp.targetFrameRate()                      -- the frame rate Unity aims for (Application.targetFrameRate can't be read on iOS)
phigrospp.system()                               -- the system and its version, "Android 14" or "iOS 17.5"
phigrospp.platform                               -- "android" or "ios"
phigrospp.busy()                                 -- seconds Phigros++ ran on the game's thread since it started
phigrospp.spent                                  -- seconds each mod's handlers and hooks took since load, by mod name
on("replays", fn)                                -- a replay was recorded or deleted
on("best", function(path) end)                   -- a recorded play beat or tied the chart's record (with modifiers:
                                                 -- the best of the player's replays with the same ones), path is its replay
phigrospp.replay.bests(list)                     -- of a chart's replays, the best for each set of modifiers, by its bits
phigrospp.replay.chunk(from)                     -- the frames of the song being played after the first `from`, as a
                                                 -- replay of their own, and how many there are now (nil, from when
                                                 -- none is new): a play streams with it, Rooms sends one twice a second
phigrospp.replay.follow("name#0042")             -- plays another player's stream in game as it comes, nil stops
phigrospp.replay.feed(data)                      -- gives what follow plays each chunk(): the first starts its chart,
                                                 -- feed() with nothing says the stream is over
phigrospp.replay.button("star", function() end)  -- one more button in the replay player's row, with one of ui.icon's
                                                 -- icons, running the function when tapped
phigrospp.replay.marks()                         -- the goods, bads and misses of the replay being watched, in order:
                                                 -- {t = 42.5, judgement = "miss"}, t in seconds into the chart
phigrospp.replay.state()                         -- the replay being watched, nil when none is: frames (each one's t
                                                 -- is its song time) and cursor, the frame it's at
phigrospp.replay.takeover()                      -- stops watching: the song starts again for the player to play
phigrospp.read(path) phigrospp.write(path, data) -- a whole file, written through a temporary one, bundle/<path>
                                                 -- reads a file of the bundle
phigrospp.fetch("GET", url, body, function(status, body) end, timeout) -- an HTTP request, returns its
                                                 -- UnityWebRequest, timeout in seconds (30, 0 for none)
local socket = phigrospp.socket("wss://...", {   -- a WebSocket carrying texts: socket.send(text), socket.close()
  open = function() end, message = function(text) end, close = function() end }) -- close: it ended or never opened
local channel = phigrospp.channel("/api/room", domain, heard, closed) -- a socket of phigros.tools signed in
                                                 -- with the player's key (domain goes before what's signed):
                                                 -- heard[t](message) runs for each json object by its t, "welcome"
                                                 -- first, closed() once it ended. channel.send takes a table
phigrospp.find(transform, "A/B")                 -- a child, the error names what's missing after a game update

on("song", function(chart) end)                  -- a song starts: {id, name, difficulty = "IN", level = "15", notes...}
on("hit", function(hit) end)                     -- {judgement = "perfect", offset = -12.5, combo = 40, note = "tap", x = 860, y = 320}:
                                                 -- offset in ms (nil for a miss), note is tap, drag, hold or flick,
                                                 -- x and y in screen pixels (nil while a replay is sought)
on("pause", fn) on("resume", fn) on("leave", fn) -- leave is quitting, retrying or finishing
on("finish", function(result) end)               -- the song ended, result is stats()
playing()                                        -- the chart being played, or nil
stats()                                          -- {score, accuracy, combo, maxcombo, fc, ap, perfect, good, bad, miss...}
touches()                                        -- this frame's fingers {id, phase, x, y}, screen pixels, replayed ones while watching (none while paused)
replaying()                                      -- true while a replay plays
phigrospp.jump(42.5)                             -- puts the song being played 42.5 s into its chart, with its music:
                                                 -- going forward the game misses the notes jumped over, going back
                                                 -- the notes from there on come back unjudged, the score stays as
                                                 -- it is. the one way to steer a song, a replay makes the same jumps
phigrospp.jump(42.5, 60)                         -- leaves only the notes from there to 60 s on the field, whichever
                                                 -- way it goes and with none missed: a section to practise
phigrospp.jump(40.5, 60, 42.5)                   -- the same with the music from 40.5 s: a lead-in before the notes
on("jump", function(t) end)                      -- the song jumped to t
phigrospp.restart()                              -- puts the song being played back at its start in place, every note
                                                 -- unjudged and nothing scored, the music waiting like a fresh start
on("restart", fn)                                -- the song was put back at its start
phigrospp.pausing(false)                         -- the song being played can't be paused from its button nor started
                                                 -- again until it's left, for a play others wait on. pausing() says
                                                 -- whether it can
phigrospp.speed(1.5)                             -- how fast the song being played runs until it's left: its music,
                                                 -- whose pitch follows, and its notes. phigrospp.speed() reads it
on("chart", function(chart) end)                 -- a song's Chart as the game loaded and mirrored it, before it's
                                                 -- laid out: what it's given then is what plays
phigrospp.hold(function(x, y) return x < 200 end, 0.4, fn) -- runs fn once a finger stayed 0.4 s where the
                                                 -- function says a point of the screen (pixels) is
phigrospp.modifiers.play()                       -- the modifiers of the song being played as their bits, 0 for none
                                                 -- (see [[Modifiers]]), and the seed Random shuffled its chart from
phigrospp.modifiers.pick()                       -- the ones the player picked for the next song, pick(mask) sets them
phigrospp.modifiers.list                         -- every modifier: {id = "HR", bit = 16, name, percent, colour, icon}
phigrospp.modifiers.total(score, mods)           -- the score a play counts for with its modifiers
phigrospp.modifiers.fits(id, "IN")               -- whether a chart plays with modifiers: one with effects of its own doesn't
phigrospp.modifiers.strip(parent, mods, { 0, 0 }, 48) -- their plates in a row under parent, each 48 wide
phigrospp.pauseButton(x, y)                      -- whether a point of the screen (pixels) is on the pause button
phigrospp.counts()                               -- whether the song being played counts, false for a replay. a play
                                                 -- with modifiers counts: it's recorded, and saves nothing either
phigrospp.counts(false)                          -- it doesn't: not recorded, its result shows without saving

songs() song("Glaciaxion.SunsetRay.0")           -- {id, name, composer, illustrator, charts = {IN = {constant, charter}}}
phigrospp.unlocked(id, "IN")                     -- whether the player can play a chart of the game: they have it unlocked
phigrospp.play(id, "IN", mods, seed)             -- starts a chart of the game from any screen as its song list does, with
                                                 -- these modifiers (none when left out) instead of the player's picks
rks() language()                                 -- the player's RKS (0 until the game computes it), "english"...
phigrospp.tag()                                  -- the player's "name#0042" on phigros.tools, nil without a profile
records()                                        -- every chart the player has a record on:
                                                 -- {id, difficulty = "IN", score, accuracy, fc}, read from the save
appearance()                                     -- {avatar, background} the player picked, "" for the game's
grade(996761, true)                              -- the game's letter for a score, "φ", "V", "S"... "F"
phigrospp.emit("my-event", ...)                  -- runs on("my-event") handlers, for mods talking to each other
on("room", function(room) end)                   -- the room the player is in changed ([[Rooms]]), nil once out of it
```

Cosmetics take files next to the mod's file. They change how the chart looks, never what it tells the player.

```lua
chapter{ code =, title =, cover =, songs = {...} } -- a chapter of new songs ([[Custom charts]]), or
chapter{ url =, key = }                          -- one described by a manifest at a url, signed by the key
hitsound("tap", "tap.ogg")                       -- tap (also holds), drag or flick, any sound Android plays
skin.note("tap", "tap.png")                      -- tap, drag, flick, hold_head, hold, hold_tail, or tap_multi... for
                                                 -- notes hit together, scaled to fit inside the game's note (a
                                                 -- hold's body is as wide and stretched over the hold)
skin.note("tap", function(game) return sprite end) -- or the Sprite itself, made from the game's
skin.stretch(texture, y, height, rows)           -- a texture of `rows` rows from the `height` rows over row y of
                                                 -- another, for a hold's body as high as the game's
skin.effect("hit.png", { columns = 8, rows = 4, seconds = 0.5, scale = 1, perfect = "#ffec9f", good = "#b4e1ff",
  sparks = false })                              -- the hit effect: frames from the top left, each `scale` times as
                                                 -- wide as the game's, tinted, with or without the game's sparks
skin.line({ ap = "#ffd27f", fc = "#7fd4ff", normal = "#ffffff" }) -- judge line colours, the chart keeps its alpha
```

- Overloads are picked from the arguments. To hook an overloaded method, pass its parameter count or type names:
  `hook(Class, "Name", 2, callbacks)` or `hook(Class, "Name", { "System.Single", "*" }, callbacks)`.
- Numbers, booleans and strings convert both ways, enums are integers, arrays index from 0 like in C#.
- Unity calls are only safe on the main thread: in `on("update")`, in hooks on game methods, and at load.
- Unity objects a mod creates (constructors, `Object.Instantiate`) are destroyed before every reload. `on("unload")`
  is only needed for anything else.

| Helper | |
|---|---|
| `il2cpp.find(pattern)` | Sorted class names matching a Lua pattern |
| `il2cpp.describe(Class)` | Every field and method of a class and its parents, for `print` |
| `il2cpp.class(name)` | A class whose name isn't a Lua identifier (`List`1`) |
| `il2cpp.classof(obj)`, `il2cpp.is(obj, Class)` | Runtime class checks |
| `il2cpp.alive(obj)` | False for nil and for destroyed Unity objects |
| `il2cpp.typeof(Class)`, `il2cpp.string(s)` | A `System.Type` or `System.String` object |
| `il2cpp.bytes(s)`, `il2cpp.unbytes(array)` | A `byte[]` of a Lua string, and back |
| `phigrospp.hex(s)`, `phigrospp.unhex(s)` | Bytes as hex, and back |
| `phigrospp.base64(s)`, `phigrospp.unbase64(s)` | Bytes as base64, and back |
| `phigrospp.crypto.verify(pub, msg, sig)` | Whether an Ed25519 signature is the key's (raw bytes) |
| `phigrospp.phc(data)` | The chart json of a `.phc` file |
| `phigrospp.unzip(data)` | The files of a zip as `{ path = data }`, an error for the player when a path leaves the folder or it unpacks to too much |
| `phigrospp.decode(path)` | Decodes audio on a thread: `job:poll()` gives nothing until a `float[]`, channels and rate |
| `unhook(id)`, `now()` | |
| `il2cpp.gc(false)`, `il2cpp.gc(true)` | Stops the game's garbage collector, starts it again with a collection (the core stops it during songs) |
| `phigrospp.version`, `phigrospp.app` | The Phigros++ running, and the one the app came with |
| `phigrospp.native`, `phigrospp.game` | What the app was built for |
