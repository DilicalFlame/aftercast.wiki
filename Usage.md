# Usage

In [[the app|App]], press **Go live** on Home: it shows what is ready and what is not, and one button starts.
The rest of this page is the terminal app, which does the same with the keyboard.

![The checks before a stream](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-go-live.jpg)

```powershell
aftercast https://www.youtube.com/live/VIDEO_ID   # start or resume the session for a stream
aftercast                                         # asks: a livestream or a project, and which series
aftercast --series rdd                            # a livestream in rdd, without the menu
```

Accepted links: `youtube.com/live/ID`, `youtu.be/ID`, `watch?v=ID`, YouTube Studio
livestreaming links, or the bare 11-character id. Quitting and running the same command
again resumes the session where it left off. For an episode made from your own files, see
[[Projects]].

## Keys

| Key | Action |
|---|---|
| `c` | Checkpoint (chapter). Time is taken at the key press, then you type the title |
| `m` | Mark a good moment (optional label) |
| `n` | Private note (never published) |
| `b` | BRB on/off (switches to the BRB scene and back) |
| `p` | Privacy on/off (privacy scene) |
| `r` | Edit the session README in Neovim (`nvim --clean`, none of your config) inside the terminal; `:wq` returns to aftercast. Saving re-renders the description, nothing is pushed |
| `s` | Preview the description; `Enter` pushes it to YouTube |
| `e` / `d` | Edit / delete the selected chapter |
| `Enter` | Inbox: show the item on stream; again: answered / done |
| `x` / `t` | Inbox: dismiss a question / thank a supporter (without showing them) |
| `u` | Inbox: undo the last answer, thanks or dismissal (in Done: the selected one) |
| `[` / `]` | Inbox: filter All, Questions, Super Chats, Members, Done |
| `0` | Home ([[Home screen]]) |
| `1` `2` `3` `4` | Focus Chat, Inbox, Chapters, Event log (the number is on each pane). The focused pane grows to take most of the screen; the others shrink but stay visible |
| `Tab`, `j/k`, `g/G` | Next pane, move, jump to first / newest |
| `:` | Command palette, with suggestions as you type (see [[Commands]]) |
| `,` | Settings (also `:settings`) |
| `?` | Help |
| `q` | Quit (or finalize) |

Every chat message and log event keeps to one line, ending in `…` when it is cut (or wraps,
with Settings › Display › Wrap long lines). Focus Chat or the Event log and a highlighted cursor sits on the newest line,
opened in full under its author. `j/k` move the cursor through lines that stay put, scrolling
only at the edges, like an editor; new chat arriving meanwhile does not move it, and `G` follows
the newest again. The selected Inbox item opens the same way.

The Inbox (pane 2) is a to-do list, not a second chat: only what needs you lands there, and
everything leaves once handled. Super Chats, Super Stickers and memberships (joins,
milestones, gifts) are pinned on top with their amount or a "member" chip, and stay, across
restarts, until handled; questions (`!q`) follow. Any item can go on stream: `Enter` shows it
on the question overlay and `Enter` again marks it done. A question can be dismissed with `x`;
a supporter is never dismissed, `t` thanks them without showing. The key hints follow the
selected item and name only what the next key press does ("Enter show on stream", then,
with "● ON STREAM", "Enter mark answered"). `[` and `]` switch the filter tabs in the pane
title (All, Questions, Super Chats, Members, Done, each with its count; empty ones give way
when the pane is narrow); unfocused, the title just says how many supporters wait.

Handled items are never lost. Done lists what you answered (✔), thanked (♥) or dismissed (✕),
newest first with the time; `Enter` or `u` there puts one back to waiting, where it can go
on stream again. Anywhere in the Inbox, `u` undoes the last one you handled. Messages members write in chat stay in chat.

Panes with little in them shrink to fit, so the busy ones get the room.

## Screenshots

![TUI while live](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/live-tui.png)

![Question in the Inbox](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/question-tui.png)

![Adding a chapter](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/chapter.png)

![Help](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/help.png)

![The :end countdown](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/end-command.png)

![Ending screen](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/ending-tui.png)

![Stream ended](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/ended-tui.png)
