# hamava-songs

The song website for the Hamava karaoke app, served by GitHub Pages.

- `catalog.json` lists every song and album. The app reads this file first.
- `songs/<number>/` holds one song: `<number>-v<version>.hamava` and its cover.

Files here are written by the publish script in the main Hamava project.
Don't edit by hand unless you also update `catalog.json`.
