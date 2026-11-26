# Couch Control 📼: a retro TV control room on the TVmaze API

> **Try it now, no install:** <https://tacox2404-sudo.github.io/couch-control/>
> No account, no API key, no backend.

> **What this project demonstrates:** consuming a public **REST API** (TVmaze) from a browser app: search, schedule, random pick and statistics, with caching, rate-limit handling and safe rendering of API text.
>
> Part of a 3-project submission: [Chrome extension](https://github.com/tacox2404-sudo/momentum-chrome-extension) · [Book Scraper (scraping + Supabase)](https://github.com/tacox2404-sudo/Book-Scraper) · **TVmaze app (this repo)**

![Couch Control Explorer showing tonight's TV schedule](docs/screenshots/explorer.png)

| | |
|---|---|
| **Course project** | 3 of 3: *TVmaze API: a solution that connects to and uses the API* |
| **Stack** | Vanilla HTML, CSS and JavaScript (ES modules). No build step, no dependencies |
| **API** | [TVmaze REST API](https://www.tvmaze.com/api): free, no key |
| **Audit** | [AUDIT.md](AUDIT.md) |
| **Docs** | [docs/API.md](docs/API.md) (endpoints), [docs/VISION.md](docs/VISION.md), [docs/STYLE.md](docs/STYLE.md) |

## 1. Purpose

Couch Control answers "what do we watch tonight?" in a retro CRT / VHS-neon interface, with three modes:

| Mode | What it does |
|---|---|
| 🔎 **Explorer** | Tonight's TV schedule by country; search shows and people; open a show for cast, episodes and seasons. |
| 🎰 **Roulette** | Pull the lever, get a random show. Filter by genre, status, episode length and rating. |
| 📊 **Binge-O-Meter** | Pick a show and see total runtime, number of episodes and seasons, days and weekends needed at your daily pace, a verdict, and a rating curve per season. |

Roulette and Binge-O-Meter link into Explorer, so the fun layer always leads to the full API.

## 2. Data collection

* **Source:** the public **TVmaze API** (`https://api.tvmaze.com`). It needs no key.
* **How:** the browser calls the API directly with `fetch`. **All network calls live in one file**, [`src/api/tvmaze.js`](src/api/tvmaze.js).
* **Endpoints used:** show and people search, show details, episodes, seasons, cast, the daily schedule, the paged show index (the Roulette pool) and person credits. Full list in [docs/API.md](docs/API.md).
* **Rate limit:** TVmaze allows about 20 calls per 10 seconds per IP. The client caches responses and retries with the `Retry-After` delay on HTTP 429.
* TVmaze data is licensed CC BY-SA; attribution is shown in the app footer.

## 3. Data persistence

* **Nothing is saved on a server and there is no database.** The project is static files.
* The only storage is a **per-tab response cache** (`sessionStorage`, key prefix `tvm:`, plus an in-memory map for large pages) so repeated clicks do not repeat API calls and stay inside the rate limit. It is cleared when the tab closes.
* No cookies, accounts, analytics or personal data.

## 4. Setup and run it

Easiest: open the live link above. To run locally you only need Python 3 (or any static file server). The app uses ES modules, so it must be served over HTTP rather than opened as a file:

```bash
git clone https://github.com/tacox2404-sudo/couch-control
cd couch-control
python3 -m http.server 8000
```

Then open <http://localhost:8000>. No installation, environment variables or API keys are required, and there is nothing to configure. It needs an internet connection to reach TVmaze.

## 5. User interaction

1. **Explorer (home).** Tonight's schedule is listed for the selected region. Use the search box with the *Shows / People* switch to look things up, then click a show.
2. **Roulette.** Optionally set genre, status, episode length and rating, then press **SPIN**. Use **OPEN SHOW** or **BINGE-O-METER** on the result.
3. **Binge-O-Meter.** Type a show name, press **MEASURE**, pick the right match. Drag the *daily pace* slider to see how days and weekends change.
4. **SHARE THIS PAGE** (footer) copies the link to the current view.

| Roulette | Binge-O-Meter (Breaking Bad) |
|---|---|
| ![Roulette result](docs/screenshots/roulette.png) | ![Binge-O-Meter for Breaking Bad: 62 episodes, 62 h](docs/screenshots/binge-o-meter.png) |

**Quick check that it works:** open Binge-O-Meter, search "Breaking Bad" and pick the 2008 show. You should see 62 episodes in 5 seasons, about 62 hours in total.

## 6. Learning

* **Designing around an external API's limits.** TVmaze rate-limits at about 20 calls per 10 s, so all requests go through one client with a cache and a 429 retry. Keeping every call in `src/api/tvmaze.js` made that fix a single-file change.
* **Treating API text as untrusted.** Show summaries arrive as HTML. Instead of injecting them, the app renders all text with `textContent` and passes summaries through a small allow-list sanitizer (`safeHtml` in `src/ui/dom.js`: only `p`, `b`, `i`, `em`, `strong`, `br`, no attributes). During the handover audit a Content-Security-Policy was added as a second layer.
* **Starting from a vision and style guide.** Writing `docs/VISION.md` and `docs/STYLE.md` first kept three different modes visually and structurally consistent.

## 7. Limitations and assistance

**Limitations**

* Needs internet and a working TVmaze API; there is no offline mode. TVmaze outages or rate limits show as errors or slow loads.
* Roulette picks a random page of 250 shows (out of up to about 300 pages), filters it locally and retries a few pages if nothing matches. With very narrow filters it can occasionally find no match and ask you to spin again.
* No accounts, watchlists or streaming-availability data (out of scope, see `docs/VISION.md`).
* There is no automated test suite; the app was verified manually and, for the handover, with a scripted browser walk-through (see [AUDIT.md](AUDIT.md)).

**AI tools and external resources**

* Built as a **pair project** with the **Claude** AI coding assistant, which generated and refined much of the code under our direction.
* Data: TVmaze API (CC BY-SA). Hosting: GitHub Pages. No libraries, frameworks or copied third-party code are used.

## Structure

```
index.html          page shell and Content-Security-Policy
src/api/            TVmaze client (the only place with network calls)
src/modes/          explorer/  roulette/  binge/
src/ui/             DOM helpers, sanitizer, shared styles
docs/               API.md, VISION.md, STYLE.md, screenshots/
```

## License

MIT. See [LICENSE](LICENSE). Security contact: [SECURITY.md](SECURITY.md).
