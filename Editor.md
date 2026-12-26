# The editor

A project opens in its own tab in [[the app|App]]: press it on Home, or from a terminal:

```powershell
aftercast editor                 # Home, with every project
aftercast editor latest          # open one: a folder name, an episode or `latest`
```

![The editor](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-editor.jpg)

## Projects

Every episode of every series is on Home, streams and recordings included. Filter by series,
make a new project in any series or a new one, or drop a file on the window.

## Prepare

Choose the steps that run and where they run: clean voice, the words (this computer or Groq),
names and terms, feeling, tone of voice. Each shows whether it is done, next or out of date. Add more
recordings here; they play in the order added. The choices are kept for the series, in
`templates/<slug>/post.toml`.

![Prepare](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-prepare.jpg)

## Video

The words, a line per sentence, beside the picture and over the timeline. Click a word to hear
from there, cut or restore a line, give a pause its own rule, or rewrite a line.

| Panel | Does |
|---|---|
| Add | Pictures, videos, sounds, titles and shapes for the timeline |
| Words | The transcript |
| Check | Retakes and false starts it found, one at a time: hear, keep or cut |
| Pauses | Keep as recorded, shorten or speed up; the longest pauses listed |
| Spelling | Words that look wrong or misheard, with corrections |
| Board | The scenes of the [[Storyboard]]: plan, find pictures, preview |
| Layers | What lies over the picture |
| Chapters | Add, move and rename; the description and what YouTube gets |
| Claude | Your own Claude Code, working on this project (see [[Claude and MCP]]) |
| History | Everything done to the edit |

![What was said twice](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-check.jpg)

A recording without a picture opens the same way, with its cover in the middle:

![A project with sound only](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-sound.jpg)

| Key | Action |
|---|---|
| `Space` | Play and pause |
| `,` `.` | One frame back, one frame on |
| `F` | The player fills the screen; `F` or `Esc` leaves |
| `Ctrl Z` | Undo anything done to the edit |
| `M` | Mark this spot, with a note |
| `[` `]` | Set the ends of the selection at the playhead |
| `X` | Cut |

The rest are in Settings, Shortcuts. Right click a word, line, pause or clip for its menu. The
wheel moves along the timeline and `Ctrl` with the wheel zooms.

Drag the line between two parts to size them: the panels, the right side, the timeline. A double
click on it gives the first size back.

The cutting rules are on [[Editing]]; the app and `aftercast edit` work on the same undoable
edits. **Export**, the last panel at the left, makes the file in `out/`.

## The other views

- **Shorts**: shorts and clips ([[Video]])
- **Motion**: animations ([[Motion]])
