# Chat and bot

Chat arrives over YouTube's streaming API: 5 quota units per connection, not per message.
YouTube ends the connection about every 10 s, so while chat is quiet aftercast waits 10, 20,
then up to `youtube.chat_idle_max_s` (30) seconds before reconnecting, and reconnects at once
while chat is busy or `:latency` runs. That keeps a 5-hour stream around 2,000 to 3,000 units
instead of about 8,500; the first message after a quiet stretch can show up to 30 s later.
Mod commands use the time YouTube says the message was sent, so a late arrival does not move
their chapters or marks.
Commands start with `!`:

| Command | Who | Does |
|---|---|---|
| `!q <question>` | anyone | adds to the Inbox (one open question each) |
| `!quest`, `!uptime`, `!lurk` | anyone | toast on the overlay |
| `!chapters`, `!help` | anyone | chat reply |
| your `[bot.commands]` (`!links`, ...) | anyone | reply as configured |
| `!brb`, `!back` | mods | BRB on/off |
| `!chapter <title>`, `!mark [label]` | mods | chapter / mark, moved back by the stream latency |
| `!lat <n>`, `!title <text>` | you | latency sample / new title (asks in the TUI) |

"You" is your streaming channel plus any channel listed in `bot.owner_accounts`, such as a
second account on your phone. Mods are the moderators you add on YouTube (click a name in
chat, "Add moderator"); aftercast reads that from each message.

Chat replies cost 20 units each and are capped by `bot.max_chat_replies_per_hour`; past the
cap they go to the toast overlay.

## Latency

Viewers see the stream late (seconds, or minutes on a slow uplink), so a mod's `!chapter`
refers to the past. `:latency` puts a counter on the `latency` overlay; watch the stream on
your phone and type `!lat <number you see>` in chat (or `:lat <n>` in the palette), up to
three times. The result is stored in the session and shown as `lat` in the status bar.
The measurement gets its own "Latency check" chapter, and when it ends (third sample or
`:latency` again) a chapter returns to the title you were on, so viewers can skip it
(`stream.chapter_on_latency = false` turns this off). Breaks work the same way: `b` starts a
"Break" chapter and coming back returns to the chapter you were in
(`stream.chapter_on_brb = false` turns this off).

## The session README

Each session folder (`<home>\sessions\YYYY\<date>_epNNN\`) gets a `README.md` copied from
your seed template. It is yours: edit it during the stream and aftercast re-renders the
YouTube description on every save, including the chapter list. Templates use
`{{ variable }}` syntax. The description is pushed at stream start, at the end
(`:finalize`) and whenever you press `s` then `Enter`.

## Screenshots

![Description preview](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/description-preview.png)

![README in Neovim](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/readme-edit.png)
