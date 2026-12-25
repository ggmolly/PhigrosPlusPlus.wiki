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

| Field | Type | |
|---|---|---|
| `before?` | `fun(self: Unity, ...)` |  |
| `after?` | `fun(self: Unity, ...): any` | returning a value replaces the result |
| `skip?` | `fun(self: Unity, ...): boolean` | true keeps the method from running: it returns zero and `after` doesn't run |

### `hook(class, name, callbacks)` `hook(class, name, params, callbacks)`

Runs functions around a game method: `before` gets its arguments, `after` its arguments then its result. `skip` runs
after `before` with its arguments: returning true (or failing) keeps the method from running, which then returns
zero (nil, false, 0) and runs no `after`.
```lua
hook(CS.ScoreControl, "Perfect", {
  before = function(self, noteCode, judgeTime) end,
  after = function(self, noteCode, judgeTime, pos, flag, result) end,
})
```
```lua
hook(CS.LevelInfo, "UpdateInfo", { skip = function(self, level) return level == "SP" end })
```

| Parameter | Type | |
|---|---|---|
| `class` | `Unity` |  |
| `name` | `string` |  |
| `callbacks` | `HookCallbacks` |  |

Returns `integer` (id): for `unhook`

### `unhook(id)`

```lua
local id = hook(CS.ScoreControl, "Perfect", { after = function() print("perfect") end })
unhook(id) -- the method runs as the game wrote it again
```

| Parameter | Type | |
|---|---|---|
| `id` | `integer` | what `hook` returned |

## Events

`on(event, function)` runs the function each time the event happens. [[Reacting to the game]] walks through the ones
used most.

| Event | When | The function gets |
|---|---|---|
| `update` | every frame | |
| `load`, `unload` | the mods loaded, they're about to reload | |
| `scene` | the game changes screen, and once after load | its name: `"ChapterSelector"`, `"SongSelector"`, `"Level"`... |
| `songs` | a song screen opened, after its `scene`: the song list, or chapter 8's own. `ui.switch` and `ui.sideButton` go there | a `SongScreen` |
| `setting` | the player changed a setting | its label and value |
| `song` | a song starts | the `Chart` |
| `chart` | a song's Chart as the game loaded and mirrored it, before it's laid out: what it's given then is what plays | the game's Chart |
| `hit` | a note is judged | a `Hit` |
| `pause`, `resume` | the player pauses or comes back | |
| `leave` | the song is quit, retried or finished | |
| `finish` | the song ended | its `Stats` |
| `jump` | the song jumped (`phigrospp.jump`) | the time jumped to |
| `restart` | the song was put back at its start (`phigrospp.restart`), or a preview became a play (`phigrospp.preview(false)`) | |
| `replays` | a replay was recorded or deleted | its path |
| `best` | a recorded play beat or tied the chart's record (with modifiers it ranks with, or on a fan chart: the best of the player's replays with the same ones, of the same file) | its replay's path |
| `link` | the app was opened or brought back by a `phigrospp://` link (the core plays `play/<song>/<level>?mods=&seed=` and watches `replay/<sha256>` ones, see [[Replays]]) | the url |
| `room` | the room the player is in changed ([[Rooms]]) | the room, nil once out of it |
| anything else | `phigrospp.emit` was called with it, for mods talking to each other | what it was given |

### `on(event, fn)`

Runs the function each time the event happens.
```lua
on("hit", function(hit)
  if hit.judgement == "miss" then print("missed a " .. hit.note) end --> missed a flick
end)
on("finish", function(result)
  toast(("%d, %.2f%%"):format(result.score, result.accuracy)) --> 996761, 99.68%
end)
```

| Parameter | Type | |
|---|---|---|
| `event` | `Event` |  |
| `fn` | `function` |  |

### `phigrospp.emit(event, ...)`

Runs the `on(event)` handlers with these arguments.
```lua
-- in one mod
phigrospp.emit("section", 42.5, 60)
-- in another
on("section", function(from, to) print(from, to) end) --> 42.5	60
```

| Parameter | Type | |
|---|---|---|
| `event` | `string` |  |
| `...` | `any` |  |

## Settings

Settings are rows of the Phigros++ settings tab, or of a tab of the mod's own, saved for it ([[Settings]]) under the
mod's name and the label, so two mods may both have a "Size". Each function takes a last `options` table: `tab =` the
tab's name, `shown =` a function saying whether the row shows.

### `RowOptions`

| Field | Type | |
|---|---|---|
| `tab?` | `string` | the tab the row is in, "Phigros++" when not given |
| `shown?` | `fun(): boolean` | the row shows only while it returns true |

### `setting(label, default, options?)`

A toggle, a slider or a choice, saved. Returns its getter, which sets it when given a value (as if the player had).
```lua
local enabled = setting("Show the thing", true)                 -- a toggle in the Phigros++ tab
local other = setting("Other thing", false, { tab = "My mod" }) -- or in a tab of its own
local size = setting("Size", 1.0, { 0.5, 2 })                   -- a slider, whole numbers when the default is one
local offset = setting("Offset", 0, { -100, 100, step = 5, unit = "ms", hint = "*Shown under it" })
                                                                -- with a step: - and + buttons, the value on the right
local style = setting("Style", "osu", { "osu", "classic", shown = enabled }) -- a choice, picked in a dropdown
if enabled() then end
enabled(false)
```

| Parameter | Type | |
|---|---|---|
| `label` | `string` |  |
| `default` | `T` |  |
| `options?` | `RowOptions\|table` | also `{ min, max, step =, unit =, hint = }` for a slider, the values for a choice |

Returns `fun(value?: T): T`

### `button(label, fn, options?)`

A button running a function. A label can be a function, the button follows what it returns. `danger` makes the
label red, for what can't be undone.
```lua
button("Say hello", function() toast("Hello") end)
local taps = 0
button(function() return ("Tapped %d times"):format(taps) end, function() taps = taps + 1 end, { tab = "My mod" })
button("Forget my records", forget, { tab = "My mod", danger = true }) -- red, for what can't be undone
```

| Parameter | Type | |
|---|---|---|
| `label` | `string\|fun(): string` |  |
| `fn` | `fun()` |  |
| `options?` | `RowOptions\|{ danger?: boolean }` |  |

### `link(label, fn, options?)`

A label with the game's arrow button, as on its Misc page.
```lua
link("Open the docs", function() CS.UnityEngine.Application.OpenURL("https://docs.phigros.tools") end)
```

| Parameter | Type | |
|---|---|---|
| `label` | `string\|fun(): string` |  |
| `fn` | `fun()` |  |
| `options?` | `RowOptions` |  |

### `progress(fn, options?)`

A bar filled from 0 to 1, redrawn every frame: `fn` returns how far along it is and a text for its middle, or
`{ left =, center =, right = }`.
```lua
progress(function()
  local done = now() % 5 / 5
  return done, ("Downloading, %d%%"):format(math.floor(done * 100))
end, { tab = "My mod" })
progress(function() return 0.25, { left = "song.zip", right = "10 / 40 MB" } end, { tab = "My mod" })
```

| Parameter | Type | |
|---|---|---|
| `fn` | `fun(): number, (string\|table)?` |  |
| `options?` | `RowOptions` |  |

### `row(height, draw, options?)`

An empty row `height` high that `draw` fills each time the settings are built, for a preview: `area` is its
RectTransform, as wide as the tab's rows, `font` the game's.
```lua
row(190, function(area, font)
  phigrospp.ui.cover(area, "my-preview", { 40, 170 }, { 300, 150 }, "Glaciaxion.SunsetRay.0")
end, { tab = "My mod" })
```

| Parameter | Type | |
|---|---|---|
| `height` | `number` |  |
| `draw` | `fun(area: Unity, font: Unity)` |  |
| `options?` | `RowOptions` |  |

### `tab(name, shown?, draw?)`

A tab shown only while `shown` returns true. The tab "Profile" puts rows on the game's Profile page. Given `draw`,
the tab draws its page itself each time the settings are built: `view` is a RectTransform as high as the list,
centred on screen, and `font` the game's.
```lua
local debug = setting("Debug", false)
tab("Debug tools", function() return debug() end) -- the tab shows while Debug is on
button("Dump the scene", function() print(scene()) end, { tab = "Debug tools" })
setting("Show my RKS", true, { tab = "Profile" })   -- a row on the game's Profile page
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` |  |
| `shown?` | `fun(): boolean` |  |
| `draw?` | `fun(view: Unity, font: Unity)` |  |

## Timers, toasts and files

Everything below hands out plain Lua copies: mods watch the game, they never steer it. Custom charts add songs to it
([[Custom charts]]), they don't change how the game's own play.

### `scene()`

The current scene's name: "ChapterSelector", "SongSelector", "Level"...
```lua
print(scene()) --> SongSelector
if scene() == "Level" then toast("Later") end
```

Returns `string`

### `after(seconds, fn)`

Runs `fn` once in `seconds`.
```lua
after(2, function() toast("Two seconds later") end)
```

| Parameter | Type | |
|---|---|---|
| `seconds` | `number` |  |
| `fn` | `fun()` |  |

Returns `fun()` (cancel)

### `every(seconds, fn)`

Runs `fn` every `seconds`.
```lua
local stop = every(0.5, function() print(stats().combo) end)
stop() -- it doesn't run again
```

| Parameter | Type | |
|---|---|---|
| `seconds` | `number` |  |
| `fn` | `fun()` |  |

Returns `fun()` (cancel)

### `now()`

Seconds since the game started.
```lua
local start = now()
local list = records()
print(("%d records in %.3f s"):format(#list, now() - start)) --> 84 records in 0.012 s
```

Returns `number`

### `ToastOptions`

| Field | Type | |
|---|---|---|
| `seconds?` | `number` | at most 10 |
| `icon?` | `Icon` | one of `ui.icon`'s icons |
| `avatar?` | `string` | a player's avatar, the game's key of it |
| `tap?` | `fun()` | runs when tapped, as a button's function does |

### `toast(message, options?)`

A message at the bottom left of the screen, for 4 seconds unless told: three show at once, the next ones wait their
turn. Never over a song, unless `phigrospp.preview` holds it: one made meanwhile shows once it's left. One saying
what another on screen or waiting says isn't made, whatever its icon. A tap dismisses a toast, and so does the
function it returns.
```lua
toast("Saved")
toast("Saved", 8)
local dismiss = toast("Update ready", { seconds = 10, icon = "star", tap = function() end })
```

| Parameter | Type | |
|---|---|---|
| `message` | `any` |  |
| `options?` | `number\|ToastOptions` | seconds, 10 at most, a negative time is an error |

Returns `fun()` (dismiss)

### `image(path)`

A Sprite from a png or jpg next to the mod's file.
```lua
local logo = image("logo.png") -- logo.png next to init.lua
phigrospp.ui.rect(parent, "my-logo", { 40, 40 }, { 128, 128 }, { 1, 1, 1, 1 }).sprite = logo
```

| Parameter | Type | |
|---|---|---|
| `path` | `string` |  |

Returns `Sprite`

### `phigrospp.dir()`

The mod's folder: `installed/<owner>/<name>/`, `mods/<name>/`, or `mods/` for a single file.
```lua
print(phigrospp.dir()) --> /sdcard/Android/data/sh.molly.phigrosplusplus/files/phigros++/mods/hello/
local notes = phigrospp.read(phigrospp.dir() .. "notes.txt")
```

Returns `string`

### `phigrospp.read(path)`

