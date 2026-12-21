# Nishtha Vasisht — 3D portfolio

A scroll-driven 3D portfolio set in Ludhiana, Punjab. It starts at the canal by Ghanta Ghar and moves through Chaura Bazaar, a scooter ride along South City Road, the mustard fields, a skydive past the project cards, and ends at a bicycle square with contact links.

## Stack

- HTML, CSS and JavaScript, no framework and no build step
- Three.js r158 on WebGL, loaded from jsDelivr
- Custom GLSL shaders for light, water, sky, brick and cloth
- Web Audio API for the music and sound, generated in the browser
- Fonts: Zen Dots, Lexend and Baloo Paaji 2

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `nish.json` | 3D avatar model |
| `skin.jpg`, `hair.jpg` | Avatar textures |
| `me.webp` | Portrait used in the About and Contact scenes |
| `blink.webp` | Blink frames for the portrait |

## Run locally

The page loads its assets with `fetch`, so it must be served over HTTP. Opening the file directly will not work.

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy

It is a static site, so any static host works:

- **GitHub Pages:** go to Settings → Pages, choose "Deploy from a branch", then pick `main` and `/ (root)`.
- **Vercel or Netlify:** import the repository with no build command and `.` as the output folder.
