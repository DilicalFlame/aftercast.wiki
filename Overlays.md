# Overlays

In OBS add a **Browser** source per overlay you want, 1920x1080, URL
`http://127.0.0.1:7878/overlay/<name>`. OBS can start before or after aftercast: when
aftercast connects to OBS it refreshes these sources, so a page that failed to load recovers.

| Overlay | Shows |
|---|---|
| `now` | current quest and live timer |
| `question` | the viewer question you put on screen |
| `toast` | short bot notices ("question received", `!uptime`, ...) |
| `brb` | "Be right back" card with a timer |
| `latency` | the counter used by `:latency` |
| `chapters` | the latest chapter title |
| `keys` | what you type (last 24 characters); shortcuts and keys that type nothing as key chips (`Ctrl` `S`, `←`, `Shift` `→`, `Enter`, `Esc`, `F5`) |
| `captions` | live captions of what you say (needs `[captions]`, below) |
| `starting` | the starting screen: your picture (`[overlay] avatar`, a file in `<home>\overlays`), "Stream Starting" and a clock counting up; put it in the `Starting Soon` scene |

With `[stream] starting_screen` on, Go Live opens on the starting scene and the TUI shows a
Starting Soon banner; Enter moves on to the main scene (`[obs.scenes] main`).

**Live captions.** Set `[captions] enabled = true` and `device` to your microphone's name
(`ffmpeg -list_devices true -f dshow -i dummy` lists them). aftercast then runs
faster-whisper (from `aftercast setup`) on the microphone the way
[WhisperLive](https://github.com/collabora/WhisperLive) does: words appear as you speak and a
line settles about a second after you stop. Lines also go to `captions.jsonl` in the
session. Nothing is captioned before the session starts or in privacy mode. Problems are
logged to `<home>\logs\captions.log`. Captions and the stream delay below can be changed
mid-stream on the settings page (`,`), in the Captions section, applied at once.

Captions still trail your voice a little. `[stream] delay_ms` (up to 500) makes OBS show
your cameras, screen captures and audio that much later (a Render Delay filter named
`aftercast delay` on each video source, and the audio sync offset on each audio source),
while captions go out at once, so they land on the words. Every other overlay and scene
switch waits as long to stay with the picture; turning privacy on stays instant, turning
it off waits. Recording anchors move back by the delay so `post` still lines up. aftercast
removes the filters and offsets when it exits (and after a crash, on the next start). Each
filter keeps up to 500 ms of frames in video memory. Scene switches made in OBS itself are
not delayed.

Pages are transparent and reconnect by themselves when aftercast restarts. Every overlay is a
plugin built into aftercast (`crates/ac-server/plugins/<name>`; the toast overlay is a user plugin, `examples/user-plugins/toast`). To change one, install a plugin
of the same id over it (`aftercast plugin add`; `plugin remove` brings the built-in back), or add
a skin as a style sheet in `<home>\overlays\skins\<overlay>\<skin>.css`. Theme colors and fonts
come from `[overlay]`. Other files in `<home>\overlays` (images, fonts, videos) are served at
`/overlay/assets/<file>`.

**Overlay plugins.** Anyone can add an overlay: `aftercast overlay new goal-bar` writes a project
(plain HTML/CSS/JS, or `--template svelte`), `aftercast plugin add <folder | .zip | git-url | id>`
installs one, and it shows up in the editor next to the built-in overlays with its own settings
form, skins, movable parts and sample data. Packages can be signed (`plugin keygen`, `plugin pack
--sign`) and listed in a registry (`[plugin_registry]`, `plugin search`). See [docs/plugins](https://github.com/DilicalFlame/aftercast/blob/main/docs/plugins/README.md).

The **status bar** (`/overlay/status`, add it as a Browser source like the others) is a thin
bar; its height is its frame's height. Now, BRB, latency, chapters and toast can **dock** in it,
and so can any plugin that asks to (see below). Docking is `dock = true`, or the switch in the editor: they give up their own frame and share the bar as
segments, each wearing its own overlay's skin (select a docked overlay and the strip under the
video offers its status bar looks); the bar itself only has a color and opacity. A docked overlay
whose source is switched off in the scene on air leaves the bar. **Hide while these show** (`hide_when = ["question"]`) fades an overlay out while any
of the picked overlays is on screen, e.g. keys while a question shows.

**Status bar options** (`[overlay.bar]`, also in the editor when the bar is selected): `order`
of the docked segments, `animate` (they slide in and out, a changed value flashes) and
`marquee` (they scroll left forever like a ticker, `speed` in px/s).

**Dockable plugins.** A plugin whose `overlay.toml` has a `[dock]` section (`label = "Time"`, up to
12 letters, digits, spaces and `-`) can sit in the status bar as a segment, like the built-in ones:
the editor offers it the same "Show in the status bar" switch (saved as `[plugins.<id>] dock =
true`, plus `pin` for the ticker). In the bar the plugin's page is loaded with `?seg`
(`ac.seg` is `true`) and draws only its value; the bar adds the label and sizes the segment to
the page. `examples/user-plugins/clock` is one: the date and time as `DD/MM/YYYY hh:mm:ss`,
redrawn every 5 seconds (`aftercast plugin add examples/user-plugins/clock`); its settings have a
switch to drop the word "Time" so the bar shows just the date and time (any plugin gets that
switch by declaring a `bool` param named `dock_label`). It replaces the old
built-in "Show the time" option, which is gone (`extras = ["clock"]` in an old config is ignored).
`examples/user-plugins/welcome` greets each viewer on their first message of a stream ("Welcome,
name, thanks for joining!") for a few seconds, queued if several arrive together, centered in the
status bar when docked. Its settings: the message (`{name}`), a different "welcome back" message
for people who chatted on an earlier stream (aftercast remembers channel ids in
`state/chatters.txt`; delete it to forget them), seconds on screen, animation, skipping the owner,
moderators, supporters or listed bots (Nightbot). It can't greet silent viewers or new channel
subscribers: YouTube's chat doesn't announce them.
`examples/user-plugins/awake` is a counter that docks as `AWAKE 19h 42m`: it counts from a time you
set (`07:00` means the last time the clock showed 07:00, or a full `2026-12-18 07:00`), from when
this computer started (desktop uptime) or from when the stream went live. It has five formats,
days after 24 hours, a prefix and suffix, an option to turn red after N hours, and how often it
redraws (seconds).
`examples/user-plugins/sleep` and `duck` let viewers play along with chat commands. Add silent
commands to `[bot.commands]` (`sleep = { text = "", reply = "overlay" }`, `duck = ...`): no text
means nothing is said in chat, the command still counts and still obeys the bot's cooldowns.
Sleep shows `SLEEP told 5×` (the count is kept by aftercast, since the run started); Duck shows a
duck that hops and says "quack!" for a few seconds when someone uses `!duck`.
Details for authors: [docs/plugins/editor.md](https://github.com/DilicalFlame/aftercast/blob/main/docs/plugins/editor.md#docking-in-the-status-bar).

**Super Chat alert** (`/overlay/alert`, another Browser source): every Super Chat and
membership plays an animation in the alert's frame, with sound effects. Skins: `dino` (a
Chrome dino jumps over the words of "viewer donated 500", then grabs a coin), `pacman` (eats
the sentence, a ghost behind), `moonwalk` (a dancer moonwalks along the frame's bottom edge:
put that edge on the top of your facecam), `coins` (the amount bounces in and bursts into
coins) and `neon` (a sign powers on). Everything is drawn and synthesized in code, no files.
The editor's **Play alert** and **Play sound** buttons try one; `[overlay.sound]` (`enabled`,
`volume`) sets the sound. The alert's audio goes through OBS (tick "Control audio via OBS" on
its Browser source); a rehearsal plays the same effects for a Super Chat
(the speaker button in its chat turns that off). Pair it with `hide_when = ["alert"]` on the
status bar to let the alert take over the bar's place.

