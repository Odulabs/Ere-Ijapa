<p align="center">
  <img src="./assets/logo.svg" alt="Eré Ìjàpá logo" width="720" />
</p>

<p align="center">
  Endless runner starring Ìjàpá, the tortoise.
</p>

<p align="center">
  <a href="https://odulabs.space/raw/game">Play Live</a>
</p>

---

## About

**Eré Ìjàpá** is a minimalist endless runner grounded in Yoruba folklore (*àlọ́*). Guide **Ìjàpá** down a village road past steaming hearths, bush thorns, calabashes, and swooping birds as the world shifts between **Àlẹ́** (indigo evening), **Òsán** (hazy Harmattan daylight), and **Òru** (rainy midnight).

Built with vanilla HTML, CSS, and JavaScript — featuring inline SVG graphics, procedural Web Audio music and weather soundscapes, zero external dependencies, and no ads.

---

## Features

- **100% Inline SVG World:** 3D-shaded *Ìjàpá* tortoise (running, jumping, ducking into shell, cracked-shell crash), animated birds, village edge parallax (*Ìrókò* trees, palm trees, thatched compound roofs), Harmattan clouds, stars, crescent moon, and pale sun.
- **Yoruba Folklore Obstacles:**
  - **Ààrò** — Three-stone hearth with a steaming clay porridge pot.
  - **Ẹ̀gún** — Bush thorns in groups of 1 to 3.
  - **Igbá** — Calabash gourds (single or stacked).
  - **Àwọn Ẹyẹ** — Swooping birds appearing around `450` points at three heights:
    - *Low* — Jump over.
    - *Middle* — Duck under (desktop/swipe) or jump over.
    - *High* — Keep running underneath.
- **Dynamic Sky, Weather & Soundscape Cycle (every 700 pts):**
  - **Àlẹ́ *(Evening)*:** Golden pulsing fireflies (*dánádáná*), twinkling stars, occasional shooting stars, gliding owl (*òwìwí*) alternating directions with a two-note hoot, and soft evening crickets (*ìrẹ̀*).
  - **Òsán *(Harmattan Day)*:** Dusty golden haze, pale matte sun disc, tumbling dry leaves, distant gliding bird flock, and rolling Harmattan wind gusts.
  - **Òru *(Midnight Rain)*:** Diagonal rain with road splashes, dimmed stars, periodic lightning flashes with delayed rolling thunder, and soft night rain audio.
- **Built-in Folk Audio:** Procedural 12/8 Web Audio API soundtrack (kalimba, warm chords, soft bass, *gángan*, *agogo*, and *ṣẹ̀kẹ̀rẹ̀*) that shifts mood with the sky, paired with harmonized jump, duck, milestone, and crash effects. No MP3 files required.
- **Speed Toggle & Persistence:** Switch between **Start: Slow** and **Start: Fast** from the bottom bar. High score and speed preference persist automatically in `localStorage`.
- **Responsive on Any Device:** Dynamic SVG `viewBox` framing adapts across phones, tablets, and desktops with anywhere-on-screen touch controls.
- **Offline-Ready & Zero Cost:** Runs directly in the browser with no build step, framework, or backend.

---

## Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Start / Restart** | `Space`, `↑`, `W`, `Enter`, or click | Tap anywhere |
| **Jump** | `Space`, `↑`, or `W` | Tap anywhere |
| **Continuous Jump** | Hold `Space`, `↑`, or `W` | Hold anywhere |
| **Duck / Fast-Drop** | `↓` or `S` | Swipe down |

---

## Run Locally

No installation or build step required:

1. Clone the repository:
   ```bash
   git clone https://github.com/odulabs/ere-ijapa
   ```
2. Open `index.html` directly in any modern browser.

---

## Embed on a Static Site

Copy `index.html`, `index.css`, and `index.js` into a folder inside your static site (e.g. `/game/` on GitHub Pages, Netlify, Cloudflare Pages, Astro, Hugo, etc.) and embed it with an `<iframe>`:

```html
<iframe
  src="/game/index.html"
  width="100%"
  height="420"
  style="border: 0; border-radius: 16px;"
  loading="lazy"
  title="Eré Ìjàpá">
</iframe>
```

---

## Project Structure

```text
.
├── assets/
│   └── logo.svg   # Repository logo
├── index.html     # Markup and inline SVG stage
├── index.css      # Àlẹ́ / Òsán / Òru themes, weather transitions, and responsive styles
├── index.js       # Game loop, physics, SVG animation, weather, and procedural Web Audio
└── README.md
```

---

## License

MIT License — feel free to play, share, and adapt.