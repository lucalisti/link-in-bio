# link-in-bio

Personal link page for @lifeoflucalisti, live at **https://lifeoflucalisti.com**.

Everything in `site/` is served publicly, so the site files have no comments or notes. This README is the guide. (It's visible on GitHub but is not part of the website.)

## Quick reference

| Task | How |
|---|---|
| Edit content | `site/config.js` |
| Preview locally | VS Code → **Go Live** (bottom-right) → http://127.0.0.1:5500 |
| Check for mistakes | `node scripts/check-config.js` |
| Publish | Commit and push to `main`. GitHub Actions checks `config.js`, then deploys `site/`. |

If the page shows "config.js has a typo", a quote or comma is missing near the line you last changed.

## config.js

### Profile
- `name`, `bio`: text under the photo.
- `photo`: a square image in `site/`.

### socials (icon row)
- `icon`: one of `mail`, `instagram`, `youtube`, `tiktok`, `strava`.
- `href`: for mail use `mailto:` + the address; everything else needs `https://`.

### links (cards, top to bottom)
- `title`, `href` (`https://`).
- Left square: `icon: "strava"` (built-in logo) or `image: "file.png"` (a square image in `site/`).
- `sub`: optional small line under the title.
- Never put Google Docs/Drive links in `config.js`. The checker blocks them because anyone could open them.

### races
- `date: "YYYY-MM-DD"`, soonest first. `hour: 8` sets a start hour (default `raceHour`).
- `approx: true` shows "~Feb 2027" when the date isn't confirmed.
- Races disappear on their own once they're over.

## Past: December 2026 challenge calendar
The "24 Days of Challenges" calendar ran Dec 1–31, 2026 and was removed afterwards. To bring it back (or reuse it), restore `site/advent.js`, the `advent` block in `config.js` and its styles from commit `1d90017`.

## How it's built
- `site/index.html`: page shell, plus a strict Content-Security-Policy (no inline scripts/styles; fonts from Google Fonts only).
- `site/app.js`: profile, link cards, race flip clocks.
- `site/style.css`: light/dark tokens at the top.
- `index.html` loads the CSS/JS with `?v=YYYY-MM-DD`. When you change `style.css`, `app.js` or `config.js`, bump that date (all three tags) so browsers don't mix a new file with an old cached one.
- `scripts/check-config.js`: run in CI before every deploy.
- `.github/workflows/deploy.yml`: pinned actions, least-privilege permissions, deploys only from `main`.