A whole file. `bundle/<path>` reads a file of the bundle.
```lua
local text = phigrospp.read(phigrospp.root .. "/my-mod.json")
local words = phigrospp.read("bundle/words.txt") -- a file of the bundle
```

| Parameter | Type | |
|---|---|---|
| `path` | `string` |  |

Returns `string`

### `phigrospp.json.encode(object)`

A table as json, and back. Tables nest: one with a `[1]` is a list, the others are objects, and a nil value leaves
its key out. What `decode` makes keeps its empty lists, `json.list` makes one by hand. Integers come out as integers
and floats so they decode to the same float. An infinite or NaN number isn't json, don't give it.
```lua
print(phigrospp.json.encode({ plays = 3, name = "hi" })) --> {"plays":3,"name":"hi"}
print(phigrospp.json.encode({ tags = phigrospp.json.list(), best = { 0.1 } })) --> {"tags":[],"best":[0.1]}
print(phigrospp.json.decode('{"version":"0.3.0"}').version) --> 0.3.0
```

| Parameter | Type | |
|---|---|---|
| `object` | `table` |  |

Returns `string`

### `phigrospp.json.decode(json)`

| Parameter | Type | |
|---|---|---|
| `json` | `string` |  |

Returns `any`

### `phigrospp.json.list(list?)`

A list that stays one when empty: `json.encode` writes `[]` for it, where an empty table is `{}`.

| Parameter | Type | |
|---|---|---|
| `list?` | `table` |  |

Returns `table`

### `phigrospp.write(path, data)`

Writes a whole file, through a temporary one so a crash never leaves half of it.
```lua
phigrospp.write(phigrospp.root .. "/my-mod.json", phigrospp.json.encode({ plays = 3 }))
```

| Parameter | Type | |
|---|---|---|
| `path` | `string` |  |
| `data` | `string` |  |

### `phigrospp.root`

`string`

The phigros++ folder, where mods keep their files.

### `phigrospp.private()`

The app's own folder, which no other app can read.
```lua
print(phigrospp.private()) --> /data/user/0/sh.molly.phigrosplusplus/files
phigrospp.write(phigrospp.private() .. "/token", token) -- for a secret
```

Returns `string`

### `phigrospp.find(transform, path)`

A child by path, the error naming what's missing after a game update.
```lua
local canvas = phigrospp.find(go.transform, "ContentCanvas") -- an error naming what's missing if the game moved it
```

| Parameter | Type | |
|---|---|---|
| `transform` | `Unity` |  |
| `path` | `string` | "A/B" |

Returns `Transform`

## Screens

Pages over the song list are made of copies of its own parts, so they look and move like the game.
`local ui = phigrospp.ui` first.

### `ConfirmTile`

| Field | Type | |
|---|---|---|
| `icon?` | `Unity` | a Sprite |
| `label` | `string` |  |
| `colour?` | `Colour` |  |
| `tap?` | `fun()` |  |
| `on?` | `fun(): boolean` | lit while it returns true |
| `note?` | `fun(): string` |  |

### `ConfirmAbout`

| Field | Type | |
|---|---|---|
| `icon?` | `Unity` | a Sprite |
| `colour?` | `Colour` | the icon's |
| `label?` | `string` |  |
| `note?` | `string` | dimmed after the label |
| `text?` | `string` | dimmed under the label, wrapped |

### `ConfirmOptions`

| Field | Type | |
|---|---|---|
| `title` | `string` |  |
| `message?` | `string` |  |
| `yes?` | `string\|false` | false leaves only no |
| `no?` | `string\|false` | false leaves only yes |
| `danger?` | `boolean` | makes yes red |
| `grid?` | `{ cells: (string\|ConfirmTile)[], columns: integer, height: number, about: (fun(): ConfirmAbout)? }` | aligned columns, one is centered. about, asked every frame, is drawn under them where no would be (no = false) |
| `input?` | `string` | a text box's placeholder: its text is returned second |
| `value?` | `string` | the text box's text to start from |
| `lines?` | `boolean` | the keyboard's enter starts a line instead of answering yes |
| `progress?` | `fun(): number, string` | a bar from 0 to 1 and its message, redrawn |
| `done?` | `fun(yes: boolean, text: string?)` | gets the choice of a popup asked for outside of a coroutine |

### `ChooseTile`

| Field | Type | |
|---|---|---|
| `icon` | `Icon` |  |
| `label` | `string` |  |
| `colour?` | `Colour` |  |
| `value` | `any` |  |

### `PageList`

| Field | Type | |
|---|---|---|
| `count` | `integer` |  |
| `row` | `fun(row: Unity, i: integer)` | sets a SongListItem, its lock is off |
| `selected?` | `fun(row: Unity, i: integer)` | sets the middle one's songName, artist, level, levelText and locked |
| `select?` | `fun(i: integer)` | runs when it changes |

### `Page`

A page sliding over the song list.

### `Page:part(name)`

