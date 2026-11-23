# Commands

`:` opens the command palette. It lists every command with what it does; as you type it
suggests command names, then their arguments from what aftercast knows: OBS scenes, audio
inputs and the sources in the scene on air, overlay names, setting keys with their current
values, and the values a setting takes. `↑↓` choose, `Tab` completes, `Enter` runs (or takes
the suggestion while a name is half typed). Names match regardless of case.

| Command | Does |
|---|---|
| `:cp <title>`, `:mark [label]`, `:note <text>` | Chapter, mark or private note, timed when Enter is pressed |
| `:scene <scene>` | Switch the OBS program scene |
| `:mute <input> [on\|off]`, `:unmute <input>` | Mute or unmute an OBS audio input (`:mute` alone toggles) |
| `:volume <input> <dB>` | Set an input's volume, e.g. `:volume Mic/Aux -6` |
| `:hide <source>`, `:show <source>` | Hide or show a source in the scene on air, e.g. `:hide Camera` |
| `:brb`, `:back`, `:privacy [on\|off]` | BRB and privacy |
| `:end [seconds\|now\|cancel]` | End the stream: the ending scene for a while (asks how long with `[stream] end_screen` on), then OBS stops streaming, recording and the virtual camera |
| `:set <setting> [value]` | Change any setting on the settings page, e.g. `:set stream.chapter_on_brb off`; without a value a switch flips and anything else shows its value |
| `:reset <setting>` | Back to the default |
| `:settings` | The settings page |
| `:sync`, `:finalize`, `:quest <title>`, `:say <text>` | Push the description, end, set the quest, chat as the channel |
| `:overlay <overlay> on\|off`, `:latency`, `:lat <n>` | Overlays and latency measurement |
| `:record start\|stop\|pause\|resume` | Control the OBS recording (refused when it makes no sense, e.g. a second start) |
| `:stream start\|stop` | Start or stop the OBS stream; stopping asks first |
| `:home`, `:reload`, `:help`, `:quit` | |

An empty palette offers your recent lines first (newest on top), and so does a command name
being typed; they are kept across sessions in `<home>\state\history` (last 100).

