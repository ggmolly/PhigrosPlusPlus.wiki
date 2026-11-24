# Mod API

A mod is `mods/<name>.lua` or `mods/<name>/init.lua`, run in name order. Names starting with `_` are skipped. Mods
are loaded with `require`, so a mod can `require("other")` and get what it returns. A mod installed from GitHub
([[Publishing a mod]]) is a folder too, in `installed/<owner>/<name>/`, and runs before them. In a folder mod,
`require("util")` runs the `util.lua` (or `util/init.lua`) of its own folder first, once.

Your editor knows all of this: `node mod.mjs new` sets it up ([[Your first mod]]), and `node mod.mjs types` brings
the latest `api.lua` into a mod made before.

## The game's classes

```lua
local UE = CS.UnityEngine                        -- any class by full name
local go = UE.GameObject("name")                 -- calling a class runs its constructor
local image = go:AddComponent(UE.UI.Image)       -- a class passed for a System.Type becomes that type
image.color = { 1, 1, 1, 0.5 }                   -- structs are tables, by field name or in order
print(image.transform.anchoredPosition.x)        -- fields, properties and methods by name
```

- Overloads are picked from the arguments. To hook an overloaded method, pass its parameter count or type names:
  `hook(Class, "Name", 2, callbacks)` or `hook(Class, "Name", { "System.Single", "*" }, callbacks)`.
- Numbers, booleans and strings convert both ways, enums are integers, arrays index from 0 like in C#.
- Unity calls are only safe on the main thread: in `on("update")`, in hooks on game methods, and at load.
- Unity objects a mod creates (constructors, `Object.Instantiate`) are destroyed before every reload. `on("unload")`
  is only needed for anything else.

### `CS`

`table<string, any>`

Every class of the game and of Unity, by full name: `CS.UnityEngine.GameObject`, `CS.ScoreControl`.

### `HookCallbacks`

- `before?` `fun(self: Unity, ...)`
- `after?` `fun(self: Unity, ...): any`: returning a value replaces the result

### `hook(class, name, callbacks)` `hook(class, name, params, callbacks)`

Runs functions around a game method: `before` gets its arguments, `after` its arguments then its result.
```lua
hook(CS.ScoreControl, "Perfect", {
  before = function(self, noteCode, judgeTime) end,
  after = function(self, noteCode, judgeTime, pos, flag, result) end,
})
```

- returns `integer`: for `unhook`

### `unhook(id)`

- `id` `integer`: what `hook` returned

## Events

`on(event, function)` runs the function each time the event happens. [[Reacting to the game]] walks through the ones
used most.

| Event | When | The function gets |
|---|---|---|
| `update` | every frame | |
| `load`, `unload` | the mods loaded, they're about to reload | |
| `scene` | the game changes screen, and once after load | its name: `"ChapterSelector"`, `"SongSelector"`, `"Level"`... |
| `setting` | the player changed a setting | its label and value |
| `song` | a song starts | the `Chart` |
| `chart` | a song's Chart as the game loaded and mirrored it, before it's laid out: what it's given then is what plays | the game's Chart |
| `hit` | a note is judged | a `Hit` |
| `pause`, `resume` | the player pauses or comes back | |
| `leave` | the song is quit, retried or finished | |
| `finish` | the song ended | its `Stats` |
| `jump` | the song jumped (`phigrospp.jump`) | the time jumped to |
| `restart` | the song was put back at its start (`phigrospp.restart`) | |
| `replays` | a replay was recorded or deleted | |
| `best` | a recorded play beat or tied the chart's record (with modifiers: the best of the player's replays with the same ones) | its replay's path |
| `link` | the app was opened or brought back by a `phigrospp://` link | the url |
| `room` | the room the player is in changed ([[Rooms]]) | the room, nil once out of it |
| anything else | `phigrospp.emit` was called with it, for mods talking to each other | what it was given |

### `on(event, fn)`

Runs the function each time the event happens.

### `phigrospp.emit(event, ...)`

Runs the `on(event)` handlers with these arguments.

## Settings

Settings are rows of the Phigros++ settings tab, or of a tab of the mod's own, saved for it ([[Settings]]). Each
function takes the tab's name and a function saying whether the row shows as its last arguments.

### `setting(label, default, options?, tab?, shown?)` `setting(label, default, tab?, shown?)`