A copy of a song list part where it is: topbar, shadows, background (the list's dimming), info (record panel),
cover, selected, up, down, back, play.
```lua
local page = phigrospp.ui.page()
page:part("topbar")
local cover = page:part("cover").transform
```

| Parameter | Type | |
|---|---|---|
| `name` | `"topbar"\|"shadows"\|"background"\|"info"\|"cover"\|"selected"\|"up"\|"down"\|"back"\|"play"` |  |

Returns `GameObject`

### `Page:back()`

The back button closes the page.
```lua
local page = phigrospp.ui.page()
page:back() -- the back arrow slides it out
```

### `Page:play(fn)`

The play button runs `fn`.
```lua
local play = page:play(function() toast("Play!") end) -- the copy of the play button
play:SetActive(false)
```

| Parameter | Type | |
|---|---|---|
| `fn` | `fun()` |  |

Returns `GameObject`

### `Page:list(options)`

The song list's list.
```lua
page:list({
  count = #replays,
  row = function(row, i) row.songName.text, row.difficulty.text = replays[i].date, "" end,
  selected = function(row, i) row.songName.text = replays[i].date end,
  select = function(i) shown = replays[i] end,
})
```

| Parameter | Type | |
|---|---|---|
| `options` | `PageList` |  |

### `Page:close()`

Slides back.
```lua
page:play(function()
  page:close()
  phigrospp.play(id, "IN")
end)
```

### `View`

A screen of its own over the menus, like the rooms. The song list under it takes no touch meanwhile. Its pieces are
placed in units from its bottom left.

| Field | Type | |
|---|---|---|
| `height` | `number` | 1080 |
| `width` | `number` |  |
| `left` | `number` | where the columns start |
| `top` | `number` | the middle of the top bar |

### `View.show(screen)`

Slides a panel in, another one's out.
```lua
local view = phigrospp.ui.view("my-mod")
view.show("list")
```

| Parameter | Type | |
|---|---|---|
| `screen` | `string` |  |

### `View.hide()`

Slides it out.
```lua
view.part("all", "", function(root) view.back(root, view.hide) end)
```

### `View.shown()`

The panel showing.
```lua
print(view.shown()) --> list
```

Returns `string?`

### `View.part(name, key, draw)`

Draws a part again only when its key changed.
```lua
view.show("scores")
view.part("all", #scores, function(root) -- drawn again only when #scores changes
  view.text(root, { view.left, view.top }, 44, ("%d scores"):format(#scores))
end)
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` |  |
| `key` | `any` |  |
| `draw` | `fun(root: Unity)` |  |

### `View.text(parent, pos, size, text, colour?, alignment?, pivot?, box?)`

A text from the middle of its left side.
```lua
local title = view.text(root, { view.left, view.top }, 44, "Scores")
view.text(root, { view.width - view.left, view.top }, 30, "11.3288", ui.colours.dim, 5, { 1, 0.5 }) -- MiddleRight
view.text(row, { 300, 66 }, 34, "A very long song name", ui.colours.white, 3, nil, 400) -- cut at 400 with ...
local after = title.preferredWidth + 20 -- a UnityEngine.UI.Text
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `pos` | `Vector` |  |
| `size` | `number` |  |
| `text` | `string` |  |
| `colour?` | `Colour` |  |
| `alignment?` | `integer` | a TextAnchor, MiddleLeft when left out |
| `pivot?` | `Vector` |  |
| `box?` | `number` | a width: what goes past it is cut and ends with "..." |

Returns `Text`

### `View.icon(parent, pos, size, icon, colour?)`

One of `ui.icon`'s icons.
```lua
view.icon(root, { 60, 60 }, 48, "trophy", ui.colours.gold)
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `pos` | `Vector` |  |
| `size` | `number` |  |
| `icon` | `Icon` |  |
| `colour?` | `Colour` |  |

Returns `Image`

### `View.plate(parent, pos, size, colour, fontSize, label, ink?)`

A slanted bar with a centred text.
```lua
view.plate(row, { 300, 44 }, { 116, 34 }, ui.colours.IN, 22, "IN 15.8")
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `colour` | `Colour` |  |
| `fontSize` | `number` |  |
| `label` | `string` |  |
| `ink?` | `Colour` |  |

Returns `LeanPolygon`

### `View.action(parent, pos, width, label, fn?, lit?)`

A button, lit in a colour when given one. Without `fn` it's only a label.
```lua
view.action(root, { 1500, 120 }, 300, "Start", function() toast("Go") end, ui.colours.green)
view.action(root, { 1500, 30 }, 300, "Waiting") -- only a label
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `pos` | `Vector` |  |
| `width` | `number` |  |
| `label` | `string` |  |
| `fn?` | `fun()\|false` |  |
| `lit?` | `Colour\|false` |  |

Returns `LeanPolygon`

### `View.back(root, fn)`

The back arrow.
```lua
view.part("all", "", function(root) view.back(root, view.hide) end)
```

| Parameter | Type | |
|---|---|---|
| `root` | `Unity` |  |
| `fn` | `fun()` |  |

### `View.tappable(shape, fn)`

Makes anything a button, as `ui.tappable` does.
```lua
local box = ui.rect(parent, "my-tap", { 0, 0 }, { 200, 80 }, { 0, 0, 0, 0 })
view.tappable(box, function() toast("Tapped") end)
```

| Parameter | Type | |
|---|---|---|
| `shape` | `Unity` |  |
| `fn` | `fun()` |  |

### `View.checkbox(parent, pos, label, checked, fn)`

A checkbox ending at `pos`.
```lua
view.checkbox(root, { 1800, 120 }, "Spectators", allowed, function() allowed = not allowed end)
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `pos` | `Vector` |  |
| `label` | `string` |  |
| `checked` | `boolean` |  |
| `fn` | `fun()` |  |

Returns `fun(on: boolean)` (tick)

Returns `number` (width)

### `View.titles(root, titles, own, pick)`

The top bar's titles for screens that go together: `pick(title)` runs when another one's is tapped.
```lua
local shown = "Rooms"
view.titles(root, { "Rooms", "Friends" }, shown, function(title)
  shown = title
  draw()
end)
```

| Parameter | Type | |
|---|---|---|
| `root` | `Unity` |  |
| `titles` | `string[]` |  |
| `own` | `string` |  |
| `pick` | `fun(title: string)` |  |

### `Panel`

A screen sliding in over a canvas and its shade.

| Field | Type | |
|---|---|---|
| `transform` | `Unity` | to fill |
| `close` | `fun()` | slides it out, then `closed()` runs |

### `ui.colours`

`{ white: Colour, dim: Colour, faint: Colour, dark: Colour, gold: Colour, green: Colour, red: Colour, EZ: Colour, HD: Colour, IN: Colour, AT: Colour }`

What they're drawn in, and a level's plate.

### `ui.colour(hex)`

A `"#rrggbb"` or `"#rrggbbaa"` hex string as a colour.
```lua
image.color = ui.colour("#f5f25b")
```

| Parameter | Type | |
|---|---|---|
| `hex` | `string` |  |

Returns `Colour`

### `ui.slide(start, seconds?)`

How far a move begun at `start` (a `now()`) and lasting `seconds` went, from 0 to 1, slow at both ends: 0.35 seconds
when left out, as panels and pages slide.
```lua
local start = now()
on("update", function() box.color = { 1, 1, 1, ui.slide(start, 2) } end) -- fades in over 2 seconds
```

| Parameter | Type | |
|---|---|---|
| `start` | `number` |  |
| `seconds?` | `number` |  |

Returns `number`

### `ui.icon(name)`

A Lucide icon (lucide.dev) as a white Sprite tinted by its Image: one of the names listed, or another icon's svg.
```lua
local star = ui.icon("star")
image.sprite, image.color = star, ui.colours.gold
```

| Parameter | Type | |
|---|---|---|
| `name` | `Icon` |  |

Returns `Sprite`

### `ui.clone(button, offset, fn)`

A copy of a game button moved by an offset, running `fn` instead.
```lua
local copy = ui.clone(original, { -150, 0 }, function() toast("Mine") end)
```

| Parameter | Type | |
|---|---|---|
| `button` | `Unity` |  |
| `offset` | `Vector` |  |
| `fn` | `fun()` |  |

Returns `GameObject`

### `ui.sideButton(play, slot, sprite, fn)`

A copy of a play button left of it, showing a sprite. The copies line up in the order of their `slot`, closing up
the slots no button took (chapter 8's screen has no replays button). It fades in and out with the play button.
```lua
on("songs", function(screen)
  local bot = ui.sideButton(screen.play, 2, ui.icon("eye"), function() toast("Autoplay") end)
  bot:SetActive(false) -- a GameObject
end)
```

| Parameter | Type | |
|---|---|---|
| `play` | `Unity` |  |
| `slot` | `integer` |  |
| `sprite` | `Unity` |  |
| `fn` | `fun()` |  |

Returns `GameObject`

### `ui.barButton(icon, label, fn)`

A button like the song list's Random one, left of it in its bar: the bar has room for one.
```lua
on("scene", function(name)
  if name == "SongSelector" then ui.barButton("star", "Favourites", function() toast("Favourites") end) end
end)
```

| Parameter | Type | |
|---|---|---|
| `icon` | `Icon` |  |
| `label` | `string` |  |
| `fn` | `fun()` |  |

### `ui.resultButton(label, fn)`

A slanted button of the result screen, right of its retry one and of those already there: asked for once the
"LevelOver" scene is told. It hides with the retry button.
```lua
on("scene", function(name)
  if name == "LevelOver" then ui.resultButton("Again", function() toast("Again") end) end
end)
```

| Parameter | Type | |
|---|---|---|
| `label` | `string` |  |
| `fn` | `fun()` |  |

### `ui.switch(label, lit, fn)`

A switch like a song screen's Mirror one, after it and those already there: lit while `lit` says so, `fn` runs on
a tap. `label` is its text, or a function giving it each frame. One that would reach the buttons left of Play
starts a line under Mirror. Only a song screen has them: asked for on another one, it's an error.
```lua
local practice = setting("Practice", false)
on("songs", function() ui.switch("Practice", practice, function() practice(not practice()) end) end)
```

| Parameter | Type | |
|---|---|---|
| `label` | `string\|fun(): string` |  |
| `lit` | `fun(): boolean` |  |
| `fn` | `fun()` |  |

### `ui.shortcut(icon, fn)`

A tab left of the chapter screen's settings and of those already there, showing an icon: asked for at each
"ChapterSelector" scene.
```lua
on("scene", function(name)
  if name == "ChapterSelector" then ui.shortcut("users", open) end
end)
```

| Parameter | Type | |
|---|---|---|
| `icon` | `Icon` |  |
| `fn` | `fun()` |  |

### `ui.page()`

Slides the song list out to the left and an empty page in.
```lua
local page = ui.page()
page:part("topbar")
page:part("background")
page:back()
```

Returns `Page`

### `ui.confirm(options)`

The game's popup. From a button's function or a coroutine, it waits for the game's loading screen and a popup with a
`progress` to go, then for the choice, and returns true for yes. From anywhere else (`on("update")`, a socket's
message...), it waits for a menu without a popup, one after the other, and gives the choice to `done`. The song list is
off under it.
```lua
if ui.confirm({ title = "Delete replay", message = "...", yes = "Delete", danger = true }) then end
on("room", function(room)
  if not room then ui.confirm({ title = "You left the room", yes = "OK", no = false }) end
end)
ui.confirm({ title = "Join?", done = function(yes) if yes then print("joining") end end })
```

| Parameter | Type | |
|---|---|---|
| `options` | `ConfirmOptions` |  |

Returns `boolean` (yes)

Returns `string?` (text)

### `ui.close(...)`

Closes the open popup, its confirm returning what's given.
```lua
button("Ask", function()
  after(5, function() ui.close(false) end) -- no answer in 5 seconds is a no
  if ui.confirm({ title = "Still there?" }) then toast("Yes") end
end)
```

| Parameter | Type | |
|---|---|---|
| `...` | `any` |  |

### `ui.choose(title, choices, done?)`

A popup of tiles to pick one of, called like confirm: returns the value of the one tapped, nothing when the player
backs out. Outside of a coroutine, `done` gets it.
```lua
local value = ui.choose("ggmolly#0042", { { icon = "eye", label = "Watch", colour = ui.colours.green, value = "watch" } })
```

| Parameter | Type | |
|---|---|---|
| `title` | `string` |  |
| `choices` | `ChooseTile[]` |  |
| `done?` | `fun(value: any)` |  |

Returns `any`

### `ui.bar(parent, name, pos, size, colour)`

A bar slanted like the game's, from its top left corner.
```lua
local bar = ui.bar(parent, "my-bar", { 0, 96 }, { 600, 96 }, ui.colours.faint)
view.text(bar.transform, { 40, 48 }, 34, "In the bar")
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `colour` | `Colour` |  |

Returns `LeanPolygon`

### `ui.cover(parent, name, pos, size, id, level?)`

A song's illustration cut to fill such a bar, what's put in it is cut to its shape too. It's the level's own when
the level has one. A few songs have one per
level: given a level, it's that level's.
```lua
ui.cover(row, "my-cover", { 0, 96 }, { 170, 96 }, "Glaciaxion.SunsetRay.0", "IN")
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `id` | `string` | the song's id, a custom song's too |
| `level?` | `Difficulty` |  |

Returns `LeanPolygon`

### `ui.panel(canvas, name, closed?, shade?)`

A screen sliding in over a canvas and its shade.
```lua
local canvas = ui.screen("my-mod", 50)
local panel = ui.panel(canvas, "my-panel", function() print("gone") end)
ui.rect(panel.transform, "my-box", { 100, 100 }, { 400, 300 }, ui.colours.dark)
after(3, panel.close)
```

| Parameter | Type | |
|---|---|---|
| `canvas` | `Unity` |  |
| `name` | `string` |  |
| `closed?` | `function` |  |
| `shade?` | `number` | how dark it is (0.85), for a screen whose texts go over what's under |

Returns `Panel`

### `ui.place(parent, name, kind, pos, size, pivot?)`

A component on a new object under `parent`, placed from its bottom left corner: what `ui.rect` and `ui.text` make
theirs with.
```lua
local raw = ui.place(parent, "my-picture", CS.UnityEngine.UI.RawImage, { 0, 0 }, { 400, 400 })
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `kind` | `Unity` | a component's class |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `pivot?` | `Vector` | `{ 0, 0.5 }` when left out |

Returns `Unity` (component)

### `ui.rect(parent, name, pos, size, colour, pivot?)`

A plain Image in a colour, placed like `ui.place`.
```lua
local box = ui.rect(parent, "my-box", { 100, 100 }, { 400, 300 }, ui.colours.dark)
box.sprite = image("logo.png")
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `colour` | `Colour` |  |
| `pivot?` | `Vector` |  |

Returns `Image` (image)

### `ui.group(parent, name)`

An empty object at its parent's bottom left, to hold others: destroying it takes them all.
```lua
local row = ui.group(parent, "my-row")
ui.rect(row, "my-dot", { 20, 20 }, { 10, 10 }, ui.colours.red)
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |

Returns `RectTransform` (group)

### `ui.tappable(shape, fn)`

Makes a graphic (`ui.rect`, `ui.text`...) a button running `fn` when tapped.
```lua
ui.tappable(ui.rect(parent, "my-tap", { 0, 0 }, { 200, 80 }, { 0, 0, 0, 0 }), function() toast("Tapped") end)
```

| Parameter | Type | |
|---|---|---|
| `shape` | `Unity` |  |
| `fn` | `fun()` |  |

### `ui.text(parent, name, font, pos, size, fontSize, alignment, pivot?)`

A Text in white, placed like `ui.place`, its text overflowing its box. `alignment` is a TextAnchor.
```lua
local label = ui.text(parent, "my-label", font, { 40, 40 }, { 0, 0 }, 32, 3) -- MiddleLeft
label.text = "Hello"
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `font` | `Unity` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `fontSize` | `number` |  |
| `alignment` | `integer` |  |
| `pivot?` | `Vector` |  |

Returns `Text` (text)

### `ui.scoreFont()`

The font of the score, in a song.
```lua
on("song", function() ui.text(canvas, "my-label", ui.scoreFont(), { 40, 40 }, { 0, 0 }, 32, 3).text = "Hi" end)
```

Returns `Unity` (font)

### `ui.screen(name, order)`

A canvas over everything in any scene, 1080 units high like the game's menus and `width` wide, whose buttons take
taps.
```lua
local canvas, width = ui.screen("my-mod", 50)
print(width) --> 1617.98 on a 3200x2136 screen
ui.rect(canvas, "my-corner", { width - 120, 1080 - 120 }, { 100, 100 }, ui.colours.red)
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` |  |
| `order` | `integer` |  |

Returns `RectTransform` (canvas)

Returns `number` (width)

### `ui.overlay(name, order)`

A canvas over everything in screen pixels, with no scaling and taking no taps: what's drawn over a song.
```lua
local canvas = ui.overlay("my-hud", 32000).transform
ui.text(canvas, "my-label", ui.scoreFont(), { 40, 40 }, { 0, 0 }, 32, 3).text = "Hi"
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` |  |
| `order` | `integer` | canvases of a higher order are drawn over |

Returns `GameObject`

### `ui.dialog`

`GameObject?`

The dialog shown (`ui.confirm`, `ui.choose`), dead or nil when none is: what reads touches itself leaves them alone
while it's open.
```lua
if not il2cpp.alive(ui.dialog) then react(touches()) end
```

### `ui.paging()`

Whether a page (`ui.page`) is over the song list.
```lua
print(ui.paging()) --> false
```

Returns `boolean`

### `ui.danger`

`Colour`

The red of buttons that delete.

### `ui.view(name)`

A screen of its own over the menus.
```lua
local view = ui.view("my-mod")
button("Open", function()
  view.show("main")
  view.part("all", "", function(root)
    view.back(root, view.hide)
    view.text(root, { view.left, view.top }, 44, "My mod")
  end)
end)
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` |  |

Returns `View`

### `ui.touch(shape, on)`

Fingers on a shape of a canvas `ui.screen` made, every one of them: `began` runs as one lands on the shape, then
`moved` and `ended` (lifted or cancelled) follow that finger wherever it goes. `x` and `y` are in the shape's units from
its bottom left. A finger goes to the shape made last under it, never to one hidden or under a popup or a toast. The
functions run like a button's, so they can wait for a popup.
```lua
local area = ui.rect(canvas, "my-pad", { 100, 100 }, { 600, 400 }, ui.colours.faint)
ui.touch(area, {
  began = function(x, y, finger) print("down", x, y) end,
  moved = function(x, y) dot.transform.anchoredPosition = { x, y } end,
  ended = function(x, y) print("up", x, y) end,
})
```

| Parameter | Type | |
|---|---|---|
| `shape` | `Unity` |  |
| `on` | `{ began?: fun(x: number, y: number, finger: integer), moved?: fun(x: number, y: number, finger: integer), ended?: fun(x: number, y: number, finger: integer) }` |  |

### `ui.ask(hint, value)`

The system's keyboard holding `value`, from a button's function or a coroutine: waits and returns what was typed, a
number when `value` is one (its keyboard has the digits), nil when the player backs out or types no number.
```lua
button("Rename", function()
  local name = ui.ask("Name", "Untitled")
  local bpm = ui.ask("BPM", 120)
  if name and bpm then print(name, bpm) end --> Song	174
end)
```

| Parameter | Type | |
|---|---|---|
| `hint` | `string` | shown while it's empty |
| `value` | `string\|number` |  |

Returns `string\|number?`

### `ui.toasted(x, y)`

Whether a point of the screen (pixels) is on a toast, for what reads the touches itself.
```lua
for _, touch in ipairs(touches()) do
  if not ui.toasted(touch.x, touch.y) then press(touch) end
end
```

| Parameter | Type | |
|---|---|---|
| `x` | `number` |  |
| `y` | `number` |  |

Returns `boolean`

### `ui.avatar(parent, name, pos, size, key)`

A player's avatar in a square, from the game's key of it.
```lua
ui.avatar(row, "my-avatar", { 40, 48 }, 64, appearance().avatar)
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `number` |  |
| `key` | `string` |  |

Returns `Image`

### `ui.list(parent, name, pos, size, width?)`

A list scrolling like the game's: bars `width` wide go in `list.rows` at `{ -y * slope, -y }`,
`list.content.sizeDelta`'s y is their height. Without a width it's upright: what's put in rows scrolls straight
up and down, with a thin bar on its right.
```lua
local list = ui.list(root, "my-list", { 200, 30 }, { 1200, 900 }, 1000)
local slope = CS.SettingItemsManager.InverseSlope
for i, name in ipairs(names) do
  local y = (i - 1) * 108
  view.plate(list.rows, { -y * slope, -y }, { list.width, 96 }, ui.colours.faint, 34, name)
end
list.content.sizeDelta = { 0, #names * 108 }
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `width?` | `number` |  |

Returns `{ transform: Unity, content: Unity, rows: Unity, width: number? }`

### `ui.video(parent, name, pos, size, url, poster?, pivot?)`

A RawImage looping a video of a url or a file without sound, showing `poster` (a Texture) until it plays.
```lua
ui.video(parent, "my-clip", { 0, 0 }, { 640, 360 }, "https://phigros.tools/catalog/clip.mp4")
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `Vector` |  |
| `url` | `string` |  |
| `poster?` | `Unity` |  |
| `pivot?` | `Vector` |  |

Returns `RawImage`

### `ui.fit(rawImage, texture)`

Shows a texture, the image shrinking to its shape.
```lua
local shown = ui.place(parent, "my-picture", CS.UnityEngine.UI.RawImage, { 0, 0 }, { 400, 400 })
ui.fit(shown, phigrospp.texture(phigrospp.read(phigrospp.dir() .. "art.png")))
```

| Parameter | Type | |
|---|---|---|
| `rawImage` | `Unity` |  |
| `texture` | `Unity` |  |

### `ui.spinner(parent, name, pos, size, colour?)`

A loading circle turning around its middle at `pos` until it's destroyed, white unless given a colour.
```lua
local spinner = ui.spinner(parent, "my-spinner", { 600, 40 }, 48)
phigrospp.fetch("GET", url, nil, function() UE.Object.Destroy(spinner.gameObject) end)
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `pos` | `Vector` |  |
| `size` | `number` |  |
| `colour?` | `Colour` |  |

Returns `Image`

### `ui.checkbox(parent, name, font, pos, size, label, checked, fn)`

A checkbox ending at `pos`, its box before its label, both `size` high: `fn` runs when either is tapped. Returns
what ticks it or not, and how wide it is.
```lua
local tick
tick = ui.checkbox(parent, "my-check", font, { 600, 40 }, 32, "Mirror", mirrored, function()
  mirrored = not mirrored
  tick(mirrored)
end)
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `name` | `string` |  |
| `font` | `Unity` |  |
| `pos` | `Vector` |  |
| `size` | `number` |  |
| `label` | `string` |  |
| `checked` | `boolean` |  |
| `fn` | `fun()` |  |

Returns `fun(on: boolean)` (tick)

Returns `number` (width)

## The device

### `phigrospp.texture(bytes)`

A Texture2D of a png's or jpg's bytes.
```lua
local texture = phigrospp.texture(phigrospp.read(phigrospp.dir() .. "art.png"))
print(texture.width, texture.height) --> 1024	512
```

| Parameter | Type | |
|---|---|---|
| `bytes` | `string` |  |

Returns `Texture2D`

### `phigrospp.asset(object)`

Keeps a texture or sprite made by a mod until the next reload: Unity destroys those nothing uses when scenes change.
Returns it.
```lua
local sprite = phigrospp.asset(CS.UnityEngine.Sprite.Create(texture, { 0, 0, 64, 64 }, { 0.5, 0.5 }))
```

| Parameter | Type | |
|---|---|---|
| `object` | `Unity` |  |

Returns `Unity`

### `phigrospp.sprite(n, shape, border?)`

A white `n` by `n` sprite drawn from `shape(x, y)`, the distance in pixels from a pixel to the shape's edge (negative
inside), its centre at 0, 0. The Image showing it tints it. Given a `border`, that many pixels of each side keep
their size when it's drawn sliced (an Image's type Sliced, a SpriteRenderer's drawMode 1).
```lua
local disc = phigrospp.sprite(64, function(x, y) return math.sqrt(x * x + y * y) - 30 end)
ui.rect(parent, "my-dot", { 0, 0 }, { 64, 64 }, ui.colours.gold).sprite = disc
```

