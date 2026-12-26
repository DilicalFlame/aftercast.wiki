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

Sources: Openverse, NASA, the Prelinger Archives, Wikimedia Commons, Freesound, Pixabay, Pexels and Giphy.
The last four need a free key of your own, kept in Windows Credential Manager: add it in **Settings,
Keys and privacy** or with `aftercast assets key freesound`. Check
each asset's license; `find --free` keeps only those that ask for no credit.

In the app the library has a tab of its own. Type to search what is written about a picture, or press
`Enter` to search by what it shows: "a quiet street at night". The folders are along the top, **Online**
looks through the sources, and files can be dropped anywhere on the page. The branches ticked in a project are its own, and
`assets find --project <name>` looks only there.
