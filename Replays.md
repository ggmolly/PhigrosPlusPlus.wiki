# Replays

Every play is recorded to `phigros++/replays/<song id>.<difficulty>/<unix time>.pigeon`, with its pauses and the
game's other clocks, in the format of coo's `src/replay/` (`phigrospp.replayfile`, [[Development]]). A play with
[[Modifiers]] is a version 6 file, whose header ends with their bits and Random's seed and whose signature starts with
`phigros++ replay v6`. A play of a chart that
says where it's from ([[Fan charts]]) is a version 7 file: its header goes on with the site, the chart's id there and
the SHA-512 of its file, which phigros.tools judges it against. A play while a mod dresses the game through `skin` or
`hitsound` ([[Mod API]]) is a version 8 file: its header ends with each of those mods (`owner/name@version` once
installed, `mods/<name>` otherwise) and what it dresses, which a replay's page on phigros.tools shows. Any other play
stays a version 5 file, so older versions of Phigros++ keep reading it. A clock next to the play
button slides in the chart's replays, laid out like the song list: the replays where the songs are, the chosen one's
result over its cover and in the record panel, a bin to delete it and the play button to watch it. Every recorded frame
is fed back with its touches, song time and delta time, so the game judges exactly what it judged the first time, and a
play that jumped in its song (`phigrospp.jump`, the SKIP button) makes the same jumps with its music. The replay ends on
the game's result screen with every step that saves or unlocks something skipped, and its retry button watches it again.

The page also lists the player's replays that phigros.tools has and the device doesn't, as after installing the game
again (`POST /api/replays/mine`), and downloads the chosen one. The bin leaves an empty file in a replay's place, so the
copy phigros.tools has isn't listed again.

The result screen of a recorded play has a "Watch replay" button right of its retry one. It isn't there in a room, in
a challenge mode run nor on a chart the song list doesn't have unlocked yet, and when the story goes on from the result
screen it says to leave with the arrow first.

Pages of phigros.tools open the game: a replay's Watch in game is a `phigrospp://replay/<sha256>` link, which downloads
that replay and watches it from any screen, and its Play in game a `phigrospp://play/<song>/<level>?mods=<bits>&seed=<n>`
link (the song's id without its `.0`), which starts the chart with the replay's modifiers and seed for the player to
play. A chart's page has the same Play in game for each level, without modifiers. On a chart the player hasn't
unlocked, either link only says so in a toast: neither unlocks anything, and a watched replay never counts. A replay of
a [[Fan charts|fan chart]] is watched on the very file it was played on: when the device lacks it or has another version,
the game offers to download it first. A play link asks for a file the same way with `&file=<SHA-512>`.

A tap during a replay shows the player: a seek bar, restart, 5 seconds back and forward, pause and a speed from 0.25×
to 16×. Fast speeds and seeking play the recorded frames several at a time inside one screen frame (as many as fit in
8 ms while seeking), slow ones and the pause hold the game between frames, and going back puts every note back
(`phigrospp.jump(0)`), clears the score and plays fast from the start up to there, so every speed judges exactly like
the recording. Another tap hides the player. The game's pause button is a cross that goes back to the song list.

The seek bar marks every good (blue), bad and miss (red) where it happened. The eye button of the player (or Judgement
colours in replays in the Phigros++ tab) draws those notes in the same colours from the moment they show, to see which
note of a busy part was missed, as the Judgement colours switch of the player's settings on phigros.tools does. A live
play can't know its notes ahead, so it has no colours. The last button goes to one second before the next bad or miss, and
back to the first one after the last. Mistakes less than a second apart are one stop, goods only count in a replay without
any bad or miss, and a replay without mistakes doesn't have the button. Mods read the marks with
`phigrospp.replay.marks()` and add buttons to the player with `phigrospp.replay.button`: the
[Practice](https://github.com/ggmolly/phigrospp-practice) mod's one starts the song again
(`phigrospp.replay.takeover()`) as a practice of the mistakes nearest to where the replay was.
