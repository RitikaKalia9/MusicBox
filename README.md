# 🎵 Music Box

A browser-based music visualizer. Pick a song, enter a theme (e.g. "cat", "space", "party"), and the page plays the track while flashing theme-matched GIFs in time with the beat, detected live from the audio.

<!-- Add a screenshot or GIF here, e.g.: ![Music Box demo](images/demo.gif) -->

## Quick start

```bash
pip install flask flask-cors
python api.py                  # terminal 1: GIF API on http://127.0.0.1:5000
python -m http.server 8000     # terminal 2: front end on http://localhost:8000
```

Then open <http://localhost:8000>, pick a song, type a theme (try `cat`), and press **Go**.

## Features

- **Song picker** – choose from a small built-in playlist (`songs.json`)
- **Beat-reactive visuals** – uses [dancer.js](https://github.com/jsantell/dancer.js) to analyze the audio's frequency spectrum and detect kicks in real time
- **Theme-based GIFs** – enter a theme; matching GIFs are pulled from a small local Flask API and swapped in on every detected kick
- **Play / pause control** with icon toggle

## How it works

| Piece | Role |
|---|---|
| `index.html` | Page structure and script loading (libraries first, then app code) |
| `style.css` | Base layout (course-provided, not meant to be edited) |
| `musicbox-style.css` | Custom styling |
| `script.js` | Main app logic: loads `songs.json`, wires up the form, plays songs, fetches GIFs, swaps GIFs on each kick |
| `audio-player.js` | `AudioPlayer` class: wraps a `Dancer()` instance, exposes `play()` / `pause()` / `setKickCallback()` |
| `lib/dancer.min.js` | Third-party audio-analysis library (MIT licensed) used for beat detection |
| `lib/fetch.js` | `fetch()` polyfill for older browsers |
| `songs.json` | The song list shown in the dropdown (title, artist, hosted audio URL) |
| `api.py` | Small local Flask server exposing `GET /api/gifs?theme=<word>`, returning a hard-coded list of Giphy URLs per theme |
| `images/` | Play/pause icons and favicons |

### Leftover files

`gif-display.js`, `menu-screen.js`, `music-screen.js`, `play-button.js`, and `visualizer.js` are no longer loaded by `index.html`. They belong to an earlier approach (they expect elements like `#setThemeButton` and `.music-screen`, and an `/api/songs` route that `api.py` doesn't provide). The app's behavior is driven entirely by `script.js` and `audio-player.js`, so these files can be deleted.

## Running it locally

You need two things running at the same time.

**1. The GIF API (Python/Flask)**

```bash
pip install flask flask-cors
python api.py
```

This starts a server at `http://127.0.0.1:5000`. The front end calls this exact address (set in `script.js`), so if you change the host or port, update it there too.

**2. The front end**

The page uses `fetch()` to load `songs.json`, so it must be served over HTTP. Opening `index.html` directly via `file://` will fail. From the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Known limitations

- The GIF API's data is a small hard-coded dictionary (`nature`, `party`, `excited`, `cat`, `dog`, `space`). Any other theme returns an empty list and the page shows an error message.
- The Giphy URLs in `api.py` include tracking query strings and could stop working over time.
- Song audio is streamed from external URLs (`yayinternet.github.io`) rather than hosted in this repo. If that source goes down, playback will break.
- One song (`knockknock.mp4`) is an MP4 file rather than an MP3, and may not play in every browser.
- `api.py` runs with `debug=True`, which is fine for local development but should never be used as-is in production.
- No build step or dependency manager for the JS side. Everything is plain `<script>` tags.

## License

`lib/dancer.min.js` is MIT-licensed ([source](https://github.com/jsantell/dancer.js)). `lib/fetch.js` is a standard open-source `fetch()` polyfill.
