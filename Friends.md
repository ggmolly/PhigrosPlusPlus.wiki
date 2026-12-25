# Friends

Friends are players of phigros.tools who see each other online and what they play, watch each other's plays live,
invite each other into rooms and challenge each other to beat a replay. They live on phigros.tools, so a player needs a profile there ([[phigros.tools]]).
They're a built-in mod (`mods/friends/`): `init.lua` talks to the server and follows the plays, `screen.lua` draws
the friends' screen.

That screen goes with the rooms': the tab with two people on the chapter screen opens the rooms, whose top bar reads
Rooms and Friends, and tapping one shows it. Tapping the avatar at the top right of the song list opens the friends
directly (without a profile the game slides the player's name out, as it always did). The two screens take turns: a room
just entered closes the friends, and the friends opened from a room hide it until they're closed.

- **Add a friend**, at the top right, takes a name and number (`Name#0042`): the bottom of the screen shows the
  player's own. The other player gets a request, and both are friends once it's accepted. In a room, tapping a
  player's row asks them the same way ([[Rooms]]).
- **Appear invisible**, a checkbox at the bottom right, hides the player: their friends see them offline whatever
  they do, while they still see their friends.
- **Allow spectating**, next to it, lets friends watch the player's plays, or not.

Under it are the challenges received and still open (below), the requests to answer, then the friends: those playing
first with their chart or the room without a password they sit in ("In <room>"), those online, those offline, and the
requests sent. Tapping a row plays a challenge or watches its replay, accepts or
declines a request, takes one back, removes a friend, watches their play, or joins their room as its
`phigrospp://room/<id>` link does. Both checkboxes are settings of the Phigros++ tab too, with "Tell me when a friend
comes online or leaves" and "Tell me when someone beats my best" (below).

## On phigros.tools

A browser signed in to the profile has a Friends tab on phigros.tools, next to Devices: the same list, with who is
online and what they play, a field to add a friend by name and number, and the requests to accept, decline or take
back. Under it are the challenges still open, sent and received, each with its score, chart and modifiers and a Watch
button opening its replay. Another player's page offers to add them, or says what they already are. The browser reads both
lists (`GET /api/friendships` and `GET /api/challenges`) with its session cookie and they update by themselves when a friend
comes online, leaves or starts a play, or a challenge is sent or settled. It signs its changes with its own key, as it does for
Devices (`PUT` and `DELETE /api/friendships`), under the same limits as the game, and the games of both players hear of each
change at once. A browser is not a game: it never shows online, and
watching a friend's play is in the game only.

## Toasts

A friend coming online or leaving, a request, a request accepted and an invitation to a room each show a toast
(`toast`, see [[Mod API]]) with the friend's avatar, name and number. The requests that came while the game was
closed are told together at launch ("2 pending friend requests"), and that toast opens the friends' screen. Nothing is told during a song: no toast shows
over one, and what friends did meanwhile is dropped, but for challenges (below), which wait for its end. Tapping a request's toast opens the friends' screen, tapping an
invitation's joins the room as its `phigrospp://room/<id>` link does.

Nobody fills someone else's screen. The game tells a player's request once, however often it's made again, a friend
coming and going once a minute and their invitations every 30 seconds, and a toast saying what another already says
isn't shown twice. The server holds what a player asks of others to a few times a minute (10 requests, 6
invitations, 30 removals and 30 plays followed: the game is told `slow` past them), and a player's friends hear how
they are every 2 seconds at most, so flipping Appear invisible or starting a song over and over reaches them at that
pace.

## Someone beats your best

When phigros.tools verifies a replay whose score passes the player's best on a chart (on the site's ranking of that
chart, counting all plays), the player gets a toast while their game is open: "Name#0042 beat your 0987654 on Song
IN". Tapping it downloads that replay and watches it in game, which needs the chart unlocked, as watching a friend
does. A best on a fan chart's leaderboard is told the same way ([[Fan charts]]). "Tell me when someone beats my best" picks from whom: Everyone (the default), Friends only, or None, and the game
tells the server its choice. Nothing is kept for a player whose game is closed, and a toast is never shown during a
song. A player who appears invisible beats nobody's best out loud, and an unlisted player's replays are only told to
their friends.

## Your points

The friends' socket also brings the player's points on phigros.tools and their rank by them ([[phigros.tools]]),
which the Profile tab of the settings shows under the RKS. When a verified replay or the records of an uploaded save
raise them, the result screen counts the rise up under the score ("+1,052 points · #5 → #1"). A rise heard once the
result screen is left, or in a menu, is a toast instead, louder for a climb in rank or the first place.

## Challenges

A player challenges a friend to beat one of their replays. The result screen of a play whose replay goes to
phigros.tools (a best, with Sync uploading replays) has a "Challenge a friend" button right of its retry button, and
the replays' page (the clock next to Play) has a trophy left of the bin for the player's own replays. Both open the
friends' screen showing the friends alone, and tapping one uploads the replay when it's on the device only, whatever
Sync uploads, then sends the challenge. A replay phigros.tools can't take is told in a toast, and nobody is challenged.
The server takes the challenge once it has the replay of that result from that player (`unsent` until it arrived,
`unverified` when its touches gave another result).
A fan chart's replay can be a challenge when it was played without modifiers, the only ones phigros.tools takes.

