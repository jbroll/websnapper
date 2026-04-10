# Notes

Scratchpad for deferred work, open questions, and ideas we looked at but
didn't implement.

## Camera switching on `file://` origin

### Problem

When WebSnapper is opened as a local file (`file:///.../index.html`), Chromium
only exposes the single camera the user selected in its permission dialog.
`navigator.mediaDevices.enumerateDevices()` then returns just that one video
input, so the in-app camera dropdown has nothing to switch between even on a
machine with multiple cameras.

This is Chromium's per-device permission model, not a bug in our code. The
permission prompt grants access to one specific device; other cameras are
deliberately hidden from the page afterwards. There is no JavaScript API to
force the picker to reappear, and on `file://` origins permissions are
session-scoped, so normal Chromium settings UI for managing the grant is
limited too.

### Why we didn't just run a local server

Serving the page over `http://localhost` would sidestep the whole issue —
`localhost` is a proper origin, camera permission becomes site-wide, and
`enumerateDevices()` returns every camera with labels. But adding a server
(even a transient `python3 -m http.server` spawned from the launcher) is
contrary to the point of keeping WebSnapper a single static HTML file that
you can double-click and run. Rejected on principle, not on technical merit.

### Deferred option: pre-seed the dedicated Chromium profile

Because the launcher uses `--user-data-dir=~/.config/websnapper`, WebSnapper
has its own private Chromium profile that nothing else touches. We can write
a persistent camera grant directly into that profile's `Preferences` JSON
before launch:

```
~/.config/websnapper/Default/Preferences
```

The relevant shape is:

```json
{
  "profile": {
    "content_settings": {
      "exceptions": {
        "media_stream_camera": {
          "file:///,*": { "setting": 1 }
        }
      }
    }
  }
}
```

`setting: 1` = ALLOW. Once this is in place, Chromium stops prompting for the
origin and — we expect — grants site-level camera access rather than the
restricted per-device access we currently get. `enumerateDevices()` should
then return all cameras with labels, and switching becomes a matter of
calling `getUserMedia({ video: { deviceId: { exact: id } } })`.

### Implementation sketch

A small `launch.sh` next to `index.html` that:

1. Ensures `~/.config/websnapper/Default/` exists.
2. If `Preferences` is missing, writes a minimal JSON file containing the
   camera grant.
3. If `Preferences` exists, uses `python3` to merge the grant in only when
   absent, so we don't clobber Chromium's own state.
4. Execs Chromium with the existing flags.

The `.desktop` file's `Exec=` line would then point at `launch.sh` instead of
`chromium` directly.

### Caveats

- `profile.content_settings.exceptions` is a Chromium internal format. It's
  been stable for years but is not a promised API.
- Chromium rewrites `Preferences` on exit. The exception should survive
  because Chromium preserves unknown-origin entries, but if it ever gets
  clobbered the launcher is idempotent and will re-seed.
- This is a theory, not a confirmed fix. It's possible that `file://` origins
  enforce one-camera-at-a-time enumeration at a deeper level than the
  permission dialog, in which case even a seeded grant won't help and we'd
  need to hunt for a Chromium feature flag that loosens `file://` device
  enumeration.
