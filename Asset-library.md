# Asset library

Pictures, videos, GIFs and sounds to make videos from, searched by what they show. It lives
in `<home>/library` and serves every project.

![The library](https://raw.githubusercontent.com/DilicalFlame/aftercast/main/assets/readme/desktop-library.jpg)

```powershell
aftercast assets add P:\Media\Broll                      # your files stay where they are; folders are branches
aftercast assets fetch openverse-images "old clock" --count 20
aftercast assets process                                 # thumbnails, search vectors, captions; resumes
aftercast assets find "candle in darkness" --kind image
aftercast assets branches
aftercast assets show <id>                               # file, thumbnail, license and credit
aftercast assets rm <id>
aftercast assets clean                                   # duplicates and too small; --delete moves them to .trash
aftercast assets view                                    # the library in the editor
```

Sources: Openverse, NASA, the Prelinger Archives, Wikimedia Commons, Freesound and Pixabay.
The last two need a key, stored in the OS keyring: `aftercast assets key freesound`. Check
each asset's license; `find --free` keeps only those that ask for no credit.

In the [[Editor]]'s Library view, type to search captions or press `Enter` to search by
what is shown. The branches ticked in a project are its own, and
`assets find --project <name>` looks only there.