| Parameter | Type | |
|---|---|---|
| `n` | `integer` |  |
| `shape` | `fun(x: number, y: number): number` |  |
| `border?` | `integer` |  |

Returns `Sprite`

### `phigrospp.click(button, fn)`

Runs `fn` when a Button of the game's UI is tapped, as `ui.tappable` does for a graphic: in a coroutine, so it can
wait for a dialog, and not again while it waits.
```lua
local bar = CS.UnityEngine.Object.FindObjectOfType(CS.PlayerBarControl)
phigrospp.click(bar:GetComponent(CS.UnityEngine.UI.Button), function() toast("Hi") end)
```

| Parameter | Type | |
|---|---|---|
| `button` | `Unity` |  |
| `fn` | `fun()` |  |

### `phigrospp.share(text)`

Android's share sheet for a text, the clipboard on iOS.
```lua
button("Share my RKS", function() phigrospp.share(("My RKS is %.2f"):format(rks())) end)
```

| Parameter | Type | |
|---|---|---|
| `text` | `string` |  |

### `phigrospp.pick(...)`

Android's file picker for mime types, from a button's function or a coroutine: waits and returns the file's bytes
(32 MB at most) and name, nothing when the player backs out, nil and why when it can't be read.
```lua
button("Import a skin", function()
  local data, name = phigrospp.pick("application/zip", "application/octet-stream")
  if not data then return toast(name or "Nothing picked") end -- name is why it couldn't be read
  print(name, #data) --> skin.zip	2306842
end)
```

| Parameter | Type | |
|---|---|---|
| `...` | `string` | mime types |

Returns `string?` (data)

Returns `string` (name)

### `phigrospp.feature(name)`

Whether the device has an Android hardware feature, false on iOS.
```lua
print(phigrospp.feature("android.hardware.telephony")) --> false on a tablet
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` | "android.hardware.telephony" |

Returns `boolean`

### `phigrospp.presence(status)`

