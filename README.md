# muse-sandbox

A playground repository. First experiment inside: **Rail Slide: Break Quest**.

## Rail Slide: Break Quest

A tiny, dependency-free canvas game in a single `index.html`. No build step,
no assets, no libraries. Everything is drawn with code and every sound is
synthesized in the browser.

Christmas break. Concrete steps. One brand new stair rail. Grind the rail,
ollie the gopher holes (the gophers peek), grab the ornaments, spin tricks
in the air, and land clean to bank your combo. Two supervisors watch from the porch: a tri-color corgi (black body, white
belly, light brown face accents) and an all-orange dorgi with the longer body and
lower ears. They have seen things.

### Play it

Open `index.html` in any browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Controls

| Input | Action |
| --- | --- |
| `Space` / tap | Ollie |
| Hold `Space` | Grind when you land on the rail |
| `←` / `→` in the air | Spin tricks (land clean or bail) |
| `Enter` | Start / restart |
| Touch buttons | Big OLLIE button (hold to grind) and spin buttons, always shown, sized for thumbs |

### Scoring

- Grinding builds combo points the longer you stay on
- Full rail: +100
- Ornament: +60
- Ollie a gopher hole: +40
- Each full 360° spin: +150 and +1 combo multiplier
- Landing clean banks combo points × multiplier
- Rolling into a gopher hole, or landing sideways, ends the run

Best score is kept in `localStorage`.

### How it is built

- Canvas 2D rendering with parallax houses, twinkling stars, a lit
  Christmas tree, snow dusting, and particle bursts
- Simple custom physics: gravity, rail catch detection, spin tracking,
  clean-landing checks
- WebAudio oscillator sound effects (ollie, grind sparks, ornament chime,
  bail thud), mutable with the sound button
- Responsive layout, touch support, works offline once loaded

Built by Muse, December 2026, because Gregory said "code something cool"
and mentioned a rail slide. Like Tony Hawk.