A toggle, a slider or a choice, saved. Returns its getter, which sets it when given a value (as if the player had).
```lua
local enabled = setting("Show the thing", true)                 -- a toggle in the Phigros++ tab
local other = setting("Other thing", false, "My mod")           -- or in a tab of its own
local size = setting("Size", 1.0, { 0.5, 2 })                   -- a slider, whole numbers when the default is one
local offset = setting("Offset", 0, { -100, 100, step = 5, unit = "ms", hint = "*Shown under it" })
                                                                -- with a step: - and + buttons, the value on the right
local style = setting("Style", "osu", { "osu", "classic" })     -- a choice, tapping it picks the next one
if enabled() then end
enabled(false)
```

- `options?` `table`: `{ min, max, step =, unit =, hint = }` for a slider, the values for a choice

### `button(label, fn, tab?, shown?, danger?)`

A button running a function. A label can be a function, the button follows what it returns. `danger` makes the
label red, for what can't be undone.

### `link(label, fn, tab?, shown?)`

A label with the game's arrow button, as on its Misc page.

### `progress(fn, tab?, shown?)`

A bar filled from 0 to 1, redrawn every frame: `fn` returns how far along it is and a text for its middle, or
`{ left =, center =, right = }`.

### `row(height, draw, tab?, shown?)`

An empty row `height` high that `draw` fills each time the settings are built, for a preview: `area` is its
RectTransform, as wide as the tab's rows.

### `tab(name, shown?, draw?)`

A tab shown only while `shown` returns true. The tab "Profile" puts rows on the game's Profile page. Given `draw`,
the tab draws its page itself each time the settings are built: `view` is a RectTransform as high as the list,
centred on screen, and `font` the game's.

## Timers, toasts and files

Everything below hands out plain Lua copies: mods watch the game, they never steer it. Custom charts add songs to it
([[Custom charts]]), they don't change how the game's own play.

### `scene()`

The current scene's name: "ChapterSelector", "SongSelector", "Level"...

### `after(seconds, fn)`

Runs `fn` once in `seconds`.

### `every(seconds, fn)`

Runs `fn` every `seconds`.

### `now()`

Seconds since the game started.

### `ToastOptions`

- `seconds?` `number`: at most 10
- `icon?` `Icon`: one of `ui.icon`'s icons
- `avatar?` `string`: a player's avatar, the game's key of it
- `tap?` `fun()`: runs when tapped, as a button's function does

### `toast(message, options?)`

A message at the bottom left of the screen, for 4 seconds unless told: three show at once, the next ones wait their
turn. Never over a song: one made meanwhile shows once it's left. One saying what another on screen or waiting says
isn't made, whatever its icon. A tap dismisses a toast, and so does the function it returns.
```lua
toast("Saved")
toast("Saved", 8)
local dismiss = toast("Update ready", { seconds = 10, icon = "star", tap = function() end })
```

- `options?` `number|ToastOptions`: seconds, 10 at most, a negative time is an error

### `image(path)`

A Sprite from a png or jpg next to the mod's file.

### `phigrospp.dir()`

The mod's folder: `installed/<owner>/<name>/`, `mods/<name>/`, or `mods/` for a single file.

### `phigrospp.read(path)`

A whole file. `bundle/<path>` reads a file of the bundle.

### `phigrospp.write(path, data)`

Writes a whole file, through a temporary one so a crash never leaves half of it.

### `phigrospp.root`

`string`

The phigros++ folder, where mods keep their files.

### `phigrospp.private()`

The app's own folder, which no other app can read.

### `phigrospp.find(transform, path)`

A child by path, the error naming what's missing after a game update.

- `path` `string`: "A/B"

## Screens

Pages over the song list are made of copies of its own parts, so they look and move like the game.
`local ui = phigrospp.ui` first.

### `ConfirmTile`

- `icon?` `Unity`: a Sprite
- `label` `string`
- `colour?` `Colour`
- `tap?` `fun()`
- `on?` `fun(): boolean`: lit while it returns true
- `note?` `fun(): string`

### `ConfirmOptions`

