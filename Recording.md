# Recording: `aftercast record`

In [[App|the app]], press **Record** on Home. In the terminal it is the same terminal app, scenes, chapters, key capture and `post` as a stream, with OBS only
recording. Nothing is streamed and YouTube is not used.

```powershell
aftercast record                 # in the series used last
aftercast --series rdd record
```

Plain `aftercast` offers it in its start menu too. `s` on Home counts down (`[record]
countdown_s`), then starts the session and the recording together.

| Key | What it does |
|---|---|
| `space` | Pause or resume the recording |
| `x` | The last `[record] retake_s` seconds (10) were a bad take |
| `X` | Bad take since the last mark or chapter |
| `b` / `p` | BRB / privacy: the recording pauses until both are off |
| `o` | Edit `outline.md`, the planned chapters; `Enter` on one in the Outline pane starts it |
| `s` | Stop; the saved screen then offers `p` (post) and `e` (the editor) |

The status bar shows the recorded time (pauses left out), the file size, free disk space and
dropped frames, and warns when the mic is muted or silent for `[record] silent_mic_s`
seconds. The Takes pane lists marks, notes and retakes. `post` cuts every retake from the
edit (`aftercast edit undo` puts one back). Chapter times count the recording, pauses left
out.

![A recording in the app](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-recording.jpg)