The coin shower throws one coin for every 10 of the amount (at least 5, at most 250).

**Sound** is files, nothing is made in code. A sound folder (`[overlay.sound] skin`, default
`default`, or the select in the editor's alert panel) is a folder in
`<home>\overlays\sounds\<name>\`; the alert plays the file named after its animation once
when it starts: `dino`, `pacman`, `moonwalk`, `coins` or `neon` (wav, mp3, ogg, flac or m4a),
else `alert`. The alert and the BRB each have a Play sound switch in the editor (`mute = true`
per overlay in the TOML).

**Be right back** shows the music that plays, the time away and your UPI QR code. Music is a
playlist: a folder in `<home>\overlays\playlists\<name>\` of audio files (mp3, ogg, opus, wav,
flac, m4a), played shuffled in a loop while the BRB is on; pick it in the editor (`playlist =
"name"` on `[overlay.brb]`). Each track shows its album card (the picture in the file's tags, else
`<track>.jpg`/`.png` or `cover.jpg`/`.png` in the folder), its title, artist and album from the
tags, and bars that move with the sound. The QR code is made from `[vars.support] upi` (the
overlay picture, `[overlay] avatar`, sits in its middle; its dots are round and the finder eyes
use the overlay accent color) and is also at `/overlay/upi.svg`. Without a playlist or without a
UPI id that half is left out. A `brb.html` of your own in `<home>\overlays` replaces this
screen.

**Skins keep their own frames.** Position, size, rotation, alignment and background are saved per
skin (`[overlay.<name>.skins.<skin>]`), so scaling the coin shower leaves the other alert
animations as they are; the editor reads and writes the frame of the skin being worn.

**Desktop notifications** (`[notify]`, also in the TUI settings under Chat bot): every Super Chat,
Super Sticker and membership pops up a native Windows notification, even while another app has
focus: the amount (or "New member") in bold, who wrote what under it, the aftercast mark on the
left, and Windows' notification sound (`sound = false` for silence, `supporters = false` for
none). aftercast registers its name and icon for notifications under your user the first time one
shows. Windows still decides whether a banner is shown: Focus assist or Do not disturb hold it
back (the notification then waits in the notification center), and a fullscreen game or
presentation may too. Set `AFTERCAST_NO_TOAST=1` to turn them off for a run.

**Facecam out of the way:** with `[obs.facecam] enabled = true` the camera source (`source`,
default `Video Capture Device`) hides in OBS while the mouse pointer is over its place on the
screen and comes back `return_ms` after the pointer left, so you can read what is under it.
With `auto = true` (the default) aftercast asks OBS where the camera is, in the scene on air,
every second, so it can sit elsewhere in each scene (position, size, alignment, bounding box
and crop are taken into account; rotation is not). `x`, `y`, `width`, `height` on the
1920x1080 canvas are the fallback until OBS answers, or when `auto` is off; `margin` is added
around the camera either way.

Which screen the pointer is measured on follows the scene too: aftercast looks up the display
capture in the scene on air, matches its monitor to a Windows screen, and measures the pointer
on that screen only (a pointer on another screen never hides the camera). With several
screens you can pin it with `monitor = 2` (the number Windows Settings shows; 0 is automatic).
Without a display capture in the scene it uses the primary screen. Set it in the TUI settings under OBS, Facecam. Typing position is
not used: terminals and editors do not expose their caret.

The status bar, docking and hide-while settings are in the TUI settings too, next to each
overlay's frame (hide-while takes comma separated names).

Under the video, **skins** switch how an overlay looks: Neovim, Clean, Broadcast, Glass and
Minimal are built in for every overlay. Hover a skin to preview it on the canvas, click to wear it. With
nothing selected the strip shows skin packs, worn by every overlay without its own skin
(`[overlay] skin`). Your own skins are stylesheets in
`<home>\overlays\skins\<overlay>\<name>.css`; they show up in the strip and reload in OBS
when saved.

![The overlay editor in the app](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-overlays.jpg)
