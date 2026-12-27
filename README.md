# storyplane-assets

Static CDN image library for [STORYPLANE](https://github.com/Ridamsanghvi/storyplane), served over jsDelivr via `manifest.json`.

## Folder Structure

- `assets/cards/` — Vertical `1080x1920` story backdrop textures (`denim-jeans.jpg`, `minimal-stone.jpg`, etc.)
- `assets/stickers/` — Transparent PNG stickers, lights, Spotify IG music slots, pink coquette items, and `2026` badges
- `assets/posters/` — Graphic prints and retro anime posters
- `assets/samples/` — Default sample photos for quick preview testing
- `manifest.json` — Runtime asset catalog loaded directly by the STORYPLANE web app

## Adding New Assets Without Rebuilding the App

1. Upload `.png` or `.jpg` files into the matching folder under `assets/`.
2. Add their metadata entries inside `manifest.json`.
3. Commit and push to `main` (STORYPLANE reads `manifest.json` dynamically from jsDelivr CDN).
