# Editor

The chart editor makes charts for any song file, in the game and on phigros.tools, and keeps one project the same on
both when they're paired. It's a built-in mod (`mods/editor/`): `projects.lua` keeps the projects, `screen.lua` draws
the editing screen, `link.lua` talks to the browser and `pair.lua` draws the pairing panel. A project is the same
document in the game and in the browser: coo's `src/editor/` holds it, its gestures, its undo history and its bake
into a chart, which the game calls as `phigrospp.editor` and the browser as WebAssembly ([[Development]]).

## In the game

The pencil next to the chapter screen's leaderboard opens My charts, the player's projects. New chart asks for a
title, a song file (8 MB at most) and its BPM. Each project lives in `phigros++/editor/<id>/`: `project.json` (the
document), `link.json` (what the pairing knows of it), `music.<ext>`, `cover.jpg` and the baked chart
(`<LEVEL>.phc`). Each one with a song is a song of the private chapter "My charts", which is how a project opens and
how the player plays it as any other song.

Opening a project starts its level paused, with the editor over it: the stage in the top left, the song's timeline and
the tools under it, the lines and the lane of the one edited on the right. Every gesture is a step to undo, the lines
it changed are baked again for the stage, and the project is saved 3 seconds after the last one. Test plays the chart
from two seconds before the playhead, nothing of it counts nor leaves the device, and the editor comes back when it's
paused or the song ends.

## Pairing

Pair, on the editor's top bar and on My charts, opens the pairing panel. It takes a phigros.tools profile
([[phigros.tools]]). Opening the editor on phigros.tools in a browser signed in to the same profile shows that window
in the panel: its letter (A to H, the window shows it in large), its device's name as Devices names it, its address,
its country and whether it's on the game's network. Picking one shows a 4-digit PIN in the game, and only that window
asks for it: 3 tries in 2 minutes, then the window must be picked again. Unpair, on either end, ends the pair.

The button says how the pairing stands: Pair, the PIN while the window is asked for it, Paired, Offline while the
browser is away (the pair waits 5 minutes for it to come back), Receiving chart while the project arrives whole, and
the song's progress while its file arrives.

Once paired, the project open on one end opens on the other. When both ends have a project open as they meet, the
browser asks which one to keep, and which version when the same project changed on both since they last saw each
other: the version not kept is saved as a new project on its end, so nothing is lost. The game never asks, it shows
that the browser is deciding.

Then edits made on either end show on the other as they're made, through the server, which numbers them: an end
applies the other's edits, then its own not yet numbered again over them, so both end up the same. Each project keeps
the last number it saw (`n`) and whether it has edits the other end never got (`dirty`), which decide after a drop or
a reload whether the ends go on, one sends the whole project, or the browser asks.

Play, pause, seek and the rate move both ends. The sound only comes from the end where play was pressed, the other
follows silently, with Hear it here to take the sound. The game's clock is the reference for both. A test play in
the game is followed by the browser, whose controls wait meanwhile. The song's file (8 MB at most) goes to the end
that lacks it, checked by its hash.

Nothing of a project leaves the device except to the paired browser of the same profile, through the relay, which
keeps nothing.

## The socket

The game keeps one WebSocket to `wss://phigros.tools/api/editor` (`phigrospp.channel`) once the editor was opened,
carrying JSON objects named by `t` and binary frames for the song. `web/server/editor.ts` is the other end (the tables below
say what each means), `web/src/editor-link.ts` is the browser's client, which `link.lua` ports message for message: none of
them changes alone. The server greets with a nonce, which the game signs with the profile's key (`phigros.tools editor
v1\0` before it). A connection that drops is made again after 1 second, twice as long each time up to 30 seconds.

The server keeps, per profile, one game, up to 8 windows, a PIN asked and a pair, all in memory: a restart hands the
seats and the pair to the next server through Dragonfly for a minute, as if both ends had dropped their connection,
and takes back a PIN being asked. Once paired and both
connected (`linked`), it relays what an end says to the other without reading it, and only stamps `n` on edits.

| From an end | |
|---|---|
| `game`, `window` | Takes its seat: the game's, or a window's with the `id` its tab keeps |
| `pair` | The game's: the `window` (letter) to ask for a PIN |
| `pin` | The window's: the `pin` typed |
| `unpair` | Ends the pair, or takes back the PIN asked |
| `have` | What it holds of its open project: `id`, `name`, `edited`, `count` (notes), `n`, `dirty`, `ahead` (edits not acked) |
| `ops`, `snap` | Edits (`i`, its own count, and `ops`), or a part of the whole project (`id`, `first`, `last`, `ops`) |
| `keep` | The window's answer: `game` or `window` |
| `transport` | The whole playback: `v`, `playing`, `at` (seconds), `time` (the game's clock, ms), `rate`, `sound`, `test` |
| `clock` | Where the song is (`at`) at `time`, from the end that has the sound |
| `ping`, `pong` | The window's `time`, and the game's clock `now` when it answered |
| `want`, `none` | The song of that `hash` from byte `from`, or this end lacks it |
| binary | A part of the song, 32 KB at most, 8 of them after each `want` |

| From the server | |
|---|---|
| `hello`, `welcome` | The nonce to sign, then the player the key is |
| `desk` | The game and the windows as the receiver sees them, the window asked, the one `paired` and `linked` |
| `pin` | To the game: the PIN to show |
| `ack` | To the sender of `ops` or `snap`: its `i` and the `n` stamped |
| `error` | `auth`, `no-profile`, `full`, `elsewhere` (the profile's editor opened on another device), `pin`, `tries`, `expired`, `slow` or `budget` |

A socket sending more messages a minute than it may is closed, and both ends connect again and say `have`. Song parts
not asked for are dropped. Past 32 MB relayed in an hour for a profile, its pair ends with `budget` and none is made
until the hour is over.
