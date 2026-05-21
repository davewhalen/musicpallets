# 🎵 Songboards

**Learn a song. Play a song. Play together.** Songboards is hands-free music for everyone — build and play songs by hovering, with a head pointer, eye tracker, switch, stylus, finger, or mouse. Designed for assistive-technology users and anyone who wants a friendly, gesture-driven way to make music. Part of the experimental music project at [isatma.org](https://isatma.org).

![status: experimental](https://img.shields.io/badge/status-experimental-orange) ![license: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-blue)

---

## What it is

A single-file web app for learning and playing songs. A **songboard** is a colored arrangement of musical targets on a stage; sweep your pointer across a target and it makes a sound. The targets are assistive technology — they let people play notes, chords, drums, and whole backing tracks in ways that suit how they move. You compose a song by arranging targets, and perform it by hovering.

- Plain HTML / CSS / JavaScript — no build tools, no frameworks
- One HTML file, no backend, no accounts, no tracking, no advertising
- [Tone.js](https://tonejs.github.io/) for audio synthesis (loaded from a public CDN; MIT-licensed)
- Works on iPhone Safari, desktop Chrome / Edge / Firefox, and Android

## Group Play — playing songs together

Songboards is built around playing **together**. The Group Play feature lets several people perform one song as an ensemble:

- **Choose your ensemble** from a dropdown — Solo, Duet, Trio, Quartet, Band (5–8 players), or Orchestra (9 or more). For Band and Orchestra you set the exact number of parts.
- **Each part is its own songboard** — its own arrangement of assistive-technology targets, its own name and icon, and its own **player notes** (what to play, when to come in, tips).
- **The scoreboard is shared** — one song score every player sees behind their own targets. It can hold several pages (verse, chorus, bridge), and players flip between them during the song with the on-stage ◂ ▸ controls.
- **Same room, no network** — each person opens the same songboard on their own phone, taps their part, and the group plays together in the same room. No internet connection, no accounts, no sync server — nothing to set up.
- **Group Play Setup** lets a teacher or organiser pick the ensemble size, name each part, write per-player notes, and arrange one part at a time.
- Three ready-made group songs ship with the app: **Blue Sky Duet**, **Sunrise Round (Trio)**, and **Campfire Jam (Quartet)** — chord, lead, bass, and drum parts.

This makes Songboards a fit for a classroom, a school band, a music-therapy group, or any orchestra of friends — assigning different parts to different people so everyone can play their piece of the song.

## Key features

- **Built-in songboards** — lullabies, chord pads, drum kits, choirs, scales, and more, plus ready-made group songs
- **Phone + screen layouts per songboard** — author each device size independently; the app auto-picks the right one
- **11 target types** — note/chord, instrument switch, reverb, volume, octave shift, theme switch, mute, drum, backing track, reward (smiling moon), and draggable resizable scoreboard text
- **12 synth voices** — piano, bells, pad, flute, strings, violin, voice, children's choir, marimba, organ, plucked, and Breeze (a harmonica-flavored synth)
- **Custom chord progressions** — type your own like `C Am F G` or `Dm Gm A7` for backing tracks; no audio uploads needed
- **Save / load** songboards as plain readable `.txt` files; share by email
- **Safe by design** — no accounts, no backend, no tracking, no auto-share URLs, no camera/microphone/location permissions

## Quick start

1. Open `index.html` in any modern browser (or visit the live URL if it's hosted).
2. Read the disclaimer on the start screen, then tap **▶ Start** to unlock audio.
3. The page loads with a starter song. Slide your pointer across the targets to play.
4. Toolbar: `🎛 Songboards` to switch songs · `👥 Group Play` to play together · `📝 Info` to name a song and add attribution.
5. Tap `▶ Play` (top-left) to perform without accidental edits. Tap `✎ Arrange` to edit again.

To set up a group song: open `👥 Group Play` → **Set up a group song** → choose an ensemble size, name the parts, and write player notes. Each player then opens the same songboard and uses **Pick my part**.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The full Songboards app |
| `embed-preview.html` | A silent animated preview widget for embedding |
| `README.md` | This file |
| `LICENSE` | GNU Affero General Public License v3.0 |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Hosting on GitHub Pages

1. Create a public repository (e.g., `songboards`).
2. Upload all files to the repository root.
3. Settings → Pages → Source: `main` / root → Save.
4. Your site goes live at `https://YOUR-USERNAME.github.io/songboards/` in about a minute.

To publish a change: edit `index.html`, commit and push, then hard-refresh your browser. The app's internal `APP_VERSION` constant automatically clears stale caches for returning visitors.

## Embedding

The Songboards app embeds anywhere that accepts an `<iframe>` — Google Sites, Notion, blog posts, learning platforms. Set the iframe's `src` to your live URL and pick a size that fits the page. A separate small silent animated preview is shipped for promoting Songboards on landing pages.

## Contributing a songboard

If you build a song you'd like included in the library:

1. In Arrange mode, tap `📝 Info` and fill in your name and country — a thank-you banner appears when your songboard loads.
2. Tap `💾 Save` → Download .txt.
3. Email the file to **joinus @ isatma.org** with a short note.

Selected songboards may be added to a future release. Contributions are accepted under the project's AGPL v3 license.

## Privacy and safety

- No accounts, no backend, no tracking, no advertising
- All songboard state lives in the visitor's own browser (`localStorage`) — never sent anywhere
- The only outside content is the Tone.js audio library loaded from `cdnjs.cloudflare.com` (no telemetry)
- No camera, microphone, location, or other device permissions are requested
- Group Play needs no network — players simply share the same room
- Songboards are shared by emailing `.txt` files manually — no auto-generated sharing links
- Safe for children under normal supervision

## Disclaimer

For educational and research purposes only. Provided **as-is** with no warranties of any kind, express or implied. To the fullest extent permitted by law, liability is limited and the authors accept no responsibility for any damages arising from use of this software. By using Songboards you accept these terms. This project exists to grow the community at [isatma.org](https://isatma.org).

## License

Songboards is **free software**, licensed under the **GNU Affero General Public License, version 3.0 (AGPL-3.0)**.

> Copyright (C) 2026  isatma.org and the Songboards contributors
>
> This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY. See [LICENSE](LICENSE) for the full text, or <https://www.gnu.org/licenses/agpl-3.0.html>.

What this means in plain terms:

- You may **use, study, share, and modify** Songboards freely.
- Any version you distribute — including a fork — must **also be open source under the AGPL**. Nobody can take Songboards, close the source, and turn it into a proprietary product.
- **Network use counts as distribution.** If you host a modified version of Songboards as a website, AGPL section 13 requires you to offer its complete source code to the people using it.
- The one dependency, Tone.js, is MIT-licensed, which is compatible with the AGPL.

Please keep credit to [isatma.org](https://isatma.org) and to original songboard contributors. By contributing, you agree to release your contribution under the AGPL v3.

---

*Built collaboratively as part of the experimental music project at [isatma.org](https://isatma.org). Feedback and songboard contributions welcome.*
