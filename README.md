# PWA Icon Forge

Turn one image into a complete PWA and favicon icon set. Everything runs in your browser; nothing is uploaded.

**Live → [afonsobranco.github.io/pwa-icon-forge](https://afonsobranco.github.io/pwa-icon-forge/)**

## What it does

- **Input**: drag and drop, pick, or paste an SVG, PNG, JPG or WebP (pasting SVG markup as text works too). Warns when a raster is smaller than 512 px or not square.
- **Controls**: transparent or coloured background, padding, corner radius for the plain icon, and a separate safe-zone padding for maskable icons, with the 80% safe-zone circle overlaid.
- **Previews**: iOS home-screen tile, Android circle and squircle masks, desktop icon, a browser tab with the favicon, and the 16 and 32 px favicons at actual pixels, on light and dark backgrounds.
- **Output** (one ZIP, or file by file):

| File | Size | Notes |
|---|---|---|
| `favicon.ico` | 16, 32, 48 | PNG-compressed ICO entries |
| `favicon.svg` | scalable | Only when the input is SVG; wraps it with the same background, padding and radius |
| `favicon-16.png`, `favicon-32.png` | 16, 32 | |
| `apple-touch-icon.png` | 180 | Always opaque, square (iOS adds its own mask) |
| `icon-192.png`, `icon-512.png` | 192, 512 | `purpose: any` |
| `maskable-192.png`, `maskable-512.png` | 192, 512 | Opaque, full bleed |

- **Code**: the `<head>` tags and the `manifest.webmanifest` `icons` array, with an optional path prefix and copy buttons.

## How it works

- Raster images are kept as a 1024 px master and scaled down in halving steps before the final resample, so small sizes stay crisp. SVGs are drawn as vectors at each target size.
- The ZIP is written by a small built-in writer (stored entries + CRC32). No libraries, no build step.
- The app is itself an installable PWA. Its service worker is scoped to `/pwa-icon-forge/` and only touches caches named `pwa-icon-forge-*`. Its icons in `icons/` were made with the tool from `icons/logo-source.svg`.

## Run locally

Serve the folder with any static server, e.g.

```bash
npx serve .
```

## License

MIT
