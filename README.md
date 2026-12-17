# Woodford 26/27 Planner (unofficial)

A standalone web app for planning the Woodford Folk Festival, 27 Dec 2026 to 1 Jan 2027.
It shows what's on now and in the next few hours, lets you search acts and venues, star acts, get
reminders before they start, and find venues on a map picture you add once.

Everything is stored on the phone. Nothing is sent anywhere.

## Files
- `index.html` – the whole app (works on its own)
- `sw.js` – lets it work offline once installed
- `manifest.webmanifest`, `icon-*.png` – Home Screen install details

## Getting the programme in
Settings › Import file… accepts:
- **CSV** with a header row: `title, venue, date, start, end, category, description, image, url`
  (alternative names such as act/artist, stage, time, genre also work). Dates like `28/12/2026`,
  `2026-12-28` or `Mon 28 Dec`; times like `14:30` or `2:30pm`. Always Queensland time.
- **JSON** – a list of objects with the same fields, or schema.org Event data. An optional `listen` list,
  `[{"name": "Artist", "kind": "spotify" | "website" | "youtube", "url": "https://…"}]`, adds
  "Listen before you go" buttons (taken from the artist links on the festival site).
- **A saved web page** containing schema.org Event data.

## Installing on iPhone / iPad
Live at https://the1badger.github.io/woodford-planner/ — open it in Safari,
tap Share › Add to Home Screen.
