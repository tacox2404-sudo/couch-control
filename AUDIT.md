# AUDIT: Couch Control

Audit before publishing, using the course audit prompt (read-only inspection of files, Git status, tracked files and
the full Git history; no secret values printed). Run on the project as received, fixed, then re-checked. Finding no
issues does not prove the project is safe.

## Scope

17 tracked files, 8 commits, plus the live GitHub Pages site (HTTP 200 checked).

## Findings

| # | Finding | Type | Severity | Status |
|---|---|---|---|---|
| 1 | No secrets, tokens, keys or credentials in the tree or in any commit. The project calls a public, keyless API. | Checked, clean | n/a | Confirmed |
| 2 | No `.env`, caches, dependency folders or generated files are tracked. | Checked, clean | n/a | Confirmed |
| 3 | `.gitignore` covered only `.DS_Store`/`node_modules`-style basics. | Possible concern | Low | **Fixed**: added `.env*` (keeping `.env.example`), editor folders |
| 4 | API text is displayed as text; summaries go through an allow-list sanitizer (6 tags, attributes dropped). All `href`s are internal `#/…` links with numeric ids. | Checked, clean | n/a | Confirmed by code review |
| 5 | No Content-Security-Policy, so an injected script would not have been blocked. | Hardening | Low | **Fixed**: CSP meta tag (scripts from self only, network only to `api.tvmaze.com`, images over https). Verified with a scripted browser run of all modes: 0 console errors |
| 6 | README lacked explicit data-collection, persistence, learning and limitations sections, a how-to-run-locally note and screenshots. | Documentation gap | Medium | **Fixed**: README rewritten around the required sections; 3 screenshots added in `docs/screenshots/` |
| 7 | AI assistance was not disclosed in the README. | Documentation gap | Medium | **Fixed** |
| 8 | Git history contains the author name and e-mail of the committer (from local Git configuration), and one commit uses a machine-local address (`…@MacBook-Air-….local`). | Privacy note | Low | Disclosed, not rewritten: rewriting history of a published repository is disruptive; use a GitHub no-reply address for future commits |
| 9 | Free third-party API: availability and rate limits are outside our control. | Limitation | Info | Documented in README |

## Checks repeated after the fixes

* Local server (`python3 -m http.server`) run; Explorer (schedule, 21 rows), Roulette (SPIN returns a show) and
  Binge-O-Meter (Breaking Bad: 62 episodes, 5 seasons, 62 h) walked through with a scripted Chromium; screenshots
  taken from that run. No console errors with the new CSP.
* Live site <https://tacox2404-sudo.github.io/couch-control/> answered HTTP 200.
* Re-scan of tracked files and history for secret patterns: nothing found.

## Could not verify / remaining limitations

* No automated unit or end-to-end tests exist for this project.
* Behaviour on browsers other than Chromium, and on small phone screens, was not tested.
* GitHub repository settings (secret scanning, branch protection, Pages configuration) were not inspected.
* The CSP keeps `'unsafe-inline'` for styles because the UI sets some inline styles.