Shows a status on the player's Discord profile, through the Discord app of the device (on iOS through their account,
once linked with `phigrospp.discordAccount`), nil clears
it. Discord takes 5 every 20 seconds: the built-in Discord status (`mods/presence.lua`) already sends one, so a mod
only calls this to show something else. Times are Unix seconds: from `start` it counts up, to `ends` down. `name`
is what the player plays, "Phigros++" when not given. Up to 2 `buttons` link to pages (others see them, the player
doesn't), a `party` shows "(size of max)", and with `join` a Join that opens
`https://phigros.tools/_discord/join?secret=<join>` on Android (the room's page when it's a room's id).
```lua
phigrospp.presence({ details = "Glaciaxion", state = "IN Lv.12", start = os.time() })
phigrospp.presence({ details = "Editing a chart", image = "https://example.com/cover.png", imageText = "My chart" })
phigrospp.presence({ details = "In a room", party = { id = "abc", size = 3, max = 8, join = "abc" },
  buttons = { { label = "Watch the room", url = "https://phigros.tools/rooms/abc" } } })
phigrospp.presence(nil)
```

| Parameter | Type | |
|---|---|---|
| `status` | `{ name?: string, details?: string, state?: string, start?: integer, ends?: integer, image?: string, imageText?: string, icon?: string, iconText?: string, buttons?: { label: string, url: string }[], party?: { id: string, size: integer, max: integer, join?: string } }?` |  |

### `phigrospp.presenceAvailable`

`boolean`

Whether `phigrospp.presence` shows anything: false on Android without the Discord app, and in an app patched without
Discord's SDK (by an older installer, or an older Phigros++ on iOS).

### `phigrospp.discordAccount`

`(fun(link?: boolean): boolean?)?`

On iOS, where Discord shows the status only through the player's account: whether it's linked, or with true asks
the player in the Discord app to link it, with false unlinks it. The built-in Discord status has its button. nil on
Android, which needs no account, and without Discord's SDK.
```lua
if phigrospp.discordAccount and not phigrospp.discordAccount() then phigrospp.discordAccount(true) end
```

### `phigrospp.frameRate(hz?)`

Asks Android to keep the screen at this rate when idle, none for the fastest.
```lua
phigrospp.frameRate(120)
phigrospp.frameRate() -- the fastest the screen goes
```

| Parameter | Type | |
|---|---|---|
| `hz?` | `number` |  |

### `phigrospp.refreshRate()`

The screen's rate now (Hz).
```lua
print(phigrospp.refreshRate()) --> 60.000003814697
```

Returns `number`

### `phigrospp.thermal()`

Android's thermal status, 0 (none) to 6.
```lua
if phigrospp.thermal() >= 3 then toast("The device is hot") end
```

Returns `integer`

### `phigrospp.targetFrameRate()`

The frame rate Unity aims for. On iOS, where `Application.targetFrameRate` can't be read, it's the screen's top
refresh rate (`phigrospp.refreshRate`), what the game's asked rate is capped at there.
```lua
print(phigrospp.targetFrameRate()) --> 240
```

Returns `number`

### `phigrospp.system()`

The system and its version, "Android 14" or "iOS 17.5".
```lua
print(phigrospp.system()) --> Android 15
```

Returns `string`

### `phigrospp.platform`

`"android"|"ios"`

### `phigrospp.busy()`

Seconds Phigros++ ran on the game's thread since it started.
```lua
print(("%.1f s"):format(phigrospp.busy())) --> 147.7 s
```

Returns `number`

### `phigrospp.spent`

`table<string, number>`

Seconds each mod's handlers and hooks took since load, by mod name.

### `phigrospp.hold(on, seconds, fn)`

Runs `fn` once a finger stayed `seconds` where `on` says a point of the screen (pixels) is.
```lua
-- holding the pause button for half a second restarts the song
phigrospp.hold(function(x, y) return playing() and phigrospp.pauseButton(x, y) end, 0.5, phigrospp.restart)
```

| Parameter | Type | |
|---|---|---|
| `on` | `fun(x: number, y: number): boolean` |  |
| `seconds` | `number` |  |
| `fn` | `fun()` |  |

## Network

### `phigrospp.fetch(method, url, body?, done?, timeout?)`

An HTTP request, `timeout` in seconds (30, 0 for none, for big files). `status` is 0 when the server couldn't be
reached or the answer was cut. Without `done`, in a coroutine (a button's function, `ui.confirm`'s caller...), it
waits and returns `status, body` instead.
```lua
phigrospp.fetch("GET", "https://phigros.tools/api/releases", nil, function(status, body)
  if status ~= 200 then return toast("Offline") end
  print(phigrospp.json.decode(body).version) --> 0.3.0-beta.17
end)
button("Check", function()
  local status, body = phigrospp.fetch("GET", "https://phigros.tools/api/releases")
  toast(status == 200 and phigrospp.json.decode(body).version or "Offline")
end)
```

| Parameter | Type | |
|---|---|---|
| `method` | `string` |  |
| `url` | `string` |  |
| `body?` | `string` |  |
| `done?` | `fun(status: integer, body: string)` |  |
| `timeout?` | `number` |  |

Returns `UnityWebRequest\|integer, string?`: the request, `:Abort()` cancels it. without `done`, status and body

### `phigrospp.request(method, path, body?, done?)`

`phigrospp.fetch` to a path of phigros.tools, which waits the same without `done`.
```lua
phigrospp.request("GET", "/api/rooms", nil, function(status, body)
  if status == 200 then print(#phigrospp.json.decode(body)) end
end)
```

| Parameter | Type | |
|---|---|---|
| `method` | `string` |  |
| `path` | `string` |  |
| `body?` | `string` |  |
| `done?` | `fun(status: integer, body: string)` |  |

Returns `UnityWebRequest\|integer, string?`

### `phigrospp.signed(method, path, body?, done?)`

`phigrospp.request` signed as the player, so phigros.tools knows who asks. Signed requests go one at a time, in order,
and wait the same without `done`.
```lua
phigrospp.signed("PUT", "/api/fancharts/" .. hash, text, function(status) print(status) end)
```

| Parameter | Type | |
|---|---|---|
| `method` | `string` |  |
| `path` | `string` |  |
| `body?` | `string` |  |
| `done?` | `fun(status: integer, body: string)` |  |

Returns `integer?, string?`

### `phigrospp.wait(start)`

Waits in a coroutine for what `start` gives its callback `back`, and returns it: any callback API, waited on.
```lua
button("Later", function()
  phigrospp.wait(function(back) after(2, back) end)
  toast("Two seconds later")
end)
```

| Parameter | Type | |
|---|---|---|
| `start` | `fun(back: fun(...))` |  |

Returns `any ...`

### `SocketHandlers`

| Field | Type | |
|---|---|---|
| `open?` | `fun()` |  |
| `message?` | `fun(data: string, binary: boolean)` | a whole message, text unless binary |
| `close?` | `fun()` | it ended or never opened |

### `phigrospp.socket(url, handlers)`

A WebSocket carrying texts, and bytes as binary messages.
```lua
local socket
socket = phigrospp.socket("wss://example.com/live", {
  open = function() socket.send("hello") end,
  message = function(data, binary) print(binary and #data .. " bytes" or data) end,
  close = function() print("closed") end,
})
socket.send(phigrospp.read(phigrospp.dir() .. "cover.png"), true) -- binary
```

| Parameter | Type | |
|---|---|---|
| `url` | `string` |  |
| `handlers` | `SocketHandlers` |  |

Returns `{ send: fun(data: string, binary?: boolean), close: fun() }`

### `phigrospp.channel(path, domain, heard, closed, kept?)`

A socket of phigros.tools signed in with the player's key (`domain` goes before what's signed): `heard[t](message)`
runs for each json object by its `t`, "welcome" first, `heard.part(data)` for a binary message, `closed()` once it
dropped. `send` takes a table, or a string sent as it is (bytes with `binary`). What's sent before the welcome waits
for it, across drops too, and goes right before what `heard.welcome` sends. `ready()` says whether it went. `open()`
makes a dropped channel again, `close()` ends it and forgets what waited. `path` may be a whole `ws://` or `wss://`
url instead.

A `kept` channel follows the profile: it's made once there's one, again a while after it dropped (a second, twice as
long each time up to a minute), and closed when the profile changes, `closed(true)` then. `close()` ends it until
`open()` or another profile.
```lua
local channel = phigrospp.channel("/api/room", "phigros.tools rooms v1\0", {
  welcome = function(message) print(message.t) end, --> welcome
}, function() print("gone") end)
channel.send({ t = "join", room = "ABCD" }) -- goes once the server said welcome
```

| Parameter | Type | |
|---|---|---|
| `path` | `string` | "/api/room" |
| `domain` | `string` |  |
| `heard` | `table<string, fun(message: table\|string)>` |  |
| `closed` | `fun(moved: boolean?)` | moved: a kept channel closed for another profile |
| `kept?` | `boolean` |  |

Returns `{ send: fun(message: table\|string, binary?: boolean), ready: fun(): boolean, close: fun(), open: fun() }`

## Replays

### `phigrospp.replay.list(id, difficulty)`

The replays of a chart on the device, in no particular order: each one's file and header (score, date...).
```lua
for _, replay in ipairs(phigrospp.replay.list("Glaciaxion.SunsetRay.0", "IN")) do
  print(replay.path, replay.header.score)
end
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `difficulty` | `Difficulty` |  |

Returns `{ path: string, header: table }[]`

### `phigrospp.replay.bests(list)`

Of a chart's replays, the best for each set of modifiers they rank with (`phigrospp.modifiers.ranked`), by its
bits. Those ranking without any aren't in it.
```lua
local best = phigrospp.replay.bests(phigrospp.replay.list(id, "IN"))
print(best[16] and best[16].header.score) -- the best with Hard Rock
```

| Parameter | Type | |
|---|---|---|
| `list` | `table` |  |

Returns `table`

### `phigrospp.replay.action(icon, fn)`

A button of the replays' page (the clock next to the song list's Play), left of its bin, shown for the player's
own replays: the function gets the chosen one's header, then its `path` on the device and its `sha`, the sha256
phigros.tools has it under when it was downloaded from there.
```lua
phigrospp.replay.action("send", function(header)
  toast(("%s %s: %07d"):format(header.id, header.difficulty, header.score))
end)
```

| Parameter | Type | |
|---|---|---|
| `icon` | `Icon` |  |
| `fn` | `fun(header: table, entry: { path: string, sha?: string })` |  |

### `phigrospp.replay.chunk(from)`

The frames of the song being played after the first `from`, as a replay of their own with their pauses, and how many
there are now (nil, from when none is new): a play streams with it, Rooms sends one twice a second.
```lua
local sent = 0
every(0.5, function()
  local chunk, count = phigrospp.replay.chunk(sent)
  if chunk then send(chunk) sent = count end
end)
```

| Parameter | Type | |
|---|---|---|
| `from` | `integer` |  |

Returns `string?` (chunk)

Returns `integer` (count)

### `phigrospp.replay.follow(tag?)`

Plays another player's stream in game as it comes, nil stops.
```lua
phigrospp.replay.follow("ggmolly#4141")
on("leave", function() phigrospp.replay.follow(nil) end)
```

| Parameter | Type | |
|---|---|---|
| `tag?` | `string` | "name#0042" |

### `phigrospp.replay.feed(data?)`

Gives what `follow` plays each `chunk()`: the first starts its chart, `feed()` with nothing says the stream is over.
```lua
phigrospp.replay.follow("ggmolly#4141")
socket = phigrospp.socket(url, {
  message = function(text) phigrospp.replay.feed(phigrospp.unbase64(text)) end,
  close = function() phigrospp.replay.feed() end, -- the stream is over
})
```

| Parameter | Type | |
|---|---|---|
| `data?` | `string` |  |

### `phigrospp.replay.button(icon, fn)`

One more button in the replay player's row, with one of `ui.icon`'s icons, running the function when tapped.
```lua
phigrospp.replay.button("skip-back", function()
  phigrospp.jump(math.max(0, phigrospp.replay.state().frames[phigrospp.replay.state().cursor].t - 5))
end)
```

| Parameter | Type | |
|---|---|---|
| `icon` | `Icon` |  |
| `fn` | `fun()` |  |

### `phigrospp.replay.marks()`

The goods, bads and misses of the replay being watched, in order, `t` in seconds into the chart.
```lua
for _, mark in ipairs(phigrospp.replay.marks()) do
  print(mark.t, mark.judgement) --> 42.5	miss
end
```

Returns `{ t: number, judgement: Judgement }[]`

### `phigrospp.replay.state()`

The replay being watched, nil when none is: `frames` (each one's `t` is its song time), `cursor` the frame it's at
(0 before the first), `path` its file (nil for a stream), `stream` the player followed (`replay.follow`), `paused`
and `speed`.
```lua
local state = phigrospp.replay.state()
if state then print(state.frames[state.cursor].t) end --> 61.25
```

Returns `{ frames: { t: number }[], cursor: integer, path: string?, stream: string?, paused: boolean, speed: number }?`

### `phigrospp.replay.takeover()`

Stops watching: the song starts again for the player to play.
```lua
phigrospp.replay.button("play", phigrospp.replay.takeover) -- play on from where the replay is
```

## Playing

### `SongScreen`

A screen to pick a song on: the song list, or chapter 8's own.

| Field | Type | |
|---|---|---|
| `play` | `Unity` | its Play button |
| `locked` | `fun(): boolean` | whether the song picked is locked, which Play can't start |

### `Chart`

A song's chart as it starts.

| Field | Type | |
|---|---|---|
| `id` | `string` |  |
| `name` | `string` |  |
| `difficulty` | `Difficulty` |  |
| `level` | `string` | "15" |
| `composer` | `string` |  |
| `charter` | `string` |  |
| `illustrator` | `string` |  |
| `mirror` | `boolean` |  |
| `notes` | `integer` |  |

### `Hit`

A judged note.

| Field | Type | |
|---|---|---|
| `judgement` | `Judgement` |  |
| `offset` | `number?` | in ms, nil for a miss |
| `combo` | `integer` |  |
| `note` | `"tap"\|"drag"\|"hold"\|"flick"` |  |
| `t` | `number` | the note's time in the chart, in seconds |
| `score` | `integer` | the play's score with this hit |
| `x` | `number?` | screen pixels, nil while a replay is sought |
| `y` | `number?` |  |
| `id` | `integer` | the note, the same in every play of the chart: its `ChartNote.noteCode` |

### `Stats`

The play so far.

| Field | Type | |
|---|---|---|
| `score` | `integer` |  |
| `accuracy` | `number` | over the notes judged so far |
| `combo` | `integer` |  |
| `maxcombo` | `integer` |  |
| `fc` | `boolean` |  |
| `ap` | `boolean` |  |
| `perfect` | `integer` |  |
| `good` | `integer` |  |
| `bad` | `integer` |  |
| `miss` | `integer` |  |
| `early` | `integer` |  |
| `late` | `integer` |  |

### `Touch`

| Field | Type | |
|---|---|---|
| `id` | `integer` |  |
| `phase` | `integer` |  |
| `x` | `number` | screen pixels |
| `y` | `number` |  |

### `playing()`

The chart being played, or nil.
```lua
local chart = playing()
if chart then print(chart.name, chart.difficulty, chart.level) end --> Glaciaxion	IN	12
```

Returns `Chart?`

### `stats()`

The play so far, nil outside of a song.
```lua
on("hit", function()
  local s = stats()
  print(s.combo, s.score, ("%.2f"):format(s.accuracy)) --> 412	874120	99.31
end)
```

Returns `Stats?`

### `touches()`

This frame's fingers, replayed ones while watching (none while paused).
```lua
on("update", function()
  for _, touch in ipairs(touches()) do print(touch.id, touch.x, touch.y) end --> 0	1520	860
end)
```

Returns `Touch[]`

### `replaying()`

True while a replay plays, from its `on("song")` (its Preparing screen) on.
```lua
on("hit", function(hit)
  if replaying() then return end -- only the player's own plays
  count(hit)
end)
```

Returns `boolean`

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

| Parameter | Type | |
|---|---|---|
| `t` | `number` |  |
| `to?` | `number` |  |
| `from?` | `number` |  |

### `phigrospp.restart()`

Puts the song being played back at its start in place, every note unjudged and nothing scored, the music waiting
like a fresh start. In Challenge Mode the run starts again from its first song instead, and once chapter 9's story
froze the score or hid the combo the level loads again (`leave` then `song`, no `restart`). Returns whether it could:
not while `phigrospp.pausing()` is false, once the song reached its end (its result screen is coming) nor in the
chapter 9 secret challenge, which the game never retries.
```lua
button("Restart", phigrospp.restart)
on("restart", function() print("again") end)
```

Returns `boolean`

### `phigrospp.pausing(allowed?)`

Given false, the song being played can't be paused from its button nor started again until it's left, for a play
others wait on. Returns whether it can.
```lua
on("song", function() phigrospp.pausing(false) end)
print(phigrospp.pausing()) --> false
```

| Parameter | Type | |
|---|---|---|
| `allowed?` | `boolean` |  |

Returns `boolean`

### `phigrospp.speed(x?)`

How fast the song being played runs until it's left: its music, whose pitch follows, and its notes. Returns it.
```lua
phigrospp.speed(0.75)
print(phigrospp.speed()) --> 0.75
```

| Parameter | Type | |
|---|---|---|
| `x?` | `number` |  |

Returns `number`

### `phigrospp.rechart(json, index?, extras?, folder?)`

Gives the song being played another chart: the official json text (formatVersion 3, what `phigrospp.phc` returns),
or with `index` only that line's json, at that index (from 0). The notes from the song's time on come back unjudged.
The play no longer counts (`phigrospp.counts(false)`). Lines are made or removed to match, any number of them.
Given a `folder`, a whole chart takes `extras` (what `phigrospp.phc` returns second, nil for none) in place of the
extras it had, their files read from that folder.
```lua
phigrospp.rechart(phigrospp.phc(phigrospp.read(phigrospp.dir() .. "IN.phc")))
phigrospp.rechart('{"bpm":120,"notesAbove":[],...}', 2)
local json, extras = phigrospp.phc(phigrospp.read(phigrospp.dir() .. "IN.phc"))
phigrospp.rechart(json, nil, extras, phigrospp.dir())
```

| Parameter | Type | |
|---|---|---|
| `json` | `string` |  |
| `index?` | `integer` |  |
| `extras?` | `string` |  |
| `folder?` | `string` |  |

### `phigrospp.offset(seconds)`

Changes the offset of the chart being played, the seconds of music before its time 0, heard at once: the music goes
on and the notes move against it.
```lua
phigrospp.offset(0.415)
```

| Parameter | Type | |
|---|---|---|
| `seconds` | `number` |  |

### `phigrospp.preview(t?, rate?, silent?)`

Holds the song being played at `t` seconds for an editor: paused without the pause menu, touches not judged, the
notes from `t` on shown with the holds running then, and no end. Given a rate, time runs from `t` at that speed and
every note is hit Perfect as it comes, with the music unless `silent`, until the music's end where it stands again.
`preview(false)` plays it for real from there, after the game's usual wait, the score fresh. The play no longer
counts. `preview()` is `phigrospp.time()`.
```lua
phigrospp.preview(30)          -- stands at 0:30
phigrospp.preview(30, 0.5)     -- runs from 0:30 at half speed
phigrospp.preview(30, 1, true) -- runs without the music
local t, length, running = phigrospp.preview()
phigrospp.preview(false)       -- a test play from there
```

| Parameter | Type | |
|---|---|---|
| `t?` | `number\|false` |  |
| `rate?` | `number` |  |
| `silent?` | `boolean` |  |

Returns `number?, number?, boolean?`

### `phigrospp.time()`

The time of the song being played and its length, in seconds, and whether time runs (not paused, or a running
preview). Nothing outside of a song.
```lua
every(1, function()
  local t, length = phigrospp.time()
  if t then print(("%d%%"):format(t / length * 100)) end
end)
```

Returns `number?, number?, boolean?`

### `phigrospp.viewport(rect?)`

Draws the song being played in a part of the screen, `{ x, y, width, height }` from 0 to 1 from its bottom left, score,
pause button and the chart's shader effects included, the rest of the screen left to the mod. Without one it takes the
whole screen again, as it does once the song is left or the mods reload.
```lua
phigrospp.viewport({ 0, 0.29, 0.62, 0.62 }) -- the top left, as the chart editor shows it
phigrospp.viewport()
```

| Parameter | Type | |
|---|---|---|
| `rect?` | `number[]` |  |

### `phigrospp.zoom(z?)`

Draws the lines, notes and hits of the song being played `z` times smaller around the screen's middle, the score,
pause button, background and touches as they are. Without one, or with 1, they're drawn as the game does again, as
they are in the next song. A replay of a wider screen than the device's is watched zoomed out until it fits.
```lua
phigrospp.zoom(1.5)
phigrospp.zoom()
```

| Parameter | Type | |
|---|---|---|
| `z?` | `number` |  |

### `phigrospp.drawn(x, y)`

Where a point of the screen, as touches give it, shows on the stage once `phigrospp.zoom` drew it smaller: itself
otherwise.
```lua
local x, y = phigrospp.drawn(touch.x, touch.y)
```

| Parameter | Type | |
|---|---|---|
| `x` | `number` |  |
| `y` | `number` |  |

Returns `number` (x)

Returns `number` (y)

### `phigrospp.leave(scene?)`

Leaves the song being played for its song list, or for a scene of the game.
```lua
phigrospp.leave()
phigrospp.leave("ChapterSelector")
```

| Parameter | Type | |
|---|---|---|
| `scene?` | `string` |  |

### `phigrospp.pauseButton(x, y)`

Whether a point of the screen (pixels) is on the pause button.
```lua
for _, touch in ipairs(touches()) do
  if phigrospp.pauseButton(touch.x, touch.y) then print("on pause") end
end
```

| Parameter | Type | |
|---|---|---|
| `x` | `number` |  |
| `y` | `number` |  |

Returns `boolean`

### `phigrospp.counts(value?)`

Whether the song being played counts, false for a replay. A play with modifiers counts: it's recorded, and saves
nothing unless it ranks without any (`phigrospp.modifiers.ranked`). Given false, it doesn't: not recorded, its
result shows without saving.
```lua
on("song", function() phigrospp.counts(false) end) -- a practice play saves nothing
print(phigrospp.counts()) --> false
```

| Parameter | Type | |
|---|---|---|
| `value?` | `false` |  |

Returns `boolean`

### `Modifier`

| Field | Type | |
|---|---|---|
| `id` | `string` | "HR" |
| `bit` | `integer` |  |
| `name` | `string` |  |
| `percent` | `number` |  |
| `colour` | `Colour` |  |
| `icon` | `string` | its picture, an svg's paths: `<path d="M9 7 4 12l5 5..."/>` |
| `excludes` | `integer` | the bit of the one it can't go with, 0 for none: HR's is EZ's |

### `phigrospp.modifiers.play()`

The modifiers of the song being played as their bits, 0 for none ([[Modifiers]]), and the seed Random shuffled its
chart from.
```lua
local mods, seed = phigrospp.modifiers.play()
print(mods, seed) --> 16	83612
```

Returns `integer` (mods)

Returns `integer` (seed)

### `phigrospp.modifiers.pick(mask?)`

The ones the player picked for the next song, sets them when given.
```lua
print(phigrospp.modifiers.pick()) --> 0
phigrospp.modifiers.pick(16 | 8) -- HR and HD for the next song
```

| Parameter | Type | |
|---|---|---|
| `mask?` | `integer` |  |

Returns `integer`

### `phigrospp.modifiers.list`

`Modifier[]`

Every modifier.

### `phigrospp.modifiers.total(score, mods)`

The score a play counts for with its modifiers.
```lua
print(phigrospp.modifiers.total(1000000, 16)) --> 1060000
```

| Parameter | Type | |
|---|---|---|
| `score` | `integer` |  |
| `mods` | `integer` |  |

Returns `integer`

### `phigrospp.modifiers.ranked(mods)`

The modifiers a play ranks with: Sudden Death and Perfect change neither the chart nor the score, so a play with
only them saves and ranks as one without.
```lua
print(phigrospp.modifiers.ranked(16 | 32)) --> 16
print(phigrospp.modifiers.ranked(16384)) --> 0
```

| Parameter | Type | |
|---|---|---|
| `mods` | `integer` |  |

Returns `integer`

### `phigrospp.modifiers.fits(id, difficulty)`

Whether a chart plays with modifiers: one with effects of its own doesn't.
```lua
print(phigrospp.modifiers.fits("Glaciaxion.SunsetRay.0", "IN")) --> true
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `difficulty` | `Difficulty` |  |

Returns `boolean`

### `phigrospp.modifiers.strip(parent, mask, pos, size, pivot?)`

Their plates in a row under parent, each `size` wide and high, placed like `ui.place`: returns the row's
RectTransform, as wide as the plates.
```lua
local row = phigrospp.modifiers.strip(parent, 16 | 8, { 20, 30 }, 48)
print(row.sizeDelta.x) --> 103.2
```

| Parameter | Type | |
|---|---|---|
| `parent` | `Unity` |  |
| `mask` | `integer` |  |
| `pos` | `Vector` |  |
| `size` | `number` |  |
| `pivot?` | `Vector` |  |

Returns `RectTransform` (row)

### `phigrospp.modifiers.names(mask)`

Their short names.
```lua
print(phigrospp.modifiers.names(16 | 8)) --> HR HD
```

| Parameter | Type | |
|---|---|---|
| `mask` | `integer` |  |

Returns `string`

### `phigrospp.modifiers.multiplier(mask)`

What they make of a score, as it's shown.
```lua
print(phigrospp.modifiers.multiplier(16 | 8)) --> ×1.12
```

| Parameter | Type | |
|---|---|---|
| `mask` | `integer` |  |

Returns `string`

### `phigrospp.modifiers.lanes(seed)`

Random's shuffle of a seed: `lanes[i + 1]` is the lane the notes of lane `i` go to, 5 lanes counted from 0.
```lua
print(table.concat(phigrospp.modifiers.lanes(83612), " ")) --> 4 0 1 2 3
```

| Parameter | Type | |
|---|---|---|
| `seed` | `integer` |  |

Returns `integer[]`

### `phigrospp.modifiers.random(seed)`

What gives the next 32 random bits of a seed each call (mulberry32), the same ones for the same seed.
```lua
local next = phigrospp.modifiers.random(42)
print(next() % 6 + 1) -- a die
```

| Parameter | Type | |
|---|---|---|
| `seed` | `integer` |  |

Returns `fun(): integer`

## Songs and the player

### `Song`

| Field | Type | |
|---|---|---|
| `id` | `string` |  |
| `name` | `string` |  |
| `composer` | `string` |  |
| `illustrator` | `string` |  |
| `charts` | `table<Difficulty, { constant: number, charter: string, cover: boolean }>` | cover: the level has its own illustration |
| `cover` | `Difficulty?` | the level whose illustration stands for the song, when each level has its own |

### `Record`

| Field | Type | |
|---|---|---|
| `id` | `string` |  |
| `difficulty` | `Difficulty` |  |
| `score` | `integer` |  |
| `accuracy` | `number` |  |
| `fc` | `boolean` |  |

### `songs()`

Every song of the game.
```lua
print(#songs()) --> 329
for _, s in ipairs(songs()) do
  if s.charts.AT then print(s.name, s.charts.AT.constant) end
end
```

Returns `Song[]`

### `song(id)`

A song of the game or of a custom chapter ([[Custom charts]]), nil for none. A custom song's levels have their
difficulty as `constant`.
```lua
local s = song("Glaciaxion.SunsetRay.0")
print(s.name, s.composer, s.charts.IN.constant) --> Glaciaxion	SunsetRay	12.6
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` | "Glaciaxion.SunsetRay.0" |

Returns `Song?`

### `phigrospp.unlocked(id, difficulty)`

Whether the player can play a chart of the game or of a custom chapter: they have it unlocked. nil when the game
doesn't list that level for the song.
```lua
print(phigrospp.unlocked("Glaciaxion.SunsetRay.0", "IN")) --> true
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `difficulty` | `Difficulty` |  |

Returns `boolean?`

### `phigrospp.play(id, difficulty, mods?, seed?)`

Starts a chart of the game or of a custom song from any screen as its song list does, with these modifiers (none when
left out) instead of the player's picks. Random without a seed shuffles with a new one, as the song list's Play does.
`phigrospp.play(id, difficulty, phigrospp.modifiers.pick())` plays with the player's picks.
```lua
button("Play a random IN", function()
  local list = songs()
  local s = list[math.random(#list)]
  if phigrospp.unlocked(s.id, "IN") then phigrospp.play(s.id, "IN") end
end)
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `difficulty` | `Difficulty` |  |
| `mods?` | `integer` |  |
| `seed?` | `integer` |  |

### `phigrospp.selected()`

The chart picked on a song screen, nothing elsewhere, while the song list is empty or while chapter 8's shows no
song.
```lua
local id, difficulty = phigrospp.selected()
if id then print(id, difficulty) end --> Glaciaxion.SunsetRay.0	IN
```

Returns `string?, Difficulty?`

### `rks()`

The player's RKS, 0 until the game computes it.
```lua
print(rks()) --> 11.32875919342
```

Returns `number`

### `language()`

"english"...
```lua
print(language()) --> english
```

Returns `string`

### `phigrospp.tag()`

The player's "name#0042" on phigros.tools, nil without a profile.
```lua
print(phigrospp.tag()) --> ggmolly#4141
```

Returns `string?`

### `phigrospp.profileLink()`

The page of the player's profile on phigros.tools, nil without a profile or while it's unlisted.
```lua
print(phigrospp.profileLink()) --> https://phigros.tools/players/8f3a...
```

Returns `string?`

### `records()`

Every chart the player has a record on, read from the save.
```lua
local r = records()[1]
print(r.id, r.difficulty, r.score, r.accuracy, r.fc) --> Glaciaxion.SunsetRay.0	EZ	1000000	100.0	true
```

Returns `Record[]`

### `appearance()`

The avatar and background the player picked, "" for the game's.
```lua
local look = appearance()
print(look.avatar, look.background) -->  	ClassMemories.AntistarfeatCtymax.0
```

Returns `{ avatar: string, background: string }`

### `grade(score, fc)`

The game's letter for a score: "φ", "V", "S"... "F".
```lua
print(grade(996761, true))   --> V
print(grade(935000, false))  --> S
print(grade(1000000, true))  --> φ
```

| Parameter | Type | |
|---|---|---|
| `score` | `integer` |  |
| `fc` | `boolean` |  |

Returns `string`

## Cosmetics

Cosmetics take files next to the mod's file. They change how the chart looks, never what it tells the player
([[Skins and hit sounds]]).

### `chapter(def)`

A chapter of new songs ([[Custom charts]]): `{ code =, title =, cover =, songs = {...} }`, or one described by a
manifest at a url, signed by the key: `{ url =, key = }`. Paths are next to the mod unless absolute. A song's `id`
stays the same when its title changes. A `private` chapter's plays are never told to anyone (friends, phigros.tools).
A chapter with `boards = true` ranks its plays on phigros.tools, which gets each chart's `.phc` (never its song or
cover) to judge them: its board shows in the game at once, and on the site once an admin showed it.
`songs` may be empty: the card still shows, and tapping it runs `empty` (in a coroutine) instead of opening a
song list.

A chapter also takes `subtitle` (under its title), `banner` (its card's text, the title when left out), `blur` (the
blurred cover, the cover's when left out), `after` (the code of the chapter it's shown after) and, from a url,
`files` (each path's SHA-512 in hex, which a signed chapter needs for every file). A song also takes `preview` (the
seconds its preview plays, `{ 0, 15 }` when left out), `price` (in MB of data, bought like the game's songs, 0 is
free) and `music`, `cover` and `blur`: paths in place of its folder's `music.webm`, `cover.jpg` and `blur.jpg`. A
level from a url lists the images its chart's lines show in `images`, named as the chart names them.
```lua
chapter{
  code = "MyPack", title = "My pack", cover = "cover.jpg",
  songs = {
    { folder = "song", title = "Song", artist = "Composer", illustrator = "Cover artist",
      levels = { IN = { difficulty = 13.8, charter = "Me" } } },
  },
}
chapter{ code = "Drafts", title = "Drafts", cover = "/sdcard/cover.jpg", private = true, songs = {
  { id = "draft-1", folder = "/sdcard/draft", title = "Draft", artist = "Me", illustrator = "Me",
    levels = { EZ = { difficulty = 1, charter = "Me" } } } } }
chapter{ url = "https://example.com/mypack/index.json", key = "<hex ed25519 public key>" }
chapter{ code = "Inbox", title = "Inbox", cover = "cover.jpg", songs = {}, empty = function()
  toast("Nothing downloaded yet")
end }
```

| Parameter | Type | |
|---|---|---|
| `def` | `table` |  |

### `phigrospp.charts.source(id, level)`

Where a level's chart is from when its chapter says so with `source` ([[Fan charts]]): the site, the chart's id
there and the sha-512 (hex) of its file as published. Its plays rank on its leaderboard of phigros.tools. A chart of
a chapter with `boards = true` is its own source: site `file`, its id and hash both the sha-512 of its file.
```lua
local source = phigrospp.charts.source("phira-41412", "IN")
print(source.site, source.id) --> phira	41412
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `level` | `Difficulty` |  |

Returns `{ site: string, id: string, hash: string }?`

### `phigrospp.charts.publish(id, level, done)`

Sends the chart of a chapter with `boards = true` to phigros.tools, which judges its replays on it. Phigros++ does it
when phigros.tools asks for it before the chart's first replay.
```lua
phigrospp.charts.publish("MyPack_Song_Composer", "IN", function(status) print(status) end) --> 200
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `level` | `Difficulty` |  |
| `done` | `fun(status: integer, body: string)` |  |

### `phigrospp.charts.has(id, level, hash?)`

Whether the player can play a chart another player named: one they have unlocked, or with `hash` the very file of
a fan chart ([[Fan charts]]).
```lua
print(phigrospp.charts.has("Glaciaxion.SunsetRay.0", "IN")) --> true
print(phigrospp.charts.has("phira-41412", "IN", room.chart.file)) --> false
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `level` | `Difficulty` |  |
| `hash?` | `string` | the sha-512 (hex) of a fan chart's file |

Returns `boolean`

### `phigrospp.charts.get(id, level, hash?)`

`phigrospp.charts.has`, after the mods that can get a missing file or update an outdated one tried to: Fan charts
asks the player, then downloads the chart from its site. From a coroutine.
```lua
if phigrospp.charts.get(m.song, m.level, m.file) then phigrospp.play(m.song, m.level) end
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |
| `level` | `Difficulty` |  |
| `hash?` | `string` |  |

Returns `boolean`

### `phigrospp.charts.getter(fn)`

Gives `phigrospp.charts.get` a way to get a file the device lacks, or to update one an older Phigros++ made. `fn`
runs in its coroutine for each file named, does nothing when the device has it as it should, asks the player first
otherwise, and tells them when it couldn't.
```lua
phigrospp.charts.getter(function(id, level, hash)
  if not id:find("^mysite%-") or phigrospp.charts.has(id, level, hash) then return end
  if phigrospp.ui.confirm({ title = "Download this chart?" }) then download(id) end
end)
```

| Parameter | Type | |
|---|---|---|
| `fn` | `fun(id: string, level: Difficulty, hash: string)` |  |

### `phigrospp.charts.private(id)`

Whether a song is of a `private` chapter.
```lua
print(phigrospp.charts.private("draft-1")) --> true
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |

Returns `boolean`

### `phigrospp.charts.remove(code)`

Takes away a chapter `chapter{}` added and its songs, gone from the chapter screen once it starts again: not while its
song list is open.
```lua
phigrospp.charts.remove("Drafts")
```

| Parameter | Type | |
|---|---|---|
| `code` | `string` |  |

### `phigrospp.charts.manifest(pez)`

The keys of a .pez's manifest (its `info.yml`, or the older `info.txt`), as Phira reads them. An error says why
there's none.
```lua
local info = phigrospp.charts.manifest(pez)
print(info.chart, info.music) --> 41412.json	41412.ogg
```

| Parameter | Type | |
|---|---|---|
| `pez` | `string` |  |

Returns `table<string, string>`

### `phigrospp.charts.music(id)`

Reads a custom song's music file again, after it changed: the song playing takes it once it's decoded.
```lua
phigrospp.charts.music("draft-1")
```

| Parameter | Type | |
|---|---|---|
| `id` | `string` |  |

### `hitsound(kind, file)`

An Ogg Vorbis sound, or any other the device plays, for tap (also holds), drag or flick.
```lua
hitsound("tap", "tap.ogg")
hitsound("flick", "flick.wav")
```

| Parameter | Type | |
|---|---|---|
| `kind` | `"tap"\|"drag"\|"flick"` |  |
| `file` | `string` |  |

### `skin`

How the game looks. A replay names each mod that calls `skin` or `hitsound` (`owner/name@version` once installed)
and what it changes, and its page on phigros.tools shows them.

### `skin.note(kind, source)`

A note's picture, scaled to fit inside the game's note (a hold's body is as wide and stretched over the hold), or
the Sprite itself, made from the game's. `tap_multi`... is for notes hit together.
```lua
skin.note("tap", "tap.png")
skin.note("tap_multi", "tap-gold.png")
skin.note("drag", function(game) return image("drag.png") end)
```

| Parameter | Type | |
|---|---|---|
| `kind` | `"tap"\|"drag"\|"flick"\|"hold_head"\|"hold"\|"hold_tail"\|"tap_multi"\|"drag_multi"\|"flick_multi"\|"hold_head_multi"\|"hold_multi"\|"hold_tail_multi"` |  |
| `source` | `string\|fun(game: Unity): Unity` |  |

### `skin.stretch(texture, y, height, rows)`

A texture of `rows` rows from the `height` rows over row `y` of another, for a hold's body as high as the game's.
```lua
local body = skin.stretch(phigrospp.texture(phigrospp.read(phigrospp.dir() .. "hold.png")), 40, 8, 512)
```

| Parameter | Type | |
|---|---|---|
| `texture` | `Unity` |  |
| `y` | `integer` |  |
| `height` | `integer` |  |
| `rows` | `integer` |  |

Returns `Texture2D`

### `skin.effect(file, options)`

The hit effect: frames from the top left, each `scale` times as wide as the game's, tinted, with or without the
game's sparks.
```lua
skin.effect("hit.png", { columns = 8, rows = 4, seconds = 0.5, scale = 1, perfect = "#ffec9f", good = "#b4e1ff", sparks = false })
```

| Parameter | Type | |
|---|---|---|
| `file` | `string` |  |
| `options` | `{ columns: integer, rows: integer, seconds: number, scale?: number, perfect?: string, good?: string, sparks?: boolean }` |  |

### `skin.line(colours)`

Judge line colours, the chart keeps its alpha.
```lua
skin.line({ ap = "#ffd27f", fc = "#7fd4ff", normal = "#ffffff" })
```

| Parameter | Type | |
|---|---|---|
| `colours` | `{ ap?: string, fc?: string, normal?: string }` |  |

## Helpers

### `il2cpp.find(pattern)`

Sorted class names matching a Lua pattern.
```lua
print(table.concat(il2cpp.find("^Score"), ", ")) --> ScoreControl
```

| Parameter | Type | |
|---|---|---|
| `pattern` | `string` |  |

Returns `string[]`

### `il2cpp.describe(class)`

Every field and method of a class and its parents, for `print`.
```lua
print(il2cpp.describe(CS.ScoreControl))
--> ScoreControl
-->   UnityEngine.GameObject perfectJudge @0x20
-->   UnityEngine.GameObject goodJudge @0x28
-->   ...
```

| Parameter | Type | |
|---|---|---|
| `class` | `Unity` |  |

Returns `string`

### `il2cpp.class(name)`

A class whose name isn't a Lua identifier (`List`1`).
```lua
local List = il2cpp.class("System.Collections.Generic.List`1")
```

| Parameter | Type | |
|---|---|---|
| `name` | `string` |  |

Returns `Class`

### `il2cpp.classof(obj)`

An object's class.
```lua
print(il2cpp.classof(CS.UnityEngine.GameObject("x"))) --> class UnityEngine.GameObject
local copy = il2cpp.classof(list)() -- a new object of the same class
```

| Parameter | Type | |
|---|---|---|
| `obj` | `Unity` |  |

Returns `Class`

### `il2cpp.is(obj, class)`

Whether an object is of a class or one deriving from it.
```lua
if il2cpp.is(loader, CS.AddressableImageLoader) then loader.Code = id end
```

| Parameter | Type | |
|---|---|---|
| `obj` | `Unity` |  |
| `class` | `Unity` |  |

Returns `boolean`

### `il2cpp.alive(obj)`

False for nil and for destroyed Unity objects.
```lua
on("update", function()
  if not il2cpp.alive(label) then return end -- its scene is gone
  label.text = tostring(stats().combo)
end)
```

| Parameter | Type | |
|---|---|---|
| `obj` | `Unity?` |  |

Returns `boolean`

### `il2cpp.typeof(class)`

A `System.Type`.
```lua
local images = go:GetComponentsInChildren(il2cpp.typeof(CS.UnityEngine.UI.Image), true)
print(images.Length)
```

| Parameter | Type | |
|---|---|---|
| `class` | `Unity` |  |

Returns `System.Type`

### `il2cpp.string(s)`

A `System.String` object.
```lua
local s = il2cpp.string("hello") -- for a method taking an object, where a Lua string wouldn't do
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `System.String`

### `il2cpp.bytes(s)`

A `byte[]` of a Lua string.
```lua
local array = il2cpp.bytes("hi!")
print(array.Length) --> 3
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `byte[]`

### `il2cpp.unbytes(array)`

A Lua string of a `byte[]`.
```lua
print(il2cpp.unbytes(CS.System.Text.Encoding.UTF8:GetBytes("hi!"))) --> hi!
```

| Parameter | Type | |
|---|---|---|
| `array` | `Unity` |  |

Returns `string`

### `phigrospp.hex(s)`

Bytes as lowercase hex.
```lua
print(phigrospp.hex("hi!")) --> 686921
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `string`

### `phigrospp.unhex(s)`

Hex as bytes.
```lua
print(phigrospp.unhex("686921")) --> hi!
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `string`

### `phigrospp.base64(s)`

Bytes as base64.
```lua
print(phigrospp.base64("hi!")) --> aGkh
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `string`

### `phigrospp.unbase64(s)`

Base64 as bytes.
```lua
print(phigrospp.unbase64("aGkh")) --> hi!
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `string`

### `phigrospp.crypto.sha512(s)`

The SHA-512 of bytes, 64 bytes.
```lua
print(phigrospp.hex(phigrospp.crypto.sha512("hi")):sub(1, 16)) --> 150a14ed5bea6cc7
```

| Parameter | Type | |
|---|---|---|
| `s` | `string` |  |

Returns `string`

### `phigrospp.crypto.random(n)`

`n` random bytes from the system.
```lua
local seed = phigrospp.crypto.random(32)
```

| Parameter | Type | |
|---|---|---|
| `n` | `integer` |  |

Returns `string`

### `phigrospp.crypto.keypair(seed)`

The Ed25519 public key (32 bytes) of a 32 byte seed.
```lua
local public = phigrospp.crypto.keypair(seed)
```

| Parameter | Type | |
|---|---|---|
| `seed` | `string` |  |

Returns `string`

### `phigrospp.crypto.sign(seed, msg)`

The Ed25519 signature (64 bytes) of a message by the key of a 32 byte seed.
```lua
local sig = phigrospp.crypto.sign(seed, data)
print(phigrospp.crypto.verify(phigrospp.crypto.keypair(seed), data, sig)) --> true
```

| Parameter | Type | |
|---|---|---|
| `seed` | `string` |  |
| `msg` | `string` |  |

Returns `string`

### `phigrospp.crypto.x25519(secret, public?)`

X25519: the public key of a 32 byte secret, or with another's public key the secret both share.
```lua
local mine = phigrospp.crypto.random(32)
local shared = phigrospp.crypto.x25519(mine, theirs)
```

| Parameter | Type | |
|---|---|---|
| `secret` | `string` |  |
| `public?` | `string` |  |

Returns `string`

### `phigrospp.crypto.verify(pub, msg, sig)`

Whether an Ed25519 signature is the key's (raw bytes).
```lua
local ok = phigrospp.crypto.verify(phigrospp.unhex(KEY), data, phigrospp.read(path .. ".sig"))
if not ok then return toast("Not signed by its author") end
```

| Parameter | Type | |
|---|---|---|
| `pub` | `string` |  |
| `msg` | `string` |  |
| `sig` | `string` |  |

Returns `boolean`

### `phigrospp.phc(data)`

The chart json of a `.phc` file, and the json of its extras when it has some: what a community chart says past the
official format (notes never judged, how notes look, lines drawn as an image or a text). A song of `chapter{}` plays
with its extras without any of this.
```lua
local chart = phigrospp.json.decode(phigrospp.phc(phigrospp.read(phigrospp.dir() .. "IN.phc")))
print(#chart.judgeLineList)
```

| Parameter | Type | |
|---|---|---|
| `data` | `string` |  |

Returns `string` (json)

Returns `string?` (extras)

### `phigrospp.tophc(json, extras?)`

The `.phc` file of a chart json (formatVersion 3, as the game reads it), an error when the text isn't one. `extras`
is kept with it as it is.
```lua
phigrospp.write(phigrospp.dir() .. "IN.phc", phigrospp.tophc(json))
```

| Parameter | Type | |
|---|---|---|
| `json` | `string` |  |
| `extras?` | `string` |  |

Returns `string`

### `phigrospp.unzip(data, only?)`

The files of a zip, an error for the player when a path leaves the folder or it unpacks to too much. With `only`,
the files it returns true for: the others are neither read nor counted.
```lua
local files = phigrospp.unzip(data)
for path, bytes in pairs(files) do print(path, #bytes) end --> skin/tap.png	20431
local info = phigrospp.unzip(data, function(path) return path == "info.yml" end)["info.yml"]
```

| Parameter | Type | |
|---|---|---|
| `data` | `string` |  |
| `only?` | `fun(path: string): boolean` |  |

Returns `table<string, string>`

### `phigrospp.jpg(bytes, width, height, blur?)`

A jpg of an image (the bytes of a png or a jpg) `width` by `height` pixels: scaled to cover them and cut around its
middle, never stretched. `blur` softens it, for a song's `blur.jpg`.
```lua
phigrospp.write(folder .. "/cover.jpg", phigrospp.jpg(picture, 2048, 1080))
phigrospp.write(folder .. "/blur.jpg", phigrospp.jpg(picture, 512, 270, true))
```

| Parameter | Type | |
|---|---|---|
| `bytes` | `string` |  |
| `width` | `integer` |  |
| `height` | `integer` |  |
| `blur?` | `boolean` |  |

Returns `string`

### `phigrospp.webp(bytes)`

A jpg of an image the system reads and the game doesn't (a webp), for `phigrospp.texture` or `phigrospp.jpg`.
Nothing when the system can't read it either.
```lua
local texture = phigrospp.texture(phigrospp.webp(body) or body)
```

| Parameter | Type | |
|---|---|---|
| `bytes` | `string` |  |

Returns `string?`

### `phigrospp.decode(path)`

Decodes audio on a thread: `job:poll()` gives nothing until a `float[]`, channels and rate, `job:cancel()` stops it
when its audio isn't wanted any more.
```lua
local job = phigrospp.decode(phigrospp.dir() .. "tap.ogg")
local stop
stop = every(0.1, function()
  local samples, channels, rate = job:poll()
  if not samples then return end
  print(samples.Length, channels, rate) --> 22050	2	44100
  stop()
end)
```

| Parameter | Type | |
|---|---|---|
| `path` | `string` |  |

Returns `{ poll: fun(self): (Unity?, integer, integer), cancel: fun(self) }`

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
