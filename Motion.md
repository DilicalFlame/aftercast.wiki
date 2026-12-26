# Motion graphics

An animation is a page that can draw any second it is asked for. `aftercast motion` draws it
frame by frame and encodes the frames, up to 4K, with no AI video model. Product videos,
logo reveals, kinetic type, quotes timed to your own voice, end cards, Blender shots.

![Motion](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-motion.jpg)

The easy way is the `aftercast-motion` skill (`aftercast skills install`): describe what you
want, approve the storyboard it draws, then pin notes on frames in the editor's **Motion**
view until it is right. **Draft** and **Render** run from the same page.

```powershell
aftercast motion new intro                       # a starter page and the kit
aftercast motion new intro --project 42          # with that project's voice and words
aftercast motion board intro                     # the storyboard as panels
aftercast motion sheet intro                     # frames over the whole animation
aftercast motion still intro 1.2 3.4
aftercast motion render intro --draft            # --scale 2 for 4K, --alpha for a transparent .mov
aftercast motion mix intro                       # sounds placed on the page's beats
```

Also: `synth`, `loudness`, `cutout`, `grid`, `track` (follow points in a clip), `matte` (cut a
person out) and `blender` (render `scene.py` on the GPU). `aftercast help motion` lists all.
A project's animations live in `ai/motion/<name>/`.
