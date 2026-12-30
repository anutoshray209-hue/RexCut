# Contributing to RexCut

Thanks for helping make RexCut better!

## Ground rules

- RexCut is one self-contained `index.html` — no build step, no external
  dependencies, no CDN assets. Keep it that way so it works offline.
- Everything stays client-side. Never add uploads, tracking or analytics.
- Test your change in Chrome/Edge: load a sample clip, add text, apply a
  filter, split a clip, and export a few seconds to confirm the WebM plays
  with sound.

## Making a change

1. Fork the repo and create a branch.
2. Edit `index.html` (and `README.md` if behaviour changes).
3. Open `index.html` in your browser and verify the flow above.
4. Open a pull request describing what changed and how you tested it.

## Reporting bugs

Open an issue with your browser + version, the file type you edited
(video/image/audio, resolution, length), and the steps to reproduce.
