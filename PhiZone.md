# PhiZone

[PhiZone](https://www.phi.zone) hosts charts made by the community. The built-in mod `mods/phizone/` lists them in
the game and plays the ones the player downloads, in a PhiZone chapter placed after Legacy ([[Custom charts]]).

The chapter's card shows even before anything is downloaded: tapping it, or the search button on the chapter screen
and in its song list, opens the browser. Its rows show each chart's song, charter and level, newest first. Filters
narrow them by title, charter, difficulty, level and ranked charts, sort them by plays, likes, rating or difficulty,
and show only what is downloaded or not. Tapping a row downloads the chart, then plays, updates or deletes it.

## What is downloaded

The game talks to `api.phi.zone` and `res.phizone.cn` directly: nothing goes through phigros.tools, which neither
keeps nor serves PhiZone's files. A chart lands in `phigros++/phizone/<id>/`:

- `chart.json`: the chart as PhiZone listed it, for the song list and to tell an update apart
- `<LEVEL>.phc`: the chart converted, its level being EZ, HD, IN, AT or SP (every other PhiZone level shows as SP)
- `music.ogg`, `cover.jpg` and `blur.jpg`: its song and illustration, made jpg by PhiZone's file host

Files are written in `<id>.part/` first and moved in place once all are there, so a cancelled or failed download
leaves nothing behind. Deleting a chart deletes its folder, not its records, which stay with Phigros++'s custom
songs and never reach the player's save.

## Conversion

Re:PhiEdit (`.json`) and PhiEditor (`.pec`) charts are read: `pec.lua` reads a PEC chart as RPE, `rpe.lua` turns RPE
into the official chart format as `phira-converter` does, a few lines at a time so the game keeps drawing.
Eased events, event layers and parent lines are baked into linear events. Fake notes, textures, texts and UI anchors
are dropped, since the game has nothing to draw them with.

Custom songs have no replays on phigros.tools: their clock button shows the ones recorded on the device.
