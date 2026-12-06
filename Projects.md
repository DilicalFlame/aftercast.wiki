# Projects

Not everything is a stream. A **project** is a video or audio episode made from your own
files: a voice-over, a podcast, a diary, a tutorial recorded in parts. It is numbered as the
next episode of a series and lives in an ordinary session folder, so `post`, `render`,
`find`, `edit` and the MCP tools work on it as on a stream.

## Start one

From the start menu: run plain `aftercast` in a terminal, choose **Create a project**, then
the series (the one used last is selected; typing searches the rest, `Tab` completes). It
asks for a title, the spoken language and the media files (drop them on the terminal), makes
the project and offers to transcribe it right away.

Or in one line:

```powershell
aftercast project new P:\Raw\take1.mp4 P:\Raw\take2.mp4 --title "Borrowing explained" --series rdd
aftercast project add outro.wav           # more files, to the last project (or --project <name>)
aftercast post                            # transcribe it
```

| Option | Does |
|---|---|
| `FILES` | Video or audio files, in order. They stay where they are: the project lists them in `media/recordings.json` |
| `--title` | The episode title (templates and the `out/` file name use it) |
| `--series` | Slug, short or full name; default the current series |
| `--language` | Spoken language, e.g. `hi` or `en`; kept for every `post` of this project |
| `--whisper-model` | e.g. `large-v3`; kept for every `post` of this project |

For a language other than English, `large-v3` usually transcribes better than the default
`large-v3-turbo`.

## What is different from a stream

- **No YouTube.** The project has no video id (`platform = "local"` in `session.toml`), so
  the `vod` and `calibrate` stages are skipped.
- **Several files are joined.** `ingest` joins the files into `media/master`: video files are
  joined as they are, audio files of different rates are matched and joined into
  `media/master.m4a`. One file is used in place.
- **Audio only means no frames.** Without a picture there are no frames, no screen text,
  and `render` writes `clip.m4a` instead of `clip.mp4`.
- **Its own words.** Whisper is primed with the series, the title and the project's own
  terms, not with `post.vocabulary` (the streams' jargon).

## Next

- [[Post stream]]: what `aftercast post` makes
- [[Editing]]: cut retakes and long pauses into one finished file
- [[Render clips]]: clips from the suggestions Claude writes
