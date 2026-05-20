# 🎵 Music Palettes

**Hands-free music for everyone** — build, share, and play music with hovering instead of tapping. Designed for iPhone with head-tracking pointers, eye trackers, and Switch Control. Part of the experimental music project at [isatma.org](https://isatma.org).

> *Versions for children and versions for electronic musicians.*

![status: experimental](https://img.shields.io/badge/status-experimental-orange) ![license: MIT](https://img.shields.io/badge/license-MIT-blue)

---

## What it is

A single-file web app that lets anyone build and play a "palette" of colored targets on a stage. Slide your pointer — or finger, or head pointer — across a target and it makes a sound. Compose by arranging targets; perform by hovering over them.

- Plain HTML / CSS / JavaScript — no build tools, no frameworks
- [Tone.js](https://tonejs.github.io/) for audio synthesis (loaded from a public CDN)
- One HTML file, ~80 KB, no backend, no accounts, no tracking, no advertising
- Works in any modern browser; primary target is Safari on iPhone

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The full hands-free music palette app |
| `preview.html` | A silent animated widget for embedding on a website |
| `README.md` | This file |
| `LICENSE` | MIT license |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll processing) |

## Features

- **6 target types** — note/chord, instrument-switch, reverb, volume, octave-shift, theme-switch, mute, smiling-moon reward, drum, and backing-track jukebox
- **10 synthesized sounds** — piano, bells, pad, flute, strings, violin, voice (la-la-la), children's choir, marimba, organ, plucked
- **6 chord progressions** as hover-triggered backing tracks (Pop, 50s, Anthem, Mystic minor, Bright, Classic) with up-to-3-loop auto-stop
- **6 drum patterns** in a build-then-play model — stack up to 12 bars visually, then the engine plays them all in perfect time (no per-click latency)
- **4 themes** — Studio, Ocean, Sunset, Night sky — each with its own scenery
- **12 movement animations** for targets (swim, float, drift, fly, bounce, pulse, spin, wobble, shake, twinkle, rainbow, dance, swivel)
- **5 reward celebrations** when the smiling moon is hovered (applause, sparkles, confetti, fireworks, rainbow rings)
- **Save / load** palettes as readable `.txt` JSON files — share by email
- **Attribution support** — palettes can credit a contributor and country, displayed as a long thank-you banner when loaded
- **Safe by design** — no accounts, no backend, no tracking, no auto-share URLs

## Quick start

1. Open `index.html` in any modern browser.
2. Tap **Start** to unlock audio (one-time iOS gesture requirement).
3. The page loads with "Mary Had a Little Lamb (Night)" — slide your pointer across the four animal circles at the bottom.
4. Switch to **Play** mode (top-left button) to disable accidental edits.
5. Try the other examples: `📚 Examples` in the top toolbar.

## Hosting on GitHub Pages

1. Create a new public repository on GitHub (e.g., `music-palettes`).
2. Upload **everything in this folder** — `index.html`, `preview.html`, `README.md`, `LICENSE`, and the (hidden) `.nojekyll` file — to the repository root.
3. In repo Settings → Pages → Source → select `main` branch, root folder.
4. Within ~60 seconds your site is live at:
   `https://YOUR-USERNAME.github.io/music-palettes/`

That URL serves the full music app. The preview lives at:
   `https://YOUR-USERNAME.github.io/music-palettes/preview.html`

## Embedding the preview on Google Sites

`preview.html` is a small, silent animation that shows a smiling moon and four animal targets being toured by a glowing cursor. It plays no sound and requires no interaction — safe to embed anywhere.

In Google Sites: Insert → Embed → "Embed code" tab → paste the snippet below (after replacing the URL with your own), then Next → Insert.

```html
<iframe
  src="https://YOUR-USERNAME.github.io/music-palettes/preview.html"
  title="Music Palettes preview"
  width="480"
  height="320"
  style="border:0;display:block;border-radius:10px;background:#0a0a0f"
  loading="lazy"
  scrolling="no">
</iframe>
```

Sizing variants — square card (320×320), banner (600×240), sidebar (280×380). Drag the corner handles on the page to fine-tune.

## Updating the site

To publish a change, follow this small ritual:

1. **Edit `index.html`** in any text editor (Notepad, VS Code, anything).
2. **Bump the `APP_VERSION` constant** — search the file for `APP_VERSION = ` (near the bottom of the script section) and change the date/suffix to something newer:
   ```js
   const APP_VERSION = '2026.05.20.your-change-v14';
   ```
   The page checks this string at every load. When it changes, every visitor's cached palette in `localStorage` is cleared automatically, so they immediately see your update on their next open. Without bumping this, returning visitors might be stuck on the old version.
3. **Save** the file.
4. **Upload the updated `index.html`** to your GitHub repo. Two easy ways:
   - **Web browser:** go to your repo on github.com → click `index.html` → click the pencil ✏ icon → paste your new contents (or drag-drop) → "Commit changes" at the bottom.
   - **Command line:** `git add index.html && git commit -m "Update v14 - your change" && git push`.
5. **Wait ~60 seconds.** GitHub Pages republishes automatically.
6. **Hard-refresh** your browser tab (Ctrl+Shift+R / Cmd+Shift+R) to see the change. Visitors see the new version on their next normal page open.

For tiny changes that don't change behavior (e.g., a typo fix in the README), you don't strictly need to bump `APP_VERSION` — the browser will pick up the new HTML naturally over time. Bump it whenever you change examples, features, or palette structure.

## Contributing a palette

If you build a palette you'd like included in the examples list:

1. In **Arrange mode**, tap `📝 Info` and fill in your name and country — the page will say *"Thank you {name} from {country} for this music palette 🎵"* whenever your palette is loaded.
2. Tap `💾 Save` → Download .txt.
3. Email the `.txt` file to **joinus @ isatma.org** with a short note about the palette.
4. Selected palettes may be added to a future release of `index.html`.

## Privacy and safety

- No accounts, no backend, no tracking, no advertising
- All palette state lives in the visitor's own browser (`localStorage`) — never sent anywhere
- The only outside content is the Tone.js audio library loaded from `cdnjs.cloudflare.com` (no telemetry)
- Visitors share palettes by exporting `.txt` files manually — there are no auto-generated sharing links
- No camera, microphone, location, or other device permissions are requested
- Safe for children under normal supervision

## License

MIT — free to use, modify, and redistribute. Please keep the credit to [isatma.org](https://isatma.org) and to original palette contributors.

See [LICENSE](LICENSE) for the full text.

---

*Built collaboratively as part of the experimental music project at [isatma.org](https://isatma.org). Feedback and palette contributions welcome.*
