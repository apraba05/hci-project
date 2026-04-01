# SYNESTHESIA OS

> *A fake operating system designed for a species that perceives the world completely differently from humans.*

A single-file, self-contained interactive art project built for an HCI course. Every conventional OS interaction has been replaced with a synesthetic, cross-sensory, or absurdist alternative — running entirely in the browser with no dependencies.

---

## Authors

- **Ashan Prapaharan** — 251341572
- **Sai Srinivas Vankadari** — 251359451

---

## How to Run

Open `synesthesia-os.html` directly in any modern browser, or serve it locally:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080/synesthesia-os.html
```

No build step. No dependencies. No frameworks.

---

## The Seven Interactions

### 1. Volume Control — Thermal Audio Controller
Instead of a slider, volume is controlled by a **mercury thermometer**. Drag the tube up or down to raise or lower the heat. The readout displays heat-words (`absolute zero`, `lukewarm`, `scalding`, `plasma-hot`) instead of numbers. Mercury colour shifts from cold blue to incandescent orange.

### 2. File Deletion — Memory Vault
Files cannot be dragged to a trash can. To erase a file, you must **draw a slow inward spiral** over it with your mouse. The file fades as the spiral tightens. Release before completing the ritual and the file is restored. A path-geometry algorithm tracks rotation count and radial inward movement to validate the spiral.

### 3. Clock — Chrono-Empathy Module
Time is not displayed as digits. Instead, the current hour maps to a **poetic emotional description** — e.g. `late-afternoon dread`, `wolf hour · when logic dissolves`, `the liminal hour before hunger arrives`. Updates every real minute, fading between phrases.

### 4. Text Input — Pneumatic Scriptorium
There is no keyboard input. To write, you **hold the spacebar** (simulating a held breath) and release. The duration of the hold maps to one of 8 glyphs in a custom breath-language (`⌁ ⌂ ⌃ ⌇ ⌈ ⌉ ⌊ ⌋`), each representing a different quality of breath — from `whisper` to `eternity`. A legend is displayed in the window. Backspace erases the last glyph.

### 5. Window Resizing — Gravitational Pull
Two windows (`MASS OBJECT α` and `MASS OBJECT β`) drift slowly across the screen. When your cursor approaches the gap between them, they **repel each other**. When they drift too far apart, they attract. **Double-click** a window to lock it in place — it glows green when locked.

### 6. Notifications — Intrusive Thoughts
There are no notification banners. Instead, **translucent ghost-text phrases** drift slowly across the screen at random angles, fading in and out (`did you save?`, `someone is watching`, `this was a mistake`). **Hover over a thought for 2 seconds** and it dissolves.

### 7. Shutdown — Farewell Ceremony
Clicking the `⏻` button in the top-right corner initiates an **8-second shutdown ritual**. Each window bows and dissolves one by one. The screen fades to black. A single white dot appears and fades — and the machine is gone.

---

## Design Direction

- **Aesthetic:** Retro-futurist "alien bureaucracy" — aged CRT scan lines, muted amber/green phosphor palette, film grain overlay, heavy vignette
- **Fonts:** `VT323` for UI chrome, `Share Tech Mono` for labels, `IM Fell English` (italic) for poetry/clock
- **Motion:** Everything is deliberate and slow — nothing snaps, everything drifts or dissolves
- **Palette:** Deep amber (`#ffb347`), phosphor green (`#39ff14`), near-black (`#030300`)

---

## Technical Notes

- Single `.html` file — all CSS and JS inline
- Vanilla HTML/CSS/JS only — no frameworks, no bundlers
- One external dependency: Google Fonts (loaded via `<link>`)
- Film grain rendered via `<canvas>` with randomised per-pixel alpha, refreshed at ~13fps
- Spiral detection uses unwrapped angle accumulation + radial centripetal analysis
- Gravitational physics uses per-frame velocity integration with damping and wall bounce
- Works in any modern browser (Chrome, Firefox, Safari, Edge)
