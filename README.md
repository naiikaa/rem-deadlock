# Rem — Deadlock Dream Familiar (PSX)

A PS1-style low-poly fan scene of Rem from Valve's *Deadlock*: a sleepy dream-world kid in an open patchwork pajama coat and a floppy nightcap. He holds his Long Night candle on a copper saucer and his lucky star pillow, with two Lil Helpers hopping behind him. Proportions, colours and clothing pattern follow the in-game model. It all runs from a single HTML file.

▶ Live: https://naiikaa.github.io/rem-deadlock/

## Controls

| Input | Action |
|---|---|
| `1`–`8` or click a button | Ask Rem a question; he plays the line once, then goes back to idle |
| Drag | Orbit the camera |
| Scroll | Zoom |
| `Space` / click elsewhere | Finish the current sentence |
| `M` | Mute or unmute |

## Style spec

- Rem with candle and pillow: **300** tris. Two Lil Helpers: **140**. World: **248**. The HUD shows all three.
- Flat-shaded meshes. Every material, Points and Lines included, goes through `psx()` vertex snapping.
- Every texture is a 64×64 canvas painted in code, with `NearestFilter` and no mipmaps. No image files.
- The 3D view renders 540 px tall and is upscaled with `pixelated`. A post pass applies a 35 % cross soften and a 4×4 Bayer dither at 10 levels per channel.
- All audio is synthesized with Web Audio. It starts on your first click or key press.
- three.js 0.160.0 is loaded from unpkg through an importmap.

## Run locally

Open `index.html`, or run `python3 -m http.server` and browse to `http://localhost:8000`.

## License

MIT. See [LICENSE](LICENSE). This is a fan work: Rem and *Deadlock* belong to Valve Corporation.
