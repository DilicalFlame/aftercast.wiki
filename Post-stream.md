# After the stream: `aftercast post`

`aftercast post` turns the last session (or `aftercast post 2026-11-19_ep042`) into an
AI-ready dataset under the session's `derived/` folder:

| Stage | Output |
|---|---|
| `ingest` | `media/master.mp4` (recording files joined, or linked if there is one MP4), `media/master.json` |
| `vod`, `calibrate` | with `post.use_vod`: the YouTube VOD and its exact offset to the recording |
| `audio` | `media/audio16k.wav` |
| `vocab` | `derived/vocab.json`: this stream's terms, from what you typed, ran, committed and wrote |
| `transcribe` | `derived/words.json`, and `transcript.srt` and `transcript.txt` with the same short cues (at most two 42-character lines and 6 s each, split at pauses and sentence ends; the .txt has one `[HH:MM:SS]` line per cue); nothing said in privacy mode |
| `correct` | with `post.correct`: misheard terms fixed by a local model, listed in `derived/corrections.json` |
| `silence` | `derived/silence.json` |
| `git` | `git.jsonl`: commits in `capture.git_roots` made during the stream |
| `frames` | `derived/frames/*.jpg` every `frame_interval_s` and at scene changes, near-duplicates dropped |
| `ocr` | with `post.ocr`: screen text per frame (GLM-OCR on the GPU, or Tesseract) |
| `activity` | `derived/activity.csv`: speech, keys, shell, commits, chat, questions per 10 s |
| `segments` | `derived/segments.json`: speech, focus (typing), dead, brb, redacted |
| `secrets` | `derived/secrets.json`; ranges around leaked tokens are redacted |
| `index` | `derived/index.md` (the digest an AI reads first) and `derived/manifest.json` |
| `library` | the session in `<home>/library/index.sqlite`, for `library search` and the MCP server |

Stages whose inputs did not change are skipped, so rerunning is cheap and resumes after a
failure. `--from frames` reruns from a stage on, `--only transcribe` one stage, `--force`
everything; `--language hi` overrides `post.language` for this run. Each tool's command line
and output go to `derived/logs/<stage>.log`. Nothing from privacy mode or around a leaked
secret is kept in frames, transcript or the index.

Transcription runs locally on the GPU with faster-whisper. Install it once with
[uv](https://docs.astral.sh/uv/) (`winget install astral-sh.uv`):

```powershell
aftercast setup
```

This puts Python 3.12, faster-whisper, the CUDA 12 / cuDNN 9 libraries, the
`post.whisper_model` model and Tesseract OCR (the `tesserocr` wheel with English data, used
when `post.ocr = true`) under `<home>/tools` (a few GB; log in `logs/setup.log`), and
`aftercast post` uses them while `paths.python` and `paths.tesseract` keep their defaults. Rerun it after changing
the model. Only the NVIDIA driver is needed from outside.

Whisper hears jargon better when it knows it. Before transcribing, aftercast gives it the
series name, the title, the chapter titles, `post.vocabulary` (the words you always use, e.g.
`["Rust", "cargo", "borrow checker"]`) and this stream's own terms, which the `vocab` stage
picks out of what you typed, the commands you ran, your commits, the README and chat. Only
words Whisper does not already know make it (one token in its own vocabulary means it knows
the word), so `ratatui`, `tokio` or `WezTerm` do and "world" or "moment" do not; template
text, the bot's replies, `echo` text, `-Flags`, one-off typos and anything that looks like a
secret are left out. These go to Whisper as its starting prompt only, not as "hotwords"
repeated in every window: on a real stream, hotwords made it drop whole sentences or loop.
Words that are English and jargon at once ("Rust", "clap", "nom") belong
in `post.vocabulary`. Whisper sometimes makes text up, such as a sentence repeated in a
fraction of a second or its hint list read into silence; those segments (near-zero
confidence, faster than speech, or a repeat of the one before) are dropped and `post` says
how many. Use words only in `post.vocabulary`: in tests on a real stream,
descriptive sentences such as "in English and Hindi" made Whisper mishear more.

With `post.correct = true` (and `aftercast setup` again), a small local model (Qwen3.5-4B
through llama.cpp, about 3 GB, on the GPU) then checks words that sound like one of those
terms but aren't ("rest" / "Rust", "roster" / "Rust", "get" / "git") and decides from the sentence which one you
said. It can only choose between the two: no other word changes, nothing is reworded, timings
stay, and names read from chat are left alone. Every change is listed in
`derived/corrections.json`; Whisper's own transcript stays in `derived/words.whisper.json`.
It takes seconds for a short stream. After changing the vocabulary,
`aftercast post --from vocab` redoes vocabulary, transcript and corrections.

The default model is Whisper **large-v3-turbo**: on a real Hinglish stream it got 5 of 6
known-tricky phrases right in every run, against 1 of 6 for large-v3, and transcribed about
three times faster (8.4 min of speech in 20 to 40 s). Parakeet, Canary and Qwen3-ASR were
tried too and did worse here.

Screen text (`post.ocr = true`) is read by **GLM-OCR**, a 0.9B vision model that
`aftercast setup` installs with llama.cpp's `llama-server` (about 2 GB, Windows with an NVIDIA
GPU). It reads terminals, code, URLs and file lists almost perfectly where Tesseract garbles
them, at about 0.8 s per frame with `post.ocr_parallel = 4` frames in flight on one model.
`post.ocr_engine = "tesseract"` switches back; without GLM-OCR installed, Tesseract is used and
`post` says so.

Set `post.whisper_compute_type = "int8_float16"` if large-v3 runs out of VRAM. whisperx
(`post.transcriber = "whisperx"`, also installed by `aftercast setup`) and whisper.cpp (`post.transcriber = "whisper-cpp"`,
`post.whisper_model` = path of a ggml `.bin`) work too.

