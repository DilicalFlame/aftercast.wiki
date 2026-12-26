# CLI reference

Every `aftercast` command, what it is for and its options. `aftercast <command> --help` prints
the same in the terminal. The commands typed inside the TUI (`:scene`, `:mark`, ...) are on
[[Commands]].

**On this page:** [Options every command takes](#options-every-command-takes) ·
[Naming a session](#naming-a-session) · [Start and set up](#start-and-set-up) ·
[Sessions and series](#sessions-and-series) · [Projects](#projects) ·
[After the stream](#after-the-stream) · [Editing](#editing) ·
[Search](#search) · [Templates and the description](#templates-and-the-description) ·
[Overlays and plugins](#overlays-and-plugins) · [Claude and the shell](#claude-and-the-shell)

## Options every command takes

| Option | Does |
|---|---|
| `--home <PATH>` | The home folder. Default: `AFTERCAST_HOME` (set once with `setx AFTERCAST_HOME P:\Streams`) |
| `--config <PATH>` | The config file. Default: `<home>\aftercast.toml` |
| `-v`, `-vv` | More logging |
| `--mock <FIXTURE_DIR>` | Canned YouTube, OBS and chat instead of the network (for tests and demos) |
| `-h`, `--help` | Help for the command; `-V` prints the version |

## Naming a session

Where a command takes `[SESSION]` (or `--session`, `--project`), any of these work:

- the folder name, e.g. `2026-12-05_saturday-diaries-ep001`
- the episode number, e.g. `42`
- `rehearse` for the rehearse session
- a path to the folder

Leave it out and the command uses the latest session of the current series (see
[`series use`](#aftercast-series)), or the latest session anywhere.

## Start and set up

### `aftercast`

```text
aftercast [LINK] [--series <SERIES>] [--no-tui] [--script <FILE>] [--allow-ended]
```

The live companion. With a stream link it starts, or resumes, the session for that stream in
the TUI ([[Usage]]). Without one, in a terminal, it asks first: **Start a livestream** or
**Create a project**, then which series (the one used last is selected, typing searches). See
[[Projects]].

| Option | Does |
|---|---|
| `LINK` | `youtube.com/live/ID`, `youtu.be/ID`, `watch?v=ID`, a Studio link, or the 11-character id |
| `--series <SERIES>` | Series for a new session (slug, short or full name); skips the start menu |
| `--no-tui` | Run without the TUI; commands come from `--script` or stdin |
| `--script <FILE>` | Commands for `--no-tui`, one a line, e.g. `+5s checkpoint "Parser"` |
| `--allow-ended` | Accept a broadcast that already ended, to finalize it after the fact |

```powershell
aftercast https://www.youtube.com/live/VIDEO_ID
aftercast                       # start menu
aftercast --series rdd          # straight to a livestream in the rdd series
```

### `aftercast init`

Creates the home folder: `aftercast.toml`, templates and state folders. Run it once ([[Setup]]).

```powershell
aftercast init --home P:\Streams
```

### `aftercast setup`

Installs the local models under `<home>\tools` with [uv](https://docs.astral.sh/uv/): Python,
faster-whisper and its CUDA libraries, the Whisper model, OCR, and, depending on the config,
the correction model (`post.correct`, `post.emotion`), the voice separation models
(`post.clean`) and the tone of voice model (`post.voice`). Rerun it after changing any of
these settings; what is already there is kept. Log: `<home>\logs\setup.log`.

### `aftercast doctor`

Checks the config, ffmpeg, the transcriber and CUDA, OCR, the correction model, voice
separation (`cleaner`), the clock, the keyring and OBS, one line each. Run it after `setup`
and whenever something does not work.

### `aftercast auth`

| Command | Does |
|---|---|
| `auth login` | Sign in to YouTube in the browser (needs your Google Cloud client, see [[Setup]]) |
| `auth status` | The channel signed in, and today's quota |
| `auth logout` | Delete the sign-in token |
| `auth obs` | Store the obs-websocket password (read from stdin) in the OS keyring |

### `aftercast rehearse`

Practice with the real OBS and overlays but no YouTube broadcast: a demo chat, and overlay
files reload in OBS when saved. Its episodes go to the `rehearse` series. See [[Rehearse]].

### `aftercast record`

Record with OBS, without streaming. See [[Recording]].

### `aftercast move-home <TO>`

Rename or move the home folder; paths inside, `AFTERCAST_HOME` and the shell hook follow.

## Sessions and series

### `aftercast sessions`

Lists the sessions newest first: series, status, length and how far `post` and `render` got.

| Option | Does |
|---|---|
| `--series <SERIES>` | Only this series |
| `--since <DAY>`, `--until <DAY>` | A date range: `2026-11-20`, `7d`, `2w` |
| `--status <STATUS>` | `created`, `live`, `ended`, `finalized` or `posted` |
| `--all` | Include rehearse sessions |
| `--json` | JSON instead of a table |

### `aftercast series`

Series are playlists of numbered episodes, each with its own templates and numbering.

| Command | Does |
|---|---|
| `series` or `series list [--json]` | The series; the current one is starred |
| `series new <NAME> [--short IDD] [--prefix <p>] [--keep-current]` | Make a series and switch to it. `--short` defaults to the initials, `--prefix` (the folder name before the episode number) to `<slug>-ep` |
| `series use <SERIES>` | The series commands use when none is named |
| `series prune <SERIES> [--drop] [-y]` | Delete every episode of a series from disk and start its numbering over; `--drop` forgets the series too |

```powershell
aftercast series new "Saturday Diaries" --short SD
aftercast series use rdd
```

### `aftercast rm`

```text
aftercast rm <SESSION> [-y]
```

Deletes one episode's folder from disk, after asking (`-y` does not ask). Videos on YouTube
stay.

### `aftercast mv <SESSION> <SERIES>`

Move an episode to another series: renumbered and its folder renamed.

### `aftercast chapter`

`list` (default), `add --at <time> <title>`, `move --at <time> <id>`, `rename`, `rm`. Times are
seconds or `1:02:03` in the recording. `--session` picks the session.

## Projects

### `aftercast project`

A project is an episode made from your own video or audio files instead of a stream. See
[[Projects]].

| Command | Does |
|---|---|
| `project new [FILES]... [--title <T>] [--series <S>] [--language hi] [--whisper-model large-v3]` | Make a project as the next episode of a series. Files are used in order and stay where they are. `--language` and `--whisper-model` are kept for every `post` of it |
| `project add <FILES>... [--project <SESSION>]` | Add files to a project (default: the last one) |

```powershell
aftercast project new "C:\Rec\diary 08.mp3" --title "Saturday Diaries 08" --series saturday-diaries --language hi --whisper-model large-v3
aftercast project add outro.wav
```

## After the stream

### `aftercast post`

```text
aftercast post [SESSION] [--from <STAGE>] [--only <STAGE>] [--force] [--language <LANG>]
```

Runs the post-processing pipeline: voice separation, transcript, corrections, emotions,
frames, screen text, activity, the digest and the library index. Stages whose inputs did not
change are skipped, so rerunning is cheap. The stages, in order: `ingest`, `vod`, `calibrate`,
`audio`, `clean`, `git`, `vocab`, `transcribe`, `correct`, `emotion`, `voice`, `silence`,
`frames`, `ocr`, `activity`, `segments`, `secrets`, `index`, `library`. See [[Post stream]].

| Option | Does |
|---|---|
| `--from <STAGE>` | Rerun from this stage on |
| `--only <STAGE>` | Run only this stage |
| `--force` | Rerun stages even when their inputs did not change |
| `--language <LANG>` | Transcription language for this run: `en`, `hi`, `auto`, ... |

```powershell
aftercast post
aftercast post 42 --from transcribe
```

### `aftercast render`

```text
aftercast render [SESSION] [--ids 001,T01] [--dry-run] [--force] [--captions burn|srt|none] [--keys burn|alpha|none]
```

Renders the clips, shorts and topic videos in the session's `ai/suggestions.json` (written by
Claude, see [[Claude and MCP]]) into `out/`. See [[Render clips]].

| Option | Does |
|---|---|
| `--ids <IDS>` | Only these suggestions, comma separated |
| `--dry-run` | Check the suggestions and show the adjusted ranges; render nothing |
| `--force` | Render again even when nothing changed |
| `--captions <MODE>` | `burn` into the picture, `srt` file next to it, or `none` (default: `render.captions`) |
| `--keys <MODE>` | Keystroke overlay: `burn`, `alpha` (a separate transparent video) or `none` (default: `render.keys_overlay`) |

### `aftercast desc`

```text
aftercast desc [SESSION] [--push]
```

Prints the YouTube description the way the stream would push it; `--push` uploads it.

### `aftercast words`

```text
aftercast words [SESSION] [--below 0.5] [--json]
```

Words of the transcript Whisper was unsure of, with their time and sentence, to check by ear:
`S2.6 0:05.1 0.23 word | sentence` (segment 2, word 6, at 0:05.1, confidence 0.23).

## Editing

### `aftercast edit`

```text
aftercast edit [--session <SESSION>] <COMMAND>
```

Edits an audio project into one file, `out/<title>.m4a`, by cutting. Every command is one
undoable edit; the source is never touched and every cut is kept in `.trash/`. Edits work on
**chunks**: the speech between two pauses, numbered `C1`, `C2`, ... See [[Editing]] for the
workflow.

| Command | Does |
|---|---|
| `edit text [--from C40] [--to C60]` | The edit as it stands, a chunk a line: `C12 7:18.0 text`. Cut chunks and noise are left out |
| `edit retakes [--json]` | Places the speaker started a sentence again, each with the take to keep: `R1 C24-C25 (10.3 s), keeps C27:` |
| `edit silences [--max 0.6]` | Shortens every pause between speech to `--max` seconds (breath and noise in it go too) |
| `edit cut <RANGES>... --why <reason>` | Cuts ranges, as one edit: chunks (`C12`, `C12-C14`) or times (`7:18.0-7:30.9`, `438.0-450.9`). `--why` names the piece kept in `.trash/` |
| `edit split <C12>` | Splits one chunk at its short pauses, for a retake that starts inside it. Later chunks are renumbered |
| `edit chunks [--redo]` | Makes the chunks (done on first use; `--redo` makes them again, keeping the edits) |
| `edit undo [ID]` | Removes the last edit, or edit `ID` |
| `edit log` | The edits so far, and the length before and after |
| `edit render` | Renders `out/` again (after an interrupted command) |

```powershell
aftercast edit silences
aftercast edit retakes
aftercast edit cut C24-C25 C45 --why retake
aftercast edit undo
```

### `aftercast editor [SESSION]`

Opens a project in the app: a folder name, an episode or `latest`. Without one, Home. See [[Editor]].

### `aftercast open [PLACE]`

Opens the app at a place, such as `live` or `editor/latest/spelling`; `--list` shows the places. See [[App]].

## Videos, storyboard and assets

| Command | Subcommands | Guide |
|---|---|---|
| `aftercast video` | `list`, `show`, `layer`, `key`, `fill`, `frame` | [[Video]] |
| `aftercast board` | `fill`, `render`, `show`, `transitions`, `paste`, `tail`, `reverse` | [[Storyboard]] |
| `aftercast shape` | `format`, `make`, `add` | [[Storyboard]] |
| `aftercast favorite` | `list`, `save`, `add`, `remove` | [[Storyboard]] |
| `aftercast assets` | `add`, `fetch`, `process`, `find`, `branches`, `show`, `rm`, `clean`, `view`, `key` | [[Asset library]] |
| `aftercast motion` | `new`, `board`, `sheet`, `still`, `events`, `render`, `mix`, `synth`, `loudness`, `cutout`, `grid`, `track`, `matte`, `blender` | [[Motion]] |

`aftercast help <command> <subcommand>` prints every option.

## Search

### `aftercast find`

```text
aftercast find [QUERY]... [--series S] [--kind K] [--since D] [--until D] [--mode M] [--limit 20] [--json]
```

Searches every session and everything in it: speech, chat, questions, typing, shell
commands, screen text, commits, chapters, notes and quests. Filters can also go inside the
query: `series:rdd kind:chat since:2w until:today`. Details:
[docs/search.md](https://github.com/DilicalFlame/aftercast/blob/main/docs/search.md).

| Option | Does |
|---|---|
| `--kind <KINDS>` | Comma separated: `spoken chat question typed shell screen commit chapter note quest` |
| `--mode <MODE>` | `all` (default: names, words and meaning merged), `fast` (names and words, no model), `names`, `words` or `meaning` |
| `--since`, `--until` | A date range: `2026-11-20`, `7d`, `2w`, `today`, `yesterday` |
| `--series`, `--limit`, `--json` | One series, how many hits, JSON output |

```powershell
aftercast find borrow checker
aftercast find "lifetime error" kind:spoken since:2w
```

### `aftercast browse`

```text
aftercast browse [QUERY]...
```

The same search in a full-screen browser: type, filter, and read around a hit. The first
character lists things (`@` sessions, `#` series, `>` actions), filters complete anywhere in
the prompt, and `F1` shows the guide.

### `aftercast library`

The cross-session index in `<home>\library\index.sqlite`, filled by `post`.

| Command | Does |
|---|---|
| `library search <QUERY> [--session S] [--limit 20]` | Search the transcripts of all sessions |
| `library rebuild` | Index every session again from its files |
| `library embed [--session S] [--force]` | Make the vectors that searching by meaning (`find --mode meaning`) needs, for transcripts that have none (needs `aftercast setup`) |

## Templates and the description

### `aftercast template`

Template files make the description, the session README, bot replies and the title. Details:
[docs/templates.md](https://github.com/DilicalFlame/aftercast/blob/main/docs/templates.md).

| Command | Does |
|---|---|
| `template list [--series S]` | Which template files apply to a series, and where each comes from |
| `template vars [SESSION] [--sample] [--series S] [--json]` | Every variable a template can use, with its value |
| `template check [SESSION] [--sample] [--series S]` | Renders every template, README, bot command and the title format; lists the errors |
| `template preview [SESSION] [--file <PATH>] [--markdown] [--no-pager] [--sample] [--series S]` | What a README renders to (the YouTube description). Nothing is saved or pushed |

Without a session, `vars`, `check` and `preview` use the last session of the current series,
or the next one when the series has none yet. `--sample` uses a made-up session instead.

## Overlays and plugins

Overlays are web pages drawn on the stream canvas ([[Overlays]]); every overlay is a plugin.
Writing one: the [plugin guide](https://github.com/DilicalFlame/aftercast/blob/main/docs/plugins/README.md).

### `aftercast overlay new`

```text
aftercast overlay new <ID> [--template plain|svelte] [--dir <PATH>] [--name <NAME>]
```

Creates a new overlay project, ready for `plugin add`. `ID` is 1 to 32 of `a-z 0-9 - _`.
`plain` is HTML, CSS and JS with no build; `svelte` is Svelte 5 with Vite.

### `aftercast overlay edit`

The overlay editor on its own, with OBS and no session, in the app.

### `aftercast plugin`

| Command | Does |
|---|---|
| `plugin add <SOURCE> [--link] [--require-signed] [-y]` | Install an overlay from a folder, a `.zip` or a git URL. `--link` uses a folder in place, for developing |
| `plugin list` | The installed plugins |
| `plugin remove <ID> [-y]` | Remove a plugin and its settings |
| `plugin check <PATH>` | Check a plugin folder's manifest without installing it |
| `plugin search [QUERY]` | Search the registries in `[plugin_registry]` |
| `plugin pack <DIR> [--sign <KEY>] [--out <ZIP>]` | Zip a plugin for sharing; `--sign` adds a signature file |
| `plugin keygen <NAME>` | Make a signing key (the secret stays in `<home>\state\plugin-keys`) |

## Claude and the shell

### `aftercast skills`

`install` puts the edit, clips, storyboard and motion skills in `~/.claude/skills`
(`--force` replaces a folder aftercast did not write); `list` shows which are up to date.

### `aftercast mcp`

Runs the MCP server on stdio, so Claude can read sessions and write suggestions. See
[[Claude and MCP]].

### `aftercast shell-hook`

```text
aftercast shell-hook pwsh|bash|zsh
```

Prints the snippet that records the commands you run during a stream ([[Capture]]). Add it to
your shell profile.
