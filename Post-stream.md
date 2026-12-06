# After the stream: `aftercast post`

`aftercast post` turns the last session (or `aftercast post 2026-11-19_ep042`) into an
AI-ready dataset under the session's `derived/` folder. It works the same on a [[project|Projects]],
which has no VOD and, when it is audio only, no frames:

| Stage | Output |
|---|---|
| `ingest` | `media/master.mp4` (recording files joined, or linked if there is one MP4), `media/master.json` |
| `vod`, `calibrate` | with `post.use_vod`: the YouTube VOD and its exact offset to the recording |
| `audio` | `media/audio16k.wav` |
| `clean` | with `post.clean` (on by default): the voice alone, `media/vocals.flac` and `media/vocals16k.wav`; transcription and pauses hear it |
| `vocab` | `derived/vocab.json`: this stream's terms, from what you typed, ran, committed and wrote |
| `transcribe` | `derived/words.json`, and `transcript.srt` and `transcript.txt` with the same short cues (at most two 42-character lines and 6 s each, split at pauses and sentence ends; the .txt has one `[HH:MM:SS]` line per cue); nothing said in privacy mode |
| `correct` | with `post.correct`: misheard terms fixed by a local model, listed in `derived/corrections.json` |
| `emotion` | with `post.emotion`: what each sentence expresses, as `emotion` on its segment in `words.json` |
| `voice` | with `post.voice`: how each sentence sounds, as `voice` on its segment in `words.json` |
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
everything; `--language hi` overrides `post.language` for this run (a project keeps its own
`--language` and `--whisper-model` from `project new`). Each tool's command line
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

## The clean voice

With `post.clean = true` (the default) the `clean` stage separates the voice from noise,
breath, room tone and music before anything listens, the way
[Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) does in Ensemble
Mode: three separation models each estimate the vocals and **Min Spec** keeps, in every
frequency band, the quietest estimate, so what any one of them took for noise is gone.

| Setting | Default |
|---|---|
| `post.clean_models` | `["1_HP-UVR.pth", "UVR-MDX-NET-Inst_HQ_3.onnx", "htdemucs.yaml"]`: VR Arch 1_HP-UVR, MDX-Net Inst HQ 3, Demucs v4 htdemucs |
| `post.clean_algorithm` | `uvr_min_spec` (also `uvr_max_spec`, `avg_wave`, `min_fft`, ...) |

It runs [audio-separator](https://github.com/nomadkaraoke/python-audio-separator), the Python
port of UVR's code, on the GPU, at about a fifth of real time (4 minutes for a 19 minute
recording on a laptop GPU). Transcription, pause detection, `voice` and the chunks of
`aftercast edit` then hear `media/vocals16k.wav`, and [[Editing]] cuts `out/` from
`media/vocals.flac`. What it changes, measured on a Hindi diary: Whisper wrote words for breath and
room noise 11 times instead of 57, and pauses come out sharper, so retakes land in their own
chunks. Word spelling stayed about the same.
`aftercast setup` installs it; `post.clean = false` turns it off.

## Emotions

`post.emotion = true` has the correction model read each sentence and name what it
expresses: `neutral`, `joy`, `excitement`, `amusement`, `curiosity`, `surprise`, `confusion`,
`frustration`, `anger`, `sadness`, `fear` or `disgust`. It is written as `emotion` on each
segment of `derived/words.json`, and the MCP transcript tool returns it.

`post.voice = true` listens instead: emotion2vec+ (`post.voice_model`, about 5 GB with CUDA
PyTorch, on the GPU) hears each sentence. Its `voice` on each segment has the model's top
emotion and `p`, a `shift` where the sentence leans to an emotion well beyond how the speaker
usually sounds in that recording (a calm voice alone reads as "sad" to the model, so only the
shift is telling), an `intensity` of `calm`, `normal` or `raised` from loudness and pitch
against the recording's median, and `loud_db`, `pitch_hz` and `pace_wps` (words per second).
Both are off by default; turn them on and rerun `aftercast setup`.
