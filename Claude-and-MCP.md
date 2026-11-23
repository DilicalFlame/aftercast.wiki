# Claude: MCP server and the clips skill

aftercast never calls an AI API itself. Claude (Claude Code or the Claude desktop app, with your
subscription) reads the dataset through the aftercast MCP server and writes the suggestions.

Add the server to Claude Code:

```powershell
claude mcp add aftercast -e AFTERCAST_HOME=P:/Streams -- aftercast mcp
```

or to the Claude desktop app (Settings, Developer, Edit Config):

```json
{ "mcpServers": { "aftercast": { "command": "aftercast", "args": ["mcp"], "env": { "AFTERCAST_HOME": "P:/Streams" } } } }
```

Tools: `list_sessions`, `session_overview`, `read_index`, `get_transcript`, `search_transcript`,
`get_events`, `get_activity`, `get_segments`, `list_frames`, `get_frame` (the image itself),
`get_chat`, `validate_suggestions`, `write_suggestions` and `render` (only with
`confirm: true`). Sessions are named by folder, episode (`42`, `ep042`) or `latest`; times are
seconds or `HH:MM:SS`. Results stay under 25,000 characters and page with `next`. Redacted
ranges come back only as `{ "redacted": true, "start", "end" }`, and keystrokes are never
returned.

The **aftercast-clips skill** (`.claude/skills/aftercast-clips/SKILL.md`) tells Claude how to
find shorts, clips and topic videos and how to write `ai/suggestions.json`. Claude Code picks it
up when started in this repository; to use it everywhere, copy the folder to
`~/.claude/skills/`. For claude.ai and the desktop app, zip the `aftercast-clips` folder and
upload it under Settings, Capabilities, Skills. Then ask: "find clips in the latest stream".

