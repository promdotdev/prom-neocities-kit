# prom-neocities-kit

Curated retro/Neocities-style web assets for AI-generated pages. Tiling backgrounds, animated GIF dividers, sparkle overlays, 88×31 buttons, pixel icons, and retro web badges.

## Assets

| Category | Count | Description |
|----------|-------|-------------|
| `backgrounds/` | 25 | Tiling background patterns — starscapes, noise textures, pixel art |
| `dividers/` | 7 | Horizontal rule replacements — animated bars, rainbow lines |
| `sparkles/` | 15 | Decorative sparkle/star animations for scatter overlays |
| `buttons/` | 15 | Classic 88×31 pixel web buttons |
| `icons/` | 2 | Small decorative pixel art icons |
| `misc/` | 4 | Retro web badges — under construction, guestbook, email |

**68 assets total · 1.2 MB**

## Usage

All assets are static files. Reference them directly via raw GitHub URLs or copy into your project:

```html
<!-- Tiling background -->
<body style="background: url('backgrounds/stars-black.gif') repeat;">

<!-- Divider instead of <hr> -->
<img src="dividers/rainbow-bar.gif" style="width: 100%; height: auto;">

<!-- Sparkle overlay (absolute positioned) -->
<img src="sparkles/star-flyer.gif" style="position: absolute; top: 20px; right: 40px;">

<!-- 88x31 button -->
<img src="buttons/vim.gif" width="88" height="31" alt="Vim">
```

## Pure CSS Retro Effects

`neocities-styles.css` provides CSS-only retro effects that pair well with the GIF assets:

- **Scrolling marquee** — horizontal text ticker
- **Blink text** — classic `<blink>` tag effect
- **CRT scanlines** — retro monitor overlay
- **Rainbow text** — animated color cycling
- **Star cursor trail** — sparkle cursor with CSS
- **Pixel border** — chunky 3px dashed border
- **Guestbook textarea** — retro styled form input
- **Hit counter** — visitor counter badge style
- **Geocities table** — classic table layout with cell borders
- **Under construction banner** — yellow/black hazard stripe

See [`neocities-styles.css`](neocities-styles.css) for all classes and usage examples.

## manifest.json

Every asset is indexed in `manifest.json` with format, file size, and tags for programmatic filtering:

```json
{
  "categories": {
    "backgrounds": {
      "assets": [
        {
          "file": "backgrounds/stars-black.gif",
          "format": "GIF",
          "size": 10240,
          "tags": ["dark", "animated", "stars", "space", "tile"]
        }
      ]
    }
  }
}
```

## Sources

Assets sourced from the public Neocities/GeoCities preservation ecosystem:

- [pixelmoondust.neocities.org](https://pixelmoondust.neocities.org) — curated retro tiles
- [rivendell.neocities.org](https://rivendell.neocities.org) — background collection
- [GifCities (Internet Archive)](https://gifcities.org) — GeoCities GIF archive
- [cyber.dabamos.de/88x31](https://cyber.dabamos.de/88x31/) — 88×31 button collection
- [Web Archive](https://web.archive.org) — GeoCities preservation

## License

These assets are sourced from the public GeoCities/Neocities preservation commons. They are provided as-is for creative and educational use. Original creators retain their rights where applicable.
