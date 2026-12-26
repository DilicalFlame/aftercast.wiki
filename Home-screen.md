# Home

Running `aftercast <link>` opens Home first, and nothing lasting or public happens until you
start: a new session is a draft. Its folder exists so everything can be tried, but no episode
number is used up, it is not the "last session", the description is not pushed, keys are not
recorded and the bot does not answer (chat is read and shown). `Enter` starts it (or resumes
an existing one); `q` before that quits and a new draft is deleted, leaving everything as it
was. OBS changes you make from Home (recording, mute) are real, because you asked for them.
Headless runs (`--no-tui`) start at once, as before. In a rehearse the simulated broadcast
stays "upcoming" and the demo chat waits until you start, so Home is the moment before going
live there too. The palette (`:`) and settings (`,`) open over Home and return to it.

With `obs.record_into_session` (on by default, Settings › OBS), OBS records into the session's
`media` folder while aftercast runs, so the master lives with the session instead of your
Videos folder; OBS's own folder is put back when aftercast exits (needs OBS 30.2 or newer).
Quitting a draft while OBS records stops the recording first, then deletes the draft with it.

Home fills the screen (the status bar would only repeat it). Each check that needs you shows
its fix, with a key where aftercast can do it (`R`, `S`, `M`); meters are green, amber from
-12 dB, red from -3 dB, so you can talk and watch your mic before going live.

Top right of Home: big `Start` (or `Resume`) and `Quit` buttons, pressed with `s` and `q`
from anywhere on the page; a `DRAFT` tag sits under the episode. Below, cards you act on have rounded borders (**Checks**,
**Mixer**, **Sources**); information you only read has none (**Status**, **Session**,
**Devices**, in the tabs layout). A red play button sits top left. The Mixer and Sources show one scene at a time: the Mixer that scene's audio (its
own sources with audio plus OBS's global devices) with level, volume and mute, Sources its
sources with show/hide.

| Layout | Arrangement |
|---|---|
| `columns` (default) | Checks (what needs you) across the top; Sources beside the Mixer, each with the scenes as tabs in its top border (shortest unique names, `●` on air) |
| `tabs` | Checks (failing, then passing) beside Status, Devices (the mic and camera hardware, as OBS names them), and Session · Mixer · Sources, the last two beside a list of every scene; `[` `]` switch tabs |

Choose one in Settings › Display › Home layout (`tui.home_layout`) or switch with `v`.

| Key | On Home |
|---|---|
| `1` `2` `3` | Straight to a card (columns) or a tab (tabs), as numbered on screen |
| `s` / `q` | Start (or resume) / quit |
| `Tab` / `Shift+Tab` | Next / previous card |
| `j/k` | Move inside the card, wrapping |
| `Ctrl+j/k`, `Ctrl`+arrows | Previous / next scene in the Mixer and Sources |
| `Enter`, `Space` | Do it (start, quit, record, mute, hide…); the card's border says what |
| `h/l` | Volume -1 / +1 dB; hide / show |
| `R` `S` `M` (uppercase) | Start recording, start streaming, mute the mic |
| `,` `:` | Settings, palette (both return to Home) |
| `Esc`, `0` | Dashboard, once started |

Levels are asked of OBS only while Home is open.

Mutes and source changes are logged as `obs.mute` and `obs.source` events, whether made from
aftercast or in OBS.

Global hotkeys work while another app (your editor) has focus: `Ctrl+Alt+M` mark,
`Ctrl+Alt+C` checkpoint, `Ctrl+Alt+B` BRB, `Ctrl+Alt+P` privacy. Configure them in
`[hotkeys]`.

## Screenshots

![Home, columns layout](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/home-columns.png)

![Home, tabs layout](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/home-tabs.png)
