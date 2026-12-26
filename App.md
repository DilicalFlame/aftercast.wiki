# The app

![Home](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-home.jpg)

Everything aftercast does, in one window. [Download the installer](https://github.com/DilicalFlame/aftercast/releases/latest): it puts in the app and the `aftercast` command together. The first time, a welcome page asks for a folder and helps with OBS and YouTube; each step can be left for later.

## Tabs

Home is always the first tab. A project, a stream, the library and the settings each open in a tab of their own, and they come back after an update.

| Tab | What it is for | Guide |
|---|---|---|
| Home | The last project, going live, recording, a new project | [[Projects]] |
| Go live | The checks before a stream, then the stream itself | [[Usage]] |
| Record | The same for a recording | [[Recording]] |
| Rehearsal | A pretend stream, from the three dots on Go live | [[Rehearse]] |
| Player | What goes out now, with going back in it | |
| Overlays | Scenes and overlays, moved and styled on the picture | [[Overlays]] |
| A project | The words, the timeline, shorts, motion, export | [[Editor]] |
| Library | Pictures, videos and sounds | [[Asset library]] |
| Past sessions | Everything made, and a search over what was said | |
| Settings | Every setting, with a search | [[Settings]] |

Closing the window does not end a stream or a recording. Open the app again, or a terminal, and it is still there.

![On air](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-live.jpg)

## Links

Every place has a link, for a note, a script or a Stream Deck button. `aftercast open --list` shows them all.

```powershell
aftercast open live
aftercast open "editor/latest/spelling?t=84"     # the newest project, a panel, a moment in it
start aftercast://overlays/Code                  # the same, from anywhere in Windows
```

A link only opens a place. It never starts, changes or deletes anything.

## Newer versions

The app finds and downloads them by itself and puts one in when you press **Update**, never during a stream, a recording or an export. Turn the looking off in Settings, This computer. Step by step: [How Aftercast updates itself](https://github.com/DilicalFlame/aftercast/blob/main/docs/updates.md).

## With the terminal

The terminal app ([[Usage]]) and the window use the same sessions, settings and keys. A stream started in one shows up in the other.
