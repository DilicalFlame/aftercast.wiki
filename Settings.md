# Settings

`,` opens the settings page: sections on the left (Display, Stream, YouTube, Chat bot, OBS,
OBS live, Capture, After the stream), their settings on the right, each with a switch, a `‹ choice ›`,
a number or a text value, and below the selected one what it does, its default and when a
change applies (now, after a restart, next session or next post-processing).

| Key | Action |
|---|---|
| `j/k` | Move |
| `Space` / `Enter` | Flip a switch, next choice, or edit a number or text |
| `h/l` | Switch off/on, previous/next choice, step a number |
| `Tab`, `1`-`8` | Next section, jump to a section |
| `/` | Search every setting by name, key or description |
| `r` | Reset to the default |
| `Esc` | Close (first clears a search) |

Every change is written to `aftercast.toml` at once, keeping your comments and layout (a
value the config would reject is refused and the file is left alone), then reloaded. A `•`
marks settings that differ from the default, and sections show how many do. The page covers
the settings that make sense mid-stream; the rest (paths, secrets, templates, hotkeys) stay in
the file. Display settings live in `[tui]`: `wrap_lines`, `animations` (off keeps the screen
still) and `name_colors`.

OBS live lists what OBS has right now, kept in step with OBS: every audio input with its
volume and a mute switch (`Space` mutes, `h/l` change the volume by 1 dB, `r` sets 0 dB), and
the sources of every scene with a show/hide switch (`●` marks the scene on air). Changes go
straight to OBS. A muted mic also shows as MIC MUTED in the status bar, whoever muted it.

## Screenshots

![Settings](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/settings.png)

In [[App|the app]] every setting has its own page, and a search finds it:

![Settings in the app](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-settings.jpg)
