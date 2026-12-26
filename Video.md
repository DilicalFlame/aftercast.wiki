# Shorts, clips and the full video

The **Shorts** view of the [[Editor]] shows the videos cut from a project: shorts,
clips and topic videos (`ai/suggestions.json`). Make one with **New**, or ask Claude to
**Find** them. A sound-only project gets a picture first, from the [[Storyboard]].

![Shorts](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-shorts.jpg)

- Drop text, shapes, stickers, overlays, pictures and sounds on the canvas; move, size,
  turn, tilt, crop, group and animate them.
- The timeline holds scenes, overlays, voice, effects and music. **Stretches** are the parts
  of the recording a video is made of; in **Words**, select words to cut them.
- **Export**, at the foot of the right side, picks size, frames a second and format. Captions and keys are burned in.

## Upright shorts

Show all of the picture, a part of it, or several parts as layers (screen above, camera
below). A layer can zoom and pan over time with keyframes (**Movement**).

## Captions

Plain, Boxed, Big or Yellow; the word being said can be coloured, backed, popped or
underlined, or made larger; place, typeface and size are yours. Drag them on the picture to move them.

## The full video

**Export**, the last panel at the left of the **Video** view, makes the whole edit into one file, with
its storyboard, titles, music and captions.

## From the terminal

The same things, so scripts and Claude can do them:

```powershell
aftercast video list
aftercast video show <id>
aftercast video fill <id>                          # layers fill the upright frame
aftercast video layer <id> camera --cut ... --place ...
aftercast video key <id> camera --at 40% --zoom 140
aftercast video frame <id> --at 3                  # a still of the export, in ai/frames/
```

To render suggestions without the app, see [[Render clips]].
