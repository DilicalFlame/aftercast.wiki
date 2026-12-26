# Storyboard and timeline

Pictures over a voice-only recording (a diary, a podcast), or cutaways and overlays over a
video. One plan, `ai/storyboard.json`, is filled from the [[Asset library]] or free sources
online, laid on the timeline (`ai/timeline.json`) and rendered over the edit.

![The storyboard of a diary](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-board.jpg)

The plan is usually written by Claude with the `aftercast-board` skill (`aftercast skills
install`): ask it to "make a storyboard for this project". By hand:

```json
{
  "style": "warm, reflective, slow film",
  "music": "calm piano",
  "scenes": [
    { "line": 1,  "find": "sunlight through window", "move": "in" },
    { "line": 11, "find": "theatre mask", "move": "left", "into": "whip-left",
      "sounds": [{ "find": "whoosh", "at": -0.15 }] }
  ]
}
```

`line` is a line of `aftercast edit text`, `find` what is in the picture.

```powershell
aftercast board fill                   # find pictures, sounds and music (--offline: library only)
aftercast board render --draft         # a quick low resolution preview
aftercast board show                   # the timeline, a line a clip
aftercast board transitions            # names for "into" and "move"
aftercast board paste other.mp4 --from 10:09 --to 10:30 --at end
aftercast board tail 8                 # keep going 8 s after the recording ends
aftercast board reverse <clip id>
```

A project's part pasted past the end goes on the voiceover track (`a1`): its sound counts as
voice, and `aftercast edit chunks --redo` or the [[Editor]] puts its words in the transcript.

## Shapes and favourites

```powershell
aftercast shape format                                  # how a drawing is written
aftercast shape make badge.json --out badge.png
aftercast shape add badge.json --at 12 --for 4 --x 0.5 --y 0.8
aftercast favorite save lower-third <clip id>...        # keep clips to use in any project
aftercast favorite add lower-third --at 30
```
