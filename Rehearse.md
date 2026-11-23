# Rehearse

**Rehearse.** To try scenes and overlays without going live:

```powershell
aftercast rehearse
```

It is a normal session in the TUI (hotkeys, `b`, `p`, `:latency`, questions, key overlay) with
your real OBS and overlay server, but YouTube is simulated: no broadcast, no API calls, no
quota. A demo chat plays from `<home>\rehearse\chat.jsonl` (hello, `!q` questions, `!links`,
a Super Chat, a mod `!chapter`, ...); edit it to replay what you want to see, one JSON line
each: `{"after_ms": 3000, "author": "ana", "text": "hi", "mod": false, "member": false,
"amount": "₹100.00"}`. Save any file in `<home>\overlays\` and OBS reloads the overlays a
moment later, so you can restyle them while watching.

The rehearse also opens **the rehearse page** in your browser
(`http://127.0.0.1:7878/rehearse`), a stand-in for the stream page: your OBS output (through
OBS Virtual Camera, which aftercast starts; allow camera access once), the title and live timer,
the description as last pushed (with a note when the README changed since), and the live chat.
Type into the chat as a viewer, member, moderator or yourself (the owner), with any name, or
send a Super Chat; command chips fill in `!q`, `!chapter`, `!lat` and the rest. Bot replies
appear in the chat like on YouTube. The video has no sound; listen in OBS.

**Edit scenes** on the rehearse page turns it into a scene editor: layers on the left,
the video in the middle with every overlay playing sample content, and the selected
overlay's style on the right. Each overlay lays out in a frame, as in a design tool: drag it
to move (it snaps to the canvas edges and center), drag a corner to scale it, a side to
resize it, and just outside a corner to rotate it; the bar under the video sets the same by
number. With OBS connected the layer list is OBS's: the scene picker at its top lists your OBS scenes,
each shows only the overlay Browser sources it has (found by their address, `.../overlay/keys`),
and the eye shows or hides that source in OBS itself, for that scene. Without OBS (a mock run)
every overlay is listed and the eye only hides it in the preview. Drag a layer to
restack it. The first scene in the list, **Virtual scene**, is not in OBS: it shows every
overlay on a flat color (pick it beside the scene picker) so overlays no scene has yet can be
styled too; its eye only hides in the preview. Every layer shows the overlay's Browser source address
(Browser source address in the style panel, or the link button in the virtual scene), and a
right-click on a layer adds it to any OBS scene as a Browser source the size of the canvas
(a scene that has it already shares the same source). **Normal, BRB and Privacy** (the mode menu
in the top bar) really put the rehearse in that mode (BRB switches the OBS scene and shows the BRB
overlay on the video; Done ends it) and show it: BRB shows the BRB overlay, privacy hides keys and captions;
each jumps to the scene of that name when OBS has one, else to the virtual scene. Only the
selected overlay plays its sound while editing (the speaker button in the top bar mutes it).

The layer list works like a design tool's: compact rows, the buttons show on hover (an eye that
is off stays visible), and every aftercast browser source has the same icon and is listed with
the other Browser sources. The folder button makes a **virtual folder** (empty, or from the
selected layers): drag a layer under a folder's name or between its members to put it in, to the
left past the last member to take it out; a folder opens and closes, renames (double click),
hides everything it holds with its eye, and is kept per scene in `<home>\overlays\layers.json`
(OBS is not touched). The crossed eye hides the layers that are off, to focus. The bar over the
video: OBS video, OBS's picture of the scene (OBS's camera output only shows the scene that is on
air; this takes pictures of the scene being edited) and sound; rulers (drag from one to pull out a
guide, back onto it to remove it), hiding the player controls, and what shows behind the sources
when there is no video (the corners of the top bar hide the layers and style panels); the grid, snapping and its menu (canvas edges and center, other layers,
the grid, guides; the grid size); for the selection, align and spread, fit, fill, stretch,
center, match size, flip, rotate 90 degrees, reset, order, keep the shape, lock, duplicate and
remove; and the mode menu.
Frames snap to the canvas and to the edges and centers of the other overlays (Alt skips it);
the lock on a layer takes it off the canvas so what is under it can be picked, and clicking
again on a selected overlay walks down the pile of overlays beneath the pointer. An overlay
only offers the editing that applies to it. Number fields take the arrow keys (Shift for 10) and have a stepper. Restack it: OBS restacks the overlay sources in every
scene the same way (`[overlay] order`). Each change is saved to `[overlay.<name>]` in
`aftercast.toml` and OBS follows at once; the same settings are in the TUI next to what
drives each overlay (keys under Capture, captions under Captions, questions under Chat bot).

The rehearse is a real session, **episode 0** (`sessions\<year>\<date>_ep000`), so record in
OBS during it and the whole pipeline works on it like on a stream: `aftercast post rehearse`,
`aftercast render rehearse`, and Claude through the MCP server (session `rehearse`). Each
rehearse replaces the previous one. It never uses up an episode number, never becomes the
last session (`aftercast post` without a session, `latest` in MCP and resuming with plain
`aftercast` still mean your last real stream) and never spends today's YouTube quota.
Sessions can also be named by episode everywhere: `aftercast post 42` or `ep042`.

