# Christmas Card

A small interactive 3D snow globe greeting card for Christmas 2026.

**Live site:** https://christmas.sherryguan.com

Visitors land on a quiet welcome screen that asks for their name, then the globe fades in with a personalised _Merry Christmas, [Name]_ greeting. Inside the glass dome there's a stylised Christmas tree strung with warm lights and baubles, a tiny wooden cabin with glowing windows and chimney smoke, a snowman in a burgundy scarf, a few wrapped presents, and soft falling snow on a midnight blue winter sky.

Drag to look around. Tap to shake the snow. Toggle the background music with the sound button in the bottom-right.

## Project structure

```
christmas-card/
├── index.html
├── README.md
└── assets/
    └── christmas-ambience.mp3
```

The audio file at `assets/christmas-ambience.mp3` is required for background music. If the file is missing, the sound toggle button is still shown but tapping it does nothing.

## Tech

- **Three.js** (r160) for the 3D scene — all geometry built procedurally, no external 3D models
- **Vanilla HTML / CSS / JavaScript** — no framework, no build step
- **Cloudflare Pages** for hosting
- Fonts: Cormorant Garamond + Noto Serif JP from Google Fonts

Everything lives in a single `index.html` file.

## Local preview

The page loads ES modules from a CDN, so double-clicking the file in Finder won't work — modern browsers block cross-origin modules over `file://`. To preview locally:

```bash
cd christmas-card
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in a browser.

## Deployment

Connected to Cloudflare Pages via Git — any push to `main` auto-deploys to the live site within 1–2 minutes.

- `main` branch → production (christmas.sherryguan.com)
- `preview` branch → Cloudflare auto-generates a preview URL for testing

### Typical update flow

1. Replace `index.html` with the updated version
2. Commit and push to the `preview` branch
3. Check the preview URL on both desktop and mobile
4. If it looks right, merge `preview` into `main`

## Browser support

Any modern browser that supports WebGL and ES modules — Chrome, Safari, Firefox, Edge, and mobile Safari / Chrome on recent iOS and Android. The page detects touch devices and adjusts camera FOV, particle count, and pixel ratio for performance.

## Notes

- Visitor names never leave the browser — no analytics, no database, no login
- The sender signature is hard-coded in the HTML
- Snow globe interactions: drag to rotate, tap to make the snow swirl
