# WebSnapper

A single-file webcam snapshot app. Opens in a chromeless window, shows a live
preview, takes snapshots, and lets you save, copy, or discard them. No build
step, no dependencies, no server — it's one HTML file.

## Features

- Live webcam preview
- Snapshot button (or Space bar)
- Camera picker (see limitations below)
- Resolution picker: 640×480 / 1280×720 / 1920×1080
- Aspect-ratio crop: Source / 4:3 / 16:9 / 1:1
- Countdown timer: none / 3s / 5s / 10s
- Burst mode: 1 / 3 / 5 shots
- Mirror toggle (affects both preview and saved image)
- Pause / resume preview
- Pending-shot gallery with per-shot Save / Copy / Discard and a Save All
  action when multiple shots are waiting

## Running it

WebSnapper is just `index.html`. You can open it directly in any Chromium-based
browser that supports `getUserMedia`, but for a proper standalone-app feel use
Chromium's `--app` mode with a dedicated profile:

```
chromium \
  --app=file:///path/to/websnapper/index.html \
  --window-size=860,940 \
  --user-data-dir=$HOME/.config/websnapper
```

On Linux, a `.desktop` launcher pointing at the same command gives you a
double-clickable icon. An example is included in this repo as
`websnapper.desktop`.

On first launch Chromium will prompt for webcam permission. Because of the
dedicated `--user-data-dir`, that permission is saved to WebSnapper's own
profile and doesn't touch your normal Chromium profile.

### Silencing the "Google API keys are missing" warning

Most distro-packaged Chromium builds ship without Google's proprietary API
keys and show a warning at startup. To silence it, prefix the launch command
with:

```
env GOOGLE_API_KEY=no GOOGLE_DEFAULT_CLIENT_ID=no GOOGLE_DEFAULT_CLIENT_SECRET=no
```

The included `websnapper.desktop` already does this.

## Keyboard shortcuts

- `Space` — take a snapshot (respects the countdown timer and burst count)

## Saved files

Snapshots are PNGs saved through Chromium's normal download mechanism, so they
land in whatever download folder the WebSnapper profile is configured to use.
Filenames look like:

```
websnapper-YYYYMMDD-HHMMSS-mmm.png
```

## Limitations

- **Camera switching on `file://` origin.** Chromium grants camera permission
  per-device, so opening WebSnapper as a local file only exposes the single
  camera you picked in the permission dialog. The in-app dropdown will show
  only that one camera until this is addressed. See
  [`NOTES.md`](NOTES.md) for the deferred fix.

## Files

- `index.html` — the entire application
- `websnapper.desktop` — example Linux launcher
- `NOTES.md` — deferred work and design notes
- `README.md` — this file
