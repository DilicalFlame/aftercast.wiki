# The app

![Home](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-home.jpg)

Everything aftercast does, in one window.

## Install it

Windows 11. [Download the installer](https://github.com/DilicalFlame/aftercast/releases/latest) and run it: it puts in the app and the `aftercast` command together, for you only, without an administrator. It is not signed with a paid certificate yet, so Windows may ask once: choose **More info**, then **Run anyway**.

The first time, a welcome page goes through four things. Each can be left for later, and **Settings, This computer, The first steps** brings the page back.

| Step | What it needs |
|---|---|
| Connect OBS | OBS open, with its WebSocket server on. Only to stream or record |
| Sign in to YouTube | A Google key of your own ([[Setup]]). Only to go live |
| Microphone and camera | They are read from OBS |
| Get the listening tools | A few GB, once. They write down your words on this computer |

To have the words written by Groq instead, add a key in **Settings, Keys and privacy**.

Your projects, settings and library go into `aftercast` in your user folder. To keep them elsewhere, see [[Setup]].

## Tabs

Home is always the first tab. A project, a stream, the library and the settings each open in a tab of their own, and they come back after an update.

| Tab | What it is for | Guide |
|---|---|---|
| Home | The last project, going live, recording, a new project | [[Projects]] |
| Go live | The checks before a stream, then the stream itself | [[Usage]] |
| Record | The same for a recording | [[Recording]] |
| Rehearsal | A pretend stream, from the three dots on Go live | [[Rehearse]] |
| Player | What goes out now. To go back in it, OBS has to record as Fragmented MP4 (OBS Settings, Output, Recording) | |
| Overlays | Scenes and overlays, moved and styled on the picture | [[Overlays]] |
| A project | The words, the timeline, shorts, motion, export | [[Editor]] |
| Library | Pictures, videos and sounds | [[Asset library]] |
| Past sessions | Everything made, and a search over what was said | |
| Settings | Every setting, with a search | [[Settings]] |

Closing the window does not end a stream or a recording. Open the app again, or a terminal, and it is still there.

![On air](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-live.jpg)

## Getting around

`Ctrl K` finds anything: a page, a project, or a sentence someone said in a session. `Ctrl T` opens a tab, `Ctrl W` closes it, `Ctrl Tab` goes to the next. Right click a tab, a project or nearly anything else for what can be done with it.

The line between two parts of a page can be dragged to size them; a double click gives the first size back. The window opens where you left it.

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
