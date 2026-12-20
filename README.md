# phoenix-lyrics

Synced lyrics library for [Phoenix Player](https://github.com/mmdphoenixa/phoenix-player).

## Convention

- One lyrics file per song, named exactly: `Artist - Title.lrc` (`.lrk` files are accepted too)
- UTF-8 encoding, standard LRC timestamps (`[mm:ss.xx] text`)
- Files can live at the repository root or inside folders (for example `lyrics/` or per-artist folders); Phoenix Player searches all `.lrc`/`.lrk` paths in this repository.

## Example

`Daft Punk - Get Lucky.lrc`

The app matches results by artist/title words, downloads the file, validates its timestamps, and installs it as the sidecar `.lrc` next to your audio file.