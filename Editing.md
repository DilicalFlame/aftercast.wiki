# Editing: `aftercast edit`

Turns a raw recording into the finished file by cutting: redone sentences, false starts,
asides and long pauses go, and nothing is rewritten. Made for talking to the camera or the
mic in one go and saying a sentence again when it comes out wrong.

- **One file, edited in place.** The result is `out/<title>.m4a`, rendered again after every
  command. There are no versions to pick from.
- **Nothing is lost.** The source is never touched. Every edit is listed in
  `.trash/cuts.json`, and the audio each cut removed is kept as `.trash/001-retake.m4a`,
  `.trash/002-stumble.m4a`, ... (shortened pauses are only listed).
- **Every command is one undo step.** `aftercast edit undo` takes back the last edit,
  `aftercast edit undo 2` edit 2.
- **The clean voice.** With `post.clean` on (the default), `out/` is cut from the voice alone
  (`media/vocals.flac`), so it has no background noise.

Works on [[Projects]], recordings and streams (a picture project exports `.mp4`); run
`aftercast post` first. The [[Editor]] does the same edits in the app.

## Chunks

Edits work on **chunks**: the audio split at every pause, each piece transcribed on its own,
numbered `C1`, `C2`, ... They are made on first use (`derived/chunks.json`, about five times
faster than real time on the GPU).

Why not the transcript `post` makes: Whisper over a whole recording merges a sentence said
twice into one line, so retakes go missing there, and its word times drift. In chunks every
attempt is there, and every chunk edge is a real pause, so a cut never lands inside a word.

Breath and room noise make Whisper write words that were never said ("करते हैं", "हुआ
है"). A chunk that Whisper thinks is unlikely speech and that is also clearly quieter than
the rest is noise: it is hidden from `text` and `retakes`, and counts as part of the pause.

```text
C24 1:46.6 स्वागत है आपका Saturday Diaries
C25 1:50.5 Episode 8 of Saturday Diaries
C27 1:58.4 स्वागत है आपका सैटर्डे डाइरीज के एपिसोड आठ में
```

## The workflow

```powershell
aftercast edit log                     # 1. what is done already
aftercast edit silences --max 0.6      # 2. shorten every pause
aftercast edit text                    # 3. read it all, mark every restart
aftercast edit retakes                 #    cross-check
aftercast edit split C147              # 4. a restart hidden inside one chunk
aftercast edit cut C24-C25 C45 C99-C104 --why retake    # 5. cut them, in one edit
aftercast edit text --from C40 --to C60                 # 6. read the joins
```

1. **`edit log`** shows the edits so far and the length before and after.
2. **`edit silences`** shortens every pause between speech to `--max` seconds, half on each
   side: 0.6 suits talking to the camera, 0.4 is brisk. A second run only tightens; to loosen,
   undo it first.
3. **`edit text`** prints the edit as it stands, a chunk a line, with cut and noise chunks
   left out. Read it through once and mark every place the speaker starts over:
   - a sentence said again: the **later** take stays, even when the first sounded fine
   - false starts and fragments
   - spoken cue words, like "again", "one more time", "दोबारा"
   - asides about the recording itself

   **`edit retakes`** lists chunks that start like an earlier one, within a minute, as
   `R1 C24-C25 (10.3 s), keeps C27:` followed by the lines. It is a cross-check: two
   different sentences that open with the same words show up too. Judge each.
4. **`edit split C<n>`** splits one chunk at its short pauses, when the end of one sentence
   and the first try of the next are in the same chunk. It renumbers every later chunk, so cut
   those first, or read the lines again before cutting.
5. **`edit cut`** takes any number of ranges, as one edit:

   | Range | Means |
   |---|---|
   | `C12` | Chunk 12 and the pause after it |
   | `C12-C15` | Chunks 12 to 15 and the pause after them: the join is the pause before C12, then C16 |
   | `7:18.0-7:30.9`, `438.0-450.9` | A stretch of time, in the source's minutes and seconds or seconds |

   `--why` says why (`retake`, `stumble`, `off topic`) and names the piece in `.trash/`.
   When a sentence was tried three times, cut the first two. Choose ranges so both sides of
   the join are whole sentences.
6. **Check** with `edit retakes` and `edit text` once more: every join should read as one
   sentence leading into the next. Then listen.

`edit render` renders `out/` again, for example after an interrupted command. `edit chunks
--redo` makes the chunks again (after `post` reran with a new model or `post.clean`); the
edits stay, since they are stored as times, and `retakes` may then find more.

## Words Whisper was unsure of

```powershell
aftercast words --below 0.5
```

Lists the words of the transcript under that confidence, with time and sentence:
`S2.6 0:05.1 0.23 word | sentence`. These are transcript errors to check by ear, not edits.
`--json` gives the same for scripts and models.

## With Claude

The repo has an `aftercast-edit` skill (`.claude/skills/aftercast-edit`) that runs this
workflow with few tokens: Claude reads the chunk text once, judges the retakes, cuts in one
command and reports what it was unsure of. An episode of about 20 minutes takes roughly
40,000 to 60,000 tokens. Ask Claude Code in the repo folder to "edit the latest project".
