# Library: search every stream

`aftercast post` adds each session to `<home>/library/index.sqlite` (sessions, chapters,
transcript, suggestions, rendered outputs):

```powershell
aftercast library search "borrow checker"
aftercast library search lifetimes --session ep042
aftercast library rebuild        # index every session again from its files
```

## Other commands

```text
aftercast init               create the home folder
aftercast doctor             check tools, config, clock, keyring, OBS
aftercast setup              install the transcriber, model and OCR under <home>/tools
aftercast rehearse           try scenes and overlays with OBS, without going live
aftercast auth login | status | logout | obs
aftercast shell-hook pwsh    print the PowerShell snippet for shell capture
aftercast post [SESSION]     process a finished session
aftercast desc [SESSION]     print the description as the stream would push it; --push uploads it
aftercast render [SESSION]   render ai/suggestions.json
aftercast mcp                MCP server on stdio, for Claude
aftercast sessions            list every session: episode, status, length, how far post and render got (--json)
aftercast library search Q   search the transcripts of every session
```

## Local API

`GET http://127.0.0.1:7878/api/state` returns the session state as JSON. `POST /api/command`
runs a command, e.g. `{"cmd": "mark", "label": "nice", "by": "palette"}`, and needs the
header `X-Aftercast-Token` with the token in `<home>\state\api-token`. The server only
listens on 127.0.0.1.