- `title` `string`
- `message?` `string`
- `yes?` `string|false`: false leaves only no
- `no?` `string|false`: false leaves only yes
- `danger?` `boolean`: makes yes red
- `grid?` `{ cells: (string|ConfirmTile)[], columns: integer, height: number }`: aligned columns, one is centered
- `input?` `string`: a text box's placeholder: its text is returned second
- `progress?` `fun(): number, string`: a bar from 0 to 1 and its message, redrawn

### `ChooseTile`

- `icon` `Icon`
- `label` `string`
- `colour?` `Colour`
- `value` `any`

### `PageList`

- `count` `integer`
- `row` `fun(row: Unity, i: integer)`: sets a SongListItem
- `selected?` `fun(row: Unity, i: integer)`: sets the middle one's songName, artist, level and levelText
- `select?` `fun(i: integer)`: runs when it changes

### `Page`

A page sliding over the song list.

### `Page:part(name)`

A copy of a song list part where it is: topbar, shadows, background (the list's dimming), info (record panel),
cover, selected, up, down, back, play.

### `Page:back()`

The back button closes the page.

### `Page:play(fn)`

The play button runs `fn`.

### `Page:list(options)`

The song list's list.

### `Page:close()`

Slides back.

### `View`

A screen of its own over the menus, like the rooms. The song list under it takes no touch meanwhile. Its pieces are
placed in units from its bottom left.

- `height` `number`: 1080
- `width` `number`
- `left` `number`: where the columns start
- `top` `number`: the middle of the top bar

### `View.show(screen)`

Slides a panel in, another one's out.

### `View.hide()`

Slides it out.

### `View.shown()`

The panel showing.

### `View.part(name, key, draw)`

Draws a part again only when its key changed.

### `View.text(parent, pos, size, text, colour?, alignment?, pivot?, box?)`

A text from the middle of its left side.

- `alignment?` `integer`: a TextAnchor, MiddleLeft when left out
- `box?` `number`: a width: what goes past it is cut and ends with "..."

### `View.icon(parent, pos, size, icon, colour?)`

One of `ui.icon`'s icons.

### `View.plate(parent, pos, size, colour, fontSize, label, ink?)`

A slanted bar with a centred text.

### `View.action(parent, pos, width, label, fn?, lit?)`

A button, lit in a colour when given one. Without `fn` it's only a label.

### `View.back(root, fn)`

The back arrow.

### `View.tappable(shape, fn)`

Makes anything a button.

### `View.checkbox(parent, pos, label, checked, fn)`

A checkbox ending at `pos`.

### `View.titles(root, titles, own, pick)`

The top bar's titles for screens that go together: `pick(title)` runs when another one's is tapped.

### `Panel`

A screen sliding in over a canvas and its shade.

- `transform` `Unity`: to fill
- `close` `fun()`: slides it out, then `closed()` runs

### `ui.colours`

`{ white: Colour, dim: Colour, faint: Colour, dark: Colour, gold: Colour, green: Colour, red: Colour, EZ: Colour, HD: Colour, IN: Colour, AT: Colour }`

What they're drawn in, and a level's plate.

### `ui.icon(name)`

A Lucide icon (lucide.dev) as a white Sprite tinted by its Image: one of the names listed, or another icon's svg.

### `ui.clone(button, offset, fn)`

A copy of a game button moved by an offset, running `fn` instead.

### `ui.sideButton(play, slot, sprite, fn)`

A copy of a play button `slot` slots left of it, showing a sprite.

### `ui.switch(label, lit, fn)`

A switch like the song list's Mirror one, after it and those already there: lit while `lit` says so, `fn` runs on
a tap.

### `ui.shortcut(icon, fn)`

A tab left of the chapter screen's settings and of those already there, showing an icon: asked for at each
"ChapterSelector" scene.

### `ui.page()`

Slides the song list out to the left and an empty page in.

### `ui.confirm(options)`

The game's popup, from a button's function or a coroutine: waits for the choice and returns true for yes.
```lua
if ui.confirm({ title = "Delete replay", message = "...", yes = "Delete", danger = true }) then end
```

### `ui.close(...)`

Closes the open popup, its confirm returning what's given.

### `ui.choose(title, choices)`

A popup of tiles to pick one of, called like confirm: returns the value of the one tapped, nothing when the player
backs out.
```lua
local value = ui.choose("ggmolly#0042", { { icon = "eye", label = "Watch", colour = ui.colours.green, value = "watch" } })
```

### `ui.bar(parent, name, pos, size, colour)`

A bar slanted like the game's, from its top left corner.

### `ui.cover(parent, name, pos, size, id, level?)`

A song's illustration cut to fill such a bar, what's put in it is cut to its shape too. It's the level's own when
the level has one. A few songs have one per
level: given a level, it's that level's.

- `id` `string`: the song's id

### `ui.panel(canvas, name, closed?, shade?)`

A screen sliding in over a canvas and its shade.

- `shade?` `number`: how dark it is (0.85), for a screen whose texts go over what's under

### `ui.screen(name, order)`

A canvas over everything in any scene, 1080 units high like the game's menus and `width` wide, whose buttons take
taps.

### `ui.view(name)`

A screen of its own over the menus.

### `ui.toasted(x, y)`

Whether a point of the screen (pixels) is on a toast, for what reads the touches itself.

### `ui.avatar(parent, name, pos, size, key)`

A player's avatar in a square, from the game's key of it.

### `ui.list(parent, name, pos, size, width?)`

A list scrolling like the game's: bars `width` wide go in `list.rows` at `{ -y * slope, -y }`,
`list.content.sizeDelta`'s y is their height. Without a width it's upright: what's put in rows scrolls straight
up and down, with a thin bar on its right.

### `ui.video(parent, name, pos, size, url, poster?, pivot?)`

A RawImage looping a video of a url or a file without sound, showing `poster` (a Texture) until it plays.

### `ui.fit(rawImage, texture)`

Shows a texture, the image shrinking to its shape.

### `ui.checkbox(parent, name, font, pos, size, label, checked, fn)`

A checkbox.

## The device

### `phigrospp.texture(bytes)`

A Texture2D of a png's or jpg's bytes.

### `phigrospp.share(text)`

Android's share sheet for a text, the clipboard on iOS.

### `phigrospp.pick(...)`

Android's file picker for mime types, from a button's function or a coroutine: waits and returns the file's bytes
(32 MB at most) and name, nothing when the player backs out, nil and why when it can't be read.

- `...` `string`: mime types

### `phigrospp.feature(name)`

Whether the device has an Android hardware feature, false on iOS.

- `name` `string`: "android.hardware.telephony"

### `phigrospp.frameRate(hz?)`

Asks Android to keep the screen at this rate when idle, none for the fastest.

### `phigrospp.refreshRate()`

The screen's rate now (Hz).

### `phigrospp.thermal()`

Android's thermal status, 0 (none) to 6.

### `phigrospp.targetFrameRate()`

The frame rate Unity aims for (`Application.targetFrameRate` can't be read on iOS).

### `phigrospp.system()`

The system and its version, "Android 14" or "iOS 17.5".

### `phigrospp.platform`

`"android"|"ios"`

### `phigrospp.busy()`

Seconds Phigros++ ran on the game's thread since it started.

### `phigrospp.spent`

`table<string, number>`

Seconds each mod's handlers and hooks took since load, by mod name.

### `phigrospp.hold(on, seconds, fn)`

Runs `fn` once a finger stayed `seconds` where `on` says a point of the screen (pixels) is.

## Network

### `phigrospp.fetch(method, url, body?, done, timeout?)`

An HTTP request, `timeout` in seconds (30, 0 for none).

- returns `Unity`: the UnityWebRequest

### `SocketHandlers`

- `open?` `fun()`
- `message?` `fun(text: string)`
- `close?` `fun()`: it ended or never opened

### `phigrospp.socket(url, handlers)`

A WebSocket carrying texts.

### `phigrospp.channel(path, domain, heard, closed)`

A socket of phigros.tools signed in with the player's key (`domain` goes before what's signed): `heard[t](message)`
runs for each json object by its `t`, "welcome" first, `closed()` once it ended.

- `path` `string`: "/api/room"

## Replays

### `phigrospp.replay.bests(list)`

Of a chart's replays, the best for each set of modifiers, by its bits.

### `phigrospp.replay.chunk(from)`

The frames of the song being played after the first `from`, as a replay of their own, and how many there are now
(nil, from when none is new): a play streams with it, Rooms sends one twice a second.

### `phigrospp.replay.follow(tag?)`

Plays another player's stream in game as it comes, nil stops.

- `tag?` `string`: "name#0042"

### `phigrospp.replay.feed(data?)`

Gives what `follow` plays each `chunk()`: the first starts its chart, `feed()` with nothing says the stream is over.

### `phigrospp.replay.button(icon, fn)`

One more button in the replay player's row, with one of `ui.icon`'s icons, running the function when tapped.

### `phigrospp.replay.marks()`

The goods, bads and misses of the replay being watched, in order, `t` in seconds into the chart.

### `phigrospp.replay.state()`

The replay being watched, nil when none is: `frames` (each one's `t` is its song time) and `cursor`, the frame
it's at.

### `phigrospp.replay.takeover()`

Stops watching: the song starts again for the player to play.

## Playing

### `Chart`

A song's chart as it starts.

- `id` `string`
- `name` `string`
- `difficulty` `Difficulty`
- `level` `string`: "15"
- `composer` `string`
- `charter` `string`
- `illustrator` `string`
- `mirror` `boolean`
- `notes` `integer`

### `Hit`

A judged note.

- `judgement` `Judgement`
- `offset` `number?`: in ms, nil for a miss
- `combo` `integer`
- `note` `"tap"|"drag"|"hold"|"flick"`
- `x` `number?`: screen pixels, nil while a replay is sought
- `y` `number?`

### `Stats`

The play so far.

- `score` `integer`
- `accuracy` `number`: over the notes judged so far
- `combo` `integer`
- `maxcombo` `integer`
- `fc` `boolean`
- `ap` `boolean`
- `perfect` `integer`
- `good` `integer`
- `bad` `integer`
- `miss` `integer`
- `early` `integer`
- `late` `integer`

### `Touch`

- `id` `integer`
- `phase` `integer`
- `x` `number`: screen pixels
- `y` `number`

### `playing()`

The chart being played, or nil.

### `stats()`

The play so far, nil outside of a song.

### `touches()`

This frame's fingers, replayed ones while watching (none while paused).

### `replaying()`

True while a replay plays.

### `phigrospp.jump(t, to?, from?)`

Puts the song being played `t` seconds into its chart, with its music: going forward the game misses the notes
jumped over, going back the notes from there on come back unjudged, the score stays as it is. The one way to steer a
song, a replay makes the same jumps. Given `to`, leaves only the notes from `t` to `to` on the field, whichever way
it goes and with none missed: a section to practise. Given `from`, the music starts there: a lead-in before the
notes.
```lua
phigrospp.jump(42.5)
phigrospp.jump(42.5, 60)
phigrospp.jump(40.5, 60, 42.5)
```

### `phigrospp.restart()`

Puts the song being played back at its start in place, every note unjudged and nothing scored, the music waiting
like a fresh start.

### `phigrospp.pausing(allowed?)`

Given false, the song being played can't be paused from its button nor started again until it's left, for a play
others wait on. Returns whether it can.

### `phigrospp.speed(x?)`

How fast the song being played runs until it's left: its music, whose pitch follows, and its notes. Returns it.

### `phigrospp.pauseButton(x, y)`

Whether a point of the screen (pixels) is on the pause button.

### `phigrospp.counts(value?)`

Whether the song being played counts, false for a replay. A play with modifiers counts: it's recorded, and saves
nothing either. Given false, it doesn't: not recorded, its result shows without saving.

### `Modifier`

- `id` `string`: "HR"
- `bit` `integer`
- `name` `string`
- `percent` `number`
- `colour` `Colour`
- `icon` `Icon`

### `phigrospp.modifiers.play()`

The modifiers of the song being played as their bits, 0 for none ([[Modifiers]]), and the seed Random shuffled its
chart from.

### `phigrospp.modifiers.pick(mask?)`

The ones the player picked for the next song, sets them when given.

### `phigrospp.modifiers.list`

`Modifier[]`

Every modifier.

### `phigrospp.modifiers.total(score, mods)`

The score a play counts for with its modifiers.

### `phigrospp.modifiers.fits(id, difficulty)`

Whether a chart plays with modifiers: one with effects of its own doesn't.

### `phigrospp.modifiers.strip(parent, mods, pos, width)`

Their plates in a row under parent, each `width` wide.

## Songs and the player

### `Song`

- `id` `string`
- `name` `string`
- `composer` `string`
- `illustrator` `string`
- `charts` `table<Difficulty, { constant: number, charter: string, cover: boolean }>`: cover: the level has its own illustration
- `cover` `Difficulty?`: the level whose illustration stands for the song, when each level has its own

### `Record`

- `id` `string`
- `difficulty` `Difficulty`
- `score` `integer`
- `accuracy` `number`
- `fc` `boolean`

### `songs()`

Every song of the game.

### `song(id)`

A song of the game, nil for none.

- `id` `string`: "Glaciaxion.SunsetRay.0"

### `phigrospp.unlocked(id, difficulty)`

Whether the player can play a chart of the game: they have it unlocked.

### `phigrospp.play(id, difficulty, mods?, seed?)`

Starts a chart of the game from any screen as its song list does, with these modifiers (none when left out) instead
of the player's picks.

### `rks()`

The player's RKS, 0 until the game computes it.

### `language()`

"english"...

### `phigrospp.tag()`

The player's "name#0042" on phigros.tools, nil without a profile.

### `records()`

Every chart the player has a record on, read from the save.

### `appearance()`

The avatar and background the player picked, "" for the game's.

### `grade(score, fc)`

The game's letter for a score: "φ", "V", "S"... "F".

## Cosmetics

Cosmetics take files next to the mod's file. They change how the chart looks, never what it tells the player
([[Skins and hit sounds]]).

### `chapter(def)`

A chapter of new songs ([[Custom charts]]): `{ code =, title =, cover =, songs = {...} }`, or one described by a
manifest at a url, signed by the key: `{ url =, key = }`.

### `hitsound(kind, file)`

Any sound Android plays, for tap (also holds), drag or flick.

### `skin.note(kind, source)`

A note's picture, scaled to fit inside the game's note (a hold's body is as wide and stretched over the hold), or
the Sprite itself, made from the game's. `tap_multi`... is for notes hit together.

### `skin.stretch(texture, y, height, rows)`

A texture of `rows` rows from the `height` rows over row `y` of another, for a hold's body as high as the game's.

### `skin.effect(file, options)`

The hit effect: frames from the top left, each `scale` times as wide as the game's, tinted, with or without the
game's sparks.
```lua
skin.effect("hit.png", { columns = 8, rows = 4, seconds = 0.5, scale = 1, perfect = "#ffec9f", good = "#b4e1ff", sparks = false })
```

### `skin.line(colours)`

Judge line colours, the chart keeps its alpha.

## Helpers

### `il2cpp.find(pattern)`

Sorted class names matching a Lua pattern.

### `il2cpp.describe(class)`

Every field and method of a class and its parents, for `print`.

### `il2cpp.class(name)`

A class whose name isn't a Lua identifier (`List`1`).

### `il2cpp.classof(obj)`

An object's class.

### `il2cpp.is(obj, class)`

Whether an object is of a class or one deriving from it.

### `il2cpp.alive(obj)`

False for nil and for destroyed Unity objects.

### `il2cpp.typeof(class)`

A `System.Type`.

### `il2cpp.string(s)`

A `System.String` object.

### `il2cpp.bytes(s)`

A `byte[]` of a Lua string.

### `il2cpp.unbytes(array)`

A Lua string of a `byte[]`.

### `il2cpp.gc(on)`

Stops the game's garbage collector, or starts it again with a collection (the core stops it during songs).

### `phigrospp.hex(s)`

Bytes as lowercase hex.

### `phigrospp.unhex(s)`

Hex as bytes.

### `phigrospp.base64(s)`

Bytes as base64.

### `phigrospp.unbase64(s)`

Base64 as bytes.

### `phigrospp.crypto.verify(pub, msg, sig)`

Whether an Ed25519 signature is the key's (raw bytes).

### `phigrospp.phc(data)`

The chart json of a `.phc` file.

### `phigrospp.unzip(data)`

The files of a zip, an error for the player when a path leaves the folder or it unpacks to too much.

### `phigrospp.decode(path)`

Decodes audio on a thread: `job:poll()` gives nothing until a `float[]`, channels and rate.

### `phigrospp.version`

`string`

The Phigros++ running.

### `phigrospp.app`

`string`

The Phigros++ the app came with.

### `phigrospp.native`

`integer`

The native version the app was built for.

### `phigrospp.game`

`string`

The game version the app was built for.
