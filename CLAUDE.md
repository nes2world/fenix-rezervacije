# Fenix table reservations: developer notes

Public, mobile-first page showing table bookings for Bilijar klub Fenix
(league "Novogodišnja Liga Fenix 2026", bilijar.club tournament 5804, groups A/B).

- Live: https://nes2world.github.io/fenix-rezervacije/ (GitHub Pages, branch `main`, root)
- Data: Google Sheet "Fenix – rezervacije stolova",
  id `1aPrJ6_t-gDBpdURvcR_fXI60-AuIy_spjgJLd3BwcWE`, shared "anyone with link: Viewer".
  - Tab **Rezervacije** (gid 0): Tip, Grupa, Datum, Od, Do, Sto, Ime / igrači
  - Tab **Stolovi** (gid 1): Datum, Sto, Od, Do, Napomena (empty Datum = regular hours;
    dated row overrides that table for that day; dated row with empty times = closed)
- Everything is in `index.html` (no build step). Staff edit only the sheet.

## How it works
- Reads each tab as CSV via `gviz/tq?tqx=out:csv&headers=1&sheet=<tab>`, falling back to
  `export?format=csv&gid=<gid>`. `headers=1` matters: without it gviz merges rows with an
  empty first cell into the header.
- Columns are found by header name (regex), so column order can change; renaming a header breaks it.
- 12 s timeout per request, retry every 15 s on failure, refresh data every 2 min, re-render every 1 min.
- Timeline per table (`.tbl` card): free gaps only inside that day's hours; bookings outside
  the hours stretch the timeline but add no free time. Free gaps < 90 min marked "kratko za meč".
- League = green block (default 90 min if no end), regular reservation = blue (default 180 min).
  Group shown as a coloured dot in the tag (A red, B blue, like the tournament page).
- Day strip: today + 20 days, swipe / arrow keys to change day. "puno" when no free time.

## Decisions (from the user)
- Must not live on claude.ai. Staff enter bookings in the sheet; players don't book themselves.
- No free-hours totals. No separate "Van redovnog termina" list. Subtle (not solid) group colours.
- Mobile first; tables stacked on phones, side by side on desktop.

## Testing
- `node --check` on the extracted `<script>`.
- Headless screenshots: `~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell --headless --no-sandbox --window-size=360,1500 --virtual-time-budget=10000 --screenshot=out.png http://localhost:PORT/`
  served from a copy with `python3 -m http.server`. Kill the server by PID, not pkill.

## Ideas / open items
- Do the 16–24 / 16–18 hours also apply to regular reservations? (not answered)
- Show the same board on the club tablet via Club Stream (~/personal/billiar-club-live).
- Offer the page to the bilijar.club owner as a built-in reservation feature.
- Past days are not viewable; add if wanted.
- Logo is low-res (230×240); swap for SVG/large PNG if available.
- Phone stuck on "Učitavam rezervacije" was fixed with timeout/fallback but never confirmed on the user's phone.
