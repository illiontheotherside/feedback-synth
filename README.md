# Electric Mountain Synths

`index.html` is the home page. Every instrument now lives in one app, `app.html`, which works on computers and phones
(the layout picks itself) and switches views without reloading:

- `app.html?view=feedback`: sound and visuals wired into each other, in one loop
- `app.html?view=audio`: pictures, video or the camera turned into music
- `app.html?view=video`: a track turned into visuals that cut and move with the sound
- `app.html?view=mixing`: the mixing desk (console + video mixer)

The old addresses (`desktop.html`, `mobile.html`, `audio-synth/`, `video-synth/`, `mixing/`, `next/`) forward to the matching view.

## Classic rig (`classic/`)

The previous rig (separate desktop and phone builds), kept as it was on 2026-12-09.

Everything runs on your device; files, camera and microphone never leave it.
