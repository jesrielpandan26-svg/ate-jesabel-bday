# Ate's Birthday Site 🎂

## Run it on localhost

Put `index.html` in a folder (add a `photos/` folder next to it if you have pictures), open a terminal in that folder, and run **one** of these:

```bash
npx serve .                  # Node → http://localhost:3000
python3 -m http.server 8000  # Python → http://localhost:8000
```

Or in VS Code: install **Live Server**, right-click `index.html` → "Open with Live Server".

> Use localhost rather than double-clicking the file, so the photos and Mom's video load properly.

## Make it hers

Open `index.html` and edit the `CONFIG` block near the bottom:

- `name`, `fullName`, `birthdate`, `tagline`, `from`
- `candleStyle`: "number" (gold 2 and 9) or "classic" (striped candles), and `cakeText` (the name on the cake)
- `photos`: put images in `photos/` and list them with captions
- `reasons`: flip cards
- `letter`: separate paragraphs with a blank line

## Show it on other devices (same Wi-Fi)

Run `python3 -m http.server 8000`, find your computer's IP (`ipconfig` on Windows, `ipconfig getifaddr en0` on Mac), then open `http://YOUR-IP:8000` on a phone.
