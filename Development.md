# Development

```powershell
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all --check
```

## The app

`crates/ac-app` is the window (Tauri 2), `app/` its pages (Svelte), `crates/aftercast` the engine and the
`aftercast` command. Build the pages first, they are put into the program:

```powershell
npm ci --prefix app
npm run build --prefix app
npm test --prefix app
npm run names --prefix app             # finds names used but never defined
cargo run -p ac-app
```

`crates/ac-setup` draws the installer: NSIS does the work and this gives it the look of the app.
`crates/ac-app/look.ps1` builds it, for 32-bit as every NSIS installer is; the bundler runs it by itself.

How a version is made and reaches people: [How Aftercast updates itself](https://github.com/DilicalFlame/aftercast/blob/main/docs/updates.md).

## Without YouTube or OBS

A full live session runs headless against canned fixtures, without YouTube or OBS:

```powershell
aftercast --home $env:TEMP\ac init
aftercast --home $env:TEMP\ac --mock fixtures\basic abcdefghijk --no-tui --script cmds.txt
```

Script lines look like `+5s checkpoint "Parser"`, `brb`, `obs record started D:/a.mkv`,
`chat bob !q why rust?`, `chat ana mod !chapter Parser`, `chat eve super:₹100.00 thanks!`,
`chat gus joined Welcome!`, `question show 2` (the 2nd Inbox item). A `chat.jsonl` in
the fixture folder (`{"after_ms": 1200, "author": "bob", "text": "!q hi"}` per line) plays
chat in real time for trying the TUI.
Things only a person can verify (real account, real OBS, hotkeys) are listed in
[docs/manual-tests.md](https://github.com/DilicalFlame/aftercast/blob/main/docs/manual-tests.md).

