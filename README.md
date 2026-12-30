<p align="center">
  <img src="assets/logo.png" alt="RexCut logo" width="128" height="128">
</p>

<h1 align="center">RexCut — Free Online Video Editor</h1>

<p align="center">
  A free, open-source video editor that runs entirely in your browser.
  No install, no sign-up, no uploads — your files never leave your device.
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="RexCut editor screenshot" width="900">
</p>

## ▶️ Try it live

**https://anutoshray209-hue.github.io/RexCut/** — open it and start editing, nothing to install.

## Features

- **Media bin** — upload video, image and audio files by click or drag & drop,
  plus 3 built-in animated sample clips to try instantly
- **Timeline editing** — reorder clips by dragging, trim from the edges,
  split at the playhead, duplicate and delete
- **Text & captions** — draggable text overlays with size, colour, font and
  position controls, plus caption styles
- **Templates & elements** — one-click looks (Reel Hook, YouTube Intro,
  Cinematic, Square Post) and emoji/sticker overlays
- **Audio track** — add music or voice-over with volume control and mute
- **66 effect presets** — Shake, Glitch, RGB Split, Flash, Zoom Punch, Blur,
  Vignette, Film Grain, VHS, Neon Glow, Retro, Mirror and variants, searchable
  with an intensity slider; fade/Ken Burns stack on top
- **1,295 stickers** — searchable, 9 categories, size control, plus
  GIF-style animation (Bounce, Spin, Pulse, Shake, Float, Pop-in)
- **Music library** — 36 built-in loops (Phonk, Trap, EDM, Lo-fi, Cinematic,
  Happy, Sad Piano, Rock, Chill, Workout) generated live with WebAudio,
  preview and add to timeline; mixed into the export
- **Sound effects** — 9 generated SFX (Pop, Whoosh, Ding, Boom, Record
  Scratch, Applause, Camera Click, Coin, Level Up)
- **Rex AI assistant** — real on-device AI (RexCoder Mini 0.5B via Hugging
  Face, one-time ~570 MB download) that actually edits your timeline:
  "9:16 karo", "glitch effect lagao", "text add karo HELLO", "phonk music
  lagao", "export karo" — plus Auto captions (Whisper tiny), hook ideas and
  caption+hashtag writing. BYOK Claude/OpenAI/Gemini also supported.
- **Meme pack** — top+bottom caption templates (POV, WAIT FOR IT, ME WHEN...),
  phrase stickers and an Impact meme text style
- **Transitions** — Fade, Slide, Zoom, Blur and Glitch between clips
- **Filters** — Vivid, Mono, Warm, Cool, Vintage and Bright, baked into export
- **Aspect ratios** — 16:9 (YouTube), 9:16 (Reels/Shorts) and 1:1 (posts)
- **Export** — renders in real time in your tab and downloads as a WebM
  video with sound (720×1280, 1280×720 or 960×960)
- **Keyboard shortcuts** — Space play/pause, S split, Del delete, Ctrl+Z undo
- **Private by design** — everything is client-side; nothing is uploaded

## Quick start

RexCut is a single self-contained HTML file. No build step, no dependencies.

```bash
git clone https://github.com/anutoshray209-hue/RexCut.git
cd RexCut
# then just open index.html in Chrome/Edge, or serve it:
python3 -m http.server 8000
# visit http://localhost:8000
```

Or enable GitHub Pages on this repo (Settings → Pages → `main` branch)
to host your own copy for free.

## How it works

- Preview is a `<canvas>`; each frame draws the current clip (video frame,
  image or generated sample scene), applies the selected filter, then draws
  text/caption overlays.
- Export uses `canvas.captureStream()` + `MediaRecorder`, mixing clip audio
  and the audio track through WebAudio, so the downloaded WebM has sound.
- State lives in memory only — refresh and you start fresh.

## Tested

Verified with a real 67-second 720×1280 MP4: upload, 9:16 switch, Vivid
filter, text overlay, play, split, delete, and export produced a
720×1280 WebM with Opus audio and the overlay baked in.

## Roadmap

- MP4 export where the browser supports it
- More templates, transitions and caption styles
- Project save/load in the browser
- Speed ramping and keyframes

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) — free to use, modify and share.

---

Made by [Anutosh Vikram](https://github.com/anutoshray209-hue) (RexOPDev).
RexCut is an original project and is not affiliated with CapCut or ByteDance.

## Changelog
- v1.1 (2026-12-30): Rex AI real on-device editing assistant (RexCoder Mini),
  Whisper auto captions.
- v1.0 (2026-12-30): 66 effects, 1,295 stickers, 36 music loops, SFX, memes.