The friend hears of it once the worker verified the replay: right away while their game is open, at its next
connection otherwise. Their toast reads "Name#0042 challenges you: 0987654 on the IN of Song" (the total the modifiers
give) and waits for a menu, where it can be tapped. Tapping it plays the same chart, level, modifiers and seed
(`phigrospp.play`), or says the chart isn't unlocked and starts nothing, as rooms do. A fan chart the friend doesn't
have is offered from its site first, as rooms do too. That play's replay goes to
phigros.tools even when it's no best. A missed toast loses nothing: the challenges still open are the first rows of the
friends' screen ("Beat 0987654 on the IN of Song"), read when it opens (`POST /api/challenges`), and tapping one plays
it as the toast does or watches its replay. A challenge can't be played from a room, it waits there until the room is
left.

The friend's next verified play of that chart, level, modifiers and seed settles it, and both players hear how it went
while their game is open: "Name#0042 challenged you on Song IN: you beat it by 12,340" for the one challenged, "Name#0042
beat your challenge on Song IN by 12,340" (or fell short, or tied) for the one who sent it. A challenge expires after 7
days, a settled one is never offered again, and a friendship ending drops the challenges still open between the two.
Challenges stay between friends: a player who isn't one can't be sent any, and nothing of them shows anywhere else on
the site. The server holds them to 6 a minute (`slow` past that).

## Watching a friend

A play is streamed like a room's: twice a second the game sends the frames recorded since the last time
(`phigrospp.replay.chunk`). It only does when the player isn't invisible, allows spectating, isn't in a room (which
streams its plays itself) and has a friend online when the song starts, so a play nobody could watch costs no data.
A friend whose play can be watched shows in green, and Watch plays it in game a couple of seconds behind
(`phigrospp.replay.follow`), from its start when it's followed late. Like a play of a room, it needs the chart
unlocked in the game that watches, and a fan chart it doesn't have is offered from its site first. The cross leaves it.

## The socket

The game keeps one WebSocket to `wss://phigros.tools/api/friends` while it runs and has a profile
(`phigrospp.channel`), carrying JSON objects named by `t`. `web/server/friends.ts` is the other end, and the tables
below say what each means. It signs in like a room's socket, with `phigros.tools friends v1\0` before the nonce. A connection that
drops is made again after 5 seconds, then twice as long each time up to a minute, and the server keeps the player
online for 30 seconds: their friends see nothing of a short cut. What a play streamed meanwhile goes once it's back.
A second device of the same player takes the place of the first, which stays out until its friends' screen is opened.

| From the game | |
|---|---|
| `status` | How the player shows: `visible`, `spectating` (their plays may be watched), from whom they hear of their bests beaten (`rivals`: `everyone`, `friends` or `none`, which a game that doesn't say gets), and whether they hear of challenges (`challenges`, false for a game that doesn't say) |
| `add` | A `player` to ask or accept: an id, or a `Name#0042` |
| `remove` | Ends a friendship with a `player` id, declines their request or takes one back |
| `playing` | The `song` (the game's id) and `level` being played, an empty song for none. A fan chart goes with `file` (the SHA-512 of its file) and its `title` |
| `frames` | The play's frames since the last ones (`data`, a replay in base64) |
| `follow` | The friend (`player`) whose play to hear, `from` the part on, `""` for none |
| `invite` | Asks a friend (`player`) into the room this player sits in |
| `challenge` | Challenges a friend (`player`) with this player's replay of a result: its `song`, `level`, `mods` and `score`, and `file` for a fan chart's |

| From the server | |
|---|---|
| `hello`, `welcome` | The nonce to sign, then the player the key is, whether their play is still known, their `points` and their `rank` by them (null when unlisted or without points) |
| `points` | The player's `points` and `rank` moved, as in `welcome`, to a game of `protocol` 2 or more |
| `punishment` | A punishment of the player just started, as `/api/me`'s `punishment`, to a game of `protocol` 4 or more: the game shows its notice, and a ban then closes the socket with `banned` |
| `friends` | The whole list at each change: each `player`, their `state` (`friend`, `incoming`, `outgoing`), and for a friend who shows whether they're `online`, what they're `playing`, whether it can be watched (`watch`) and the `room` without a password they sit in (`id`, `name`) |
| `frames` | A `player` id and their `data`, to those who follow them |
| `invite` | The `player` inviting, the `room`'s id and its `name` |
| `beaten` | The `player` whose verified replay (`replay`, its sha256) of a `song` and `level` scored `score`, past this player's best `was`. A fan chart's comes with its `file` and `title` |
| `challenge` | The `player` challenging, their verified `replay` of a `song` and `level` with its `mods`, `seed` and `score`, and for a fan chart its `file` and `title` |
| `profile` | The player's profile changed elsewhere (`id`, `name`, `number`, `intro`), to a game of `protocol` 1 or more ([[phigros.tools]]) |
| `settled` | A challenge settled: the other `player`, the `song`, `level`, the challenge's `score`, the `result` of the play settling it, and whether this player `sent` it, with the `title` of a fan chart |
| `error` | `unknown`, `self` or `full` for a friend refused, `unsent` or `unverified` for a challenge refused, `slow` past a limit, `elsewhere`, `no-profile`, `auth` or `banned` (to a game of `protocol` 3 or more) |

Who asked whom is kept in the server's database (`friends`: a row per request, two players are friends once both
asked), and so are the challenges until they expire (`challenges`: who sent which replay to whom, in `replay` or in `fan` for a fan chart's, whether they heard
of it, and the score that settled it). Who is online, what they play and their streams live in its memory (a restart
hands them to the next server through Dragonfly, as if every game had dropped its connection), and so does whose replays they hear of: a
best beaten while a player's game is closed is never told. The worker that verifies replays tells the server through
the broker's live events (`server/worker.ts`, `server/live.ts`), which no page of the site hears, as it does whose
points moved, and settles the
challenges a play beats or falls short of (`server/challenges.ts`).
