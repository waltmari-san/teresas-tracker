# Spins

A Letterboxd-style album diary for Teresa. Albums only for now.

- Rate albums from 0.5 to 5 stars, with an optional written review and the date you listened.
- **Home** has search, new releases in her genres and suggestions per genre (asked once on first open, changeable in Settings).
- **Diary** shows everything recently rated, newest first, grouped by month. Logging an album again counts as a relisten.
- **Lists** for rankings like a Top 20, with up/down reordering.
- **Stats** shows totals, the rating spread and most-logged artists, plus backup export/import.

Album search uses the [MusicBrainz](https://musicbrainz.org) API (kept to about one request a second); covers come from the [Cover Art Archive](https://coverartarchive.org).

## How it runs

Plain static files, no build step: `index.html` (all code and styles), `manifest.webmanifest` and `sw.js` make it installable and usable offline. Host on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

On Android: open the site in Chrome, tap ⋮ → **Add to Home screen** / **Install app**.

## Where data lives

Ratings, reviews and lists are saved in the browser on each device (localStorage). Phone and computer do not sync yet: use **Settings → Export backup** and **Import backup** to move data, and export now and then as a safety copy.
