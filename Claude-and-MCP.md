# Claude: skills and the MCP server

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

## Skills

```powershell
aftercast skills install        # into ~/.claude/skills; run again to update
aftercast skills list
```

| Skill | Ask for | Guide |
|---|---|---|
| `aftercast-edit` | "edit the latest project" | [[Editing]] |
| `aftercast-clips` | "find clips in the latest stream" | [[Render clips]], [[Video]] |
| `aftercast-board` | "make a storyboard for this diary" | [[Storyboard]] |
| `aftercast-motion` | "animate an intro for this episode" | [[Motion]] |

For claude.ai and the desktop app, zip a skill's folder and upload it under Settings,
Capabilities, Skills.

## Claude inside the editor

The Claude panel of the [[Editor]] runs your own Claude Code (`claude` on the PATH), limited
to `aftercast` commands and reading. Each cut it makes shows as it works and one click undoes
a turn. What it reads (the transcript, never the audio) goes to Anthropic, as in any Claude
Code session. A Groq model can be picked instead.
