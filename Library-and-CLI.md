# Library: search every stream

`aftercast post` adds each session to `<home>/library/index.sqlite` (sessions, chapters,
transcript, suggestions, rendered outputs):

```powershell
aftercast library search "borrow checker"
aftercast library search lifetimes --session ep042
aftercast library rebuild        # index every session again from its files
```

## Every command

All commands, their options and examples are on [[CLI reference]]; `aftercast <command>
--help` prints the same in the terminal.

## Local API

`GET http://127.0.0.1:7878/api/state` returns the session state as JSON. `POST /api/command`
runs a command, e.g. `{"cmd": "mark", "label": "nice", "by": "palette"}`, and needs the
header `X-Aftercast-Token` with the token in `<home>\state\api-token`. The server only
listens on 127.0.0.1.

