# Fan charts

[PhiZone](https://www.phi.zone) and [Phira](https://phira.moe) host charts made by the community. The built-in mod
`mods/fancharts/` lists both in the game and plays the ones the player downloads, in a Fan charts chapter placed after
Legacy ([[Custom charts]]).

The chapter's card shows even before anything is downloaded: tapping it, or the search button on the chapter screen
and in its song list, opens the browser. Its rows show each chart's song, charter, level and site, newest first.
Filters narrow them by title, charter, difficulty, level and ranked charts, sort them by date, rating or difficulty,
show only what is downloaded or not, and pick the Source: Both, PhiZone or Phira. Division picks one of Phira's:
Regular, Troll, Plain or Visual, any but Regular listing Phira alone. Tapping a row downloads the chart, then plays,
updates or deletes it.

Fan charts aren't timed as carefully as the game's own, so Offset, a switch after Mirror in the chapter's song list,
sets the selected chart's offset in milliseconds. It adds to the game's Chart Offset and works the same way, is lit
while not 0, and stays through an update of the chart. Replays are judged on the chart's time, so it changes nothing
to a leaderboard.

With Both, the two sites are asked at the same time and their rows merged in the order of the sort. A chart both
sites have (the same title, charter and level) shows once, as PhiZone's. A site that can't be reached is said in a
toast and the other one still lists. Phira's rows are the ones its own app lists first: reviewed charts of the
division picked whose rating is at least 0.3 of 1, and its ranked ones with Ranked only. Phira can't be asked for a level
or a difficulty, so those two filters are applied on the device, a few pages at a time. Easiest and Hardest go straight
to the first page in the range of difficulty and end after its last. When 600 of Phira's charts in a row had nothing
to show, the list ends with a row saying how many charts were read, and tapping it keeps searching. Phira's search
looks for one text: the title, or the charter when there is no title, the device then checking the charter of what it
found. Most played and Most liked sort PhiZone alone, Phira counts neither.

## What is downloaded

The game talks to `api.phi.zone` and `res.phizone.cn`, or to `phira.5wyxi.com` and its file host, directly: nothing
of a download goes through phigros.tools. A chart lands in
`phigros++/phizone/<id>/` or `phigros++/phira/<id>/`:

- `chart.json`: the chart as its site listed it, for the song list and to tell an update apart
- `sha512`: the SHA-512 of the chart's file as its site published it (the `.pez` for Phira), which names what was
  played to a leaderboard
- `<LEVEL>.phc`: the chart converted, its level being EZ, HD, IN, AT or SP (every other level shows as SP)
- the files its chart names, under their own names: the images and GIFs its lines are drawn with, its notes' hit
  sounds, its videos and its shaders
- `offset`: the player's offset for it in milliseconds, once one was set
- `converter`: the version of the conversion that made the `.phc` (`CONVERTER` in `library.lua`, 1 when missing)
- `music.<ext>`, `cover.jpg` and `blur.jpg`: its song and illustration. PhiZone's file host makes the two jpg, a
  Phira illustration is cut and blurred on the device (`phigrospp.jpg`)

A Phira chart is a `.pez`, a zip: its `info.yml` (or `info.txt`) names the chart, the song and the illustration, and
only those and the files the chart names are unpacked, by `phigrospp.unzip`. Phira's thumbnails are WebP, which the
system reads for the game (`phigrospp.webp`).

Files are written in `<id>.part/` first and moved in place once all are there, so a cancelled or failed download
leaves nothing behind. Deleting a chart deletes its folder, not its records, which stay with Phigros++'s custom
songs and never reach the player's save.

## Conversion

Re:PhiEdit (`.json`), PhiEditor (`.pec`) and official charts are read by coo's `src/fan/` (`phigrospp.fan.convert`),
which reads a PEC chart as RPE and turns RPE into the official chart format. The conversion holds the game until
it's done, seconds for the largest charts, so the download's dialog says "Converting the chart" first. Eased events,
event layers and parent lines are baked into linear events. What the official format can't say goes into the `.phc` as extras
([[Custom charts]]): fake notes, a note's alpha, size, visible time, offset, tint, hit sound and judge area, a line's
notes hidden while its alpha is below 0 or drawn under it (`isCover` 0), the controls by distance (`posControl`,
`alphaControl`, `sizeControl`, `yControl`), `inclineEvents`, lines drawn as an image, a GIF, a text, a colour, a size,
a part of the screen or Phira's brush (`paintEvents`, a trail of discs left where the line goes), and the chart's own
dim, play area (black bars on a wider screen), videos behind its lines and shaders (`extra.json`). A file the chart
names that its `.pez` lacks is left out, and an `extra.json` that can't be read or names a shader Phira doesn't have
refuses the chart, as Phira does.

phigros.tools converts with the same code, coo's WebAssembly, and judges the replays with it, so the game and the site
always write the same chart.

The device keeps no chart file to convert again, so a change to what the conversion writes bumps `CONVERTER`: a chart
converted before shows Update, and Play, a room, a friend's play or a challenge asks to update it first, which
downloads it again and converts it with the new one.

The shaders of `extra.json`, Phira's presets as well as the chart's own GLSL, are drawn over each frame right before
it shows, as Phira draws them. Those Phira keeps under the HUD cover it too, over the play area only (the game has no
point between its HUD and the rest to draw at), and a shader the phone can't compile is left out. Metal takes no GLSL,
so on iOS the game turns each shader into MSL itself as the level starts (with glslang and SPIRV-Cross). Chart effects,
in the Phigros++ settings, turns them off.

Still ignored: a play area wider than 16:9 and Phira's `unlockVideo`.

## Leaderboards

Every fan chart has a leaderboard on phigros.tools, [phigros.tools/leaderboard](https://phigros.tools/leaderboard)
with Charts on Fan charts, and in the game behind the clock next to the play button, where the other players' plays
are listed with the device's replays and watched like any replay ([[Replays]]).

With sync and Upload replays on ([[phigros.tools]]), a play without [[Modifiers]] that none of the player's replays
of the same chart file beats sends its replay, which names the site, the chart's id there and the file's SHA-512.
The server downloads that chart from its site the first time it sees it, checks the hash, converts it and plays the
replay back with coo's judge (`src/judge/`, the game's own statement by statement): only a play it finds the same
counts. A chart its site changed or removed since can't be checked, and its plays don't count.

Charts that play the same (the same notes at the same times, fakes aside) share a leaderboard, whichever site or
version they come from. phigros.tools keeps a chart's title, credits, level, the address of its cover on its site and
a link to it, and what its own player shows a replay with: the converted chart, the song encoded again as Opus, the
picture and the images the chart's lines show. A replay of a fan chart opens in that player like any other, unless
the song couldn't be had from its site.

A fan chart's plays show on its leaderboard and, with their charter and site under the title, in the recent plays
and activity of the player's page, never in their RKS or in their stats. They count in the player's points, the
second ranking of phigros.tools: every best on the game's charts and on fan charts, with
[modifiers](Modifiers#what-a-play-with-modifiers-counts-for) or without, each chart once and valued like an RKS chart
(`chartRks(accuracy, worth)`), the best 100 of them, the best first, each next one 0.95 of the one before, times 100. A fan chart's worth is
computed from its notes on the scale of the game's constants, whatever its site says, and 18 at most like the hardest
official chart, so charts with the same notes but other lines may be worth differently. Nostalgia's charts are worth
nothing. A chart
downloaded before Phigros++ 1.4.0 shows Update: downloading it again gives it the hash a leaderboard needs.

The charts of the official custom chapters ([[Custom charts]]) rank the same way, their site being phigros.tools
itself (`phigrospp`): their leaderboards are on their songs' pages there rather than under Fan charts.

## With other players

Fan charts are queued in rooms, show to friends while they're played and can be watched, sent as challenges and
starred as favourites, like the game's own charts ([[Rooms]], [[Friends]], [[Favourites]]). The game names one to the
others by its song's id (`phira-<id>` or `phizone-<id>`), the SHA-512 of its file and its title. A game that doesn't
have that very file offers to download it from its site (`phigrospp.charts.get`), then says so when the site has
moved on to another version: two players only play, watch or challenge each other on the same file. phigros.tools
passes these on without the chart: a room's page there shows the scores of a fan chart's match, not its plays, and
its matches aren't kept.
