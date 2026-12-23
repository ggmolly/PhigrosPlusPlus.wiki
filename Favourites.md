# Favourites

Favourites are the songs a player starred, one star per song whatever its level, so a song liked for its music stays
one entry and its level is picked when it's played. They're a built-in mod (`mods/favourites.lua`) and belong to the
player's profile on phigros.tools ([[phigros.tools]]), which keeps them the same in every game signed in to it and in
a browser.

## In the game

A small star sits over the top right corner of the song list's cover. Tapping it stars the selected song or takes its
star away: it's filled gold while the song is a favourite and an outline otherwise, and a toast says which song was
added or removed. Fan charts have the star too ([[Fan charts]]). Songs of other custom chapters have none, since
phigros.tools doesn't know them.

Favourites, in the song list's bar left of Random, slides in a page made like the song list with the starred songs,
the last starred first. Picking one shows its cover and, under it, its levels and the player's record on the level
picked. Tapping a level picks what Play starts, which is the song list's level when the song has it. Play starts the
song from any chapter, with the modifiers the player picked. A level the player hasn't unlocked shows a lock on its row
and its cover, as on the song list, and Play is off. The bar has room for one button, so Favourites
isn't shown in the Fan charts chapter, where Search takes it.

## Sync

The game keeps its copy in `phigros++/favourites`, the song ids one per line, so the stars show offline too. A change
is written there at once and queued in `phigros++/favourites-pending` (`+<id>` stars a song, `-<id>` takes its star
away), then sent with the profile's key as a signed request (`PUT /api/favourites`). phigros.tools answers the whole
list, which replaces the copy, with whatever is still queued applied on top. With nothing queued, the game asks for the
list (`POST /api/favourites`) each time the song list opens, so a star given in a browser shows there next time.

What changed while phigros.tools couldn't be reached stays queued, after a restart too, and goes the next time the
song list opens, in the order it was made. Only a change the server refuses as malformed (400) is dropped, since it
would be refused again. Without a profile the stars stay on the device and wait: signing in later adds them to the
profile's. Nothing of this touches the player's save.

## On phigros.tools

A browser signed in to the profile has a star on each song's page (`/charts/<id>`), and a Favourites switch among the
filters of the chart list (`/charts`) that keeps only the starred songs. It signs its changes with its own key, as it
does for Friends, and reads the list with its session cookie (`GET /api/favourites`), which updates by itself when a
game or another browser stars a song. A song starred in a newer game than the site knows waits there until the site has it, and a starred fan chart stays
on the profile without showing on the site, which lists the game's own songs: the game's page lists it on every
device that has downloaded it. The
server keeps a profile's favourites in its database (`web/server/favourites.ts`), 1000 at most, and takes 200 changes
per request.

## Shown to others

A profile's page shows its last starred songs under Favourites, and all of them at `/players/<id>/favourites`, whose
link preview is the card the Discord bot's `/favorites` draws: the 30 last starred, the last first. The player's own
Overview has a "Show on my profile" switch there, on until they turn it off (`PATCH /api/favourites` with
`{"hidden": true}`, signed): hidden favourites leave their page, its preview and the bot, and stay theirs in the game
and the browser.
