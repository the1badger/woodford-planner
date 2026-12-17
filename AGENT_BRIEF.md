# Brief: load the real Woodford 2026/27 programme into the planner app

## Goal
Collect the **complete** Woodford Folk Festival 2026/27 programme (27 Dec 2026 – 1 Jan 2027, Woodfordia,
Queensland) from the official site using Chrome, and publish it as `programme.json` in the root of this
repository (`the1badger/woodford-planner`, branch `main`). The app picks that file up automatically.
You should not need to change the app's code.

Start page: https://woodfordfolkfestival.com/programme/

## Background — what's already done
- `index.html` is a finished, tested, standalone web app (no build step, no dependencies). It is hosted with
  GitHub Pages at https://the1badger.github.io/woodford-planner/ (the owner switches Pages on in the repo settings).
- On opening, the app fetches `programme.json` from beside itself and loads it, unless the user imported
  their own data. Settings › "Check for programme update" forces a reload. If the `version` value has not
  changed, the app does not reload the file.
- The site sits behind a Cloudflare bot check, so plain HTTP fetching and scripts fail. That's why this needs
  a real Chrome session. **Do not try to get round Cloudflare** (no spoofed user agents, headless scraping
  services or similar). Work through the normal browser session, at a polite pace.

## Output format — `programme.json`
```json
{
  "version": "2026-12-20a",
  "updated": "2026-12-20",
  "source": "https://woodfordfolkfestival.com/programme/",
  "events": [
    {
      "id": "stable-unique-id",
      "title": "Act or session name",
      "venue": "Venue name exactly as the festival writes it",
      "start": "2026-12-28T14:30:00+10:00",
      "end": "2026-12-28T15:30:00+10:00",
      "category": "e.g. Concert, Workshop, Comedy, Talk, Children's",
      "description": "Plain text blurb, no HTML",
      "image": "https://woodfordfolkfestival.com/....jpg",
      "url": "https://woodfordfolkfestival.com/... (the act's own page, if any)"
    }
  ]
}
```

Rules:
1. **One entry per performance**, not per act. An act playing three times gives three entries.
2. **Times are Queensland time, offset `+10:00`, all year** (Queensland has no daylight saving).
   A set from 11:30pm to 1am ends the *next* calendar day. Write the real end date, e.g. `2027-01-01T01:00:00+10:00`.
3. **`id` must be stable across re-runs.** Favourites are saved by id, so if ids change, people lose their stars.
   Use the festival's own event/session id if the page or its data exposes one. Otherwise build one from
   `slug(title)-YYYYMMDD-HHMM-slug(venue)`.
4. Use **exact, consistent venue names.** The app groups venues and pins them on the map by matching the name exactly.
   Check that the same venue isn't spelled two ways.
5. `end`: if the programme gives no end time, leave the field out. The app then assumes 60 minutes.
   Don't invent end times.
6. `image`: the full absolute address of the act's photo on the festival site. Leave it out if there's none.
   Don't download or re-host images.
7. Leave out anything that isn't a programmed session (ticket info, sponsors, food stalls),
   unless it has a time and a venue and festival-goers would want it in a timetable.
8. Don't invent or guess anything. If a field isn't on the site, leave it out.

## Suggested approach
1. Open the programme in Chrome and work out how it is structured before collecting anything: by day, by venue,
   by act, or one long filterable list. Check whether the page loads its data from a JSON/API request
   (look in the network requests). If so, reading that response in the browser is far more reliable than
   scraping the visible text. Also look for `application/ld+json` blocks with schema.org `Event` data.
2. Collect every day (27 Dec – 1 Jan) and every venue. That includes children's (Tinlids), workshops, talks
   and the opening and closing ceremonies, as well as music.
3. Build `programme.json` (a small script is fine), then check it with the steps below.
4. Commit and push straight to `main`. No pull request is needed. Commit message:
   "Add 2026/27 programme data (N events, M venues)".

## Checks before you push (report the results)
- The JSON parses. Every event has `title`, `venue` and `start`. Every `start` ends in `+10:00`.
- All starts fall between `2026-12-27T00:00+10:00` and `2027-01-02T06:00+10:00`.
- No `end` is earlier than its `start`.
- No duplicate `id`s. No exact duplicate rows (same title, venue and start).
- Counts per day and per venue look sensible. List them in your report, along with every distinct venue name,
  so near-duplicate spellings stand out.
- Spot-check at least 10 random events against the live site (title, day, time, venue). Say which ones you checked.
- Press coverage mentions more than 1,500 programmed sessions and about 25–27 venues. If your total is far below
  that, say so and explain why rather than pushing it as complete.
- Open the app locally (`python3 -m http.server` in the repo, then http://localhost:8000/), go to
  Settings › Check for programme update, turn on Preview time for, say, 28 Dec 2pm, and confirm that
  "On soon", Search and Venues look right.

## Also wanted, if available
- **Site map**: the address of the official festival site map image or PDF. Don't add it to the app. Just report
  where it is, so the owner can screenshot it into the app's Map tab.
- Anything on the site that changes the plan, for example that times are "subject to change", or that there is
  an official festival app.

## Don't
- Don't change `index.html`, `sw.js` or the manifest unless something is actually broken. If it is, explain the fault first.
- Don't add tracking, analytics, outside libraries or a build step.
- Don't put personal data in the repository. It is public.

## Report back
Total events, number of venues, per-day counts, the full venue list, how the data was obtained (API or page
text), anything skipped or uncertain, the spot-check results, and the commit link.

## Updating later
If the festival changes the programme, re-run the collection, keep the ids stable, change `version`
(for example `2026-12-26a`) and push. Phones pick up the new version the next time the app is opened with signal.
