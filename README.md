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

## December challenge calendar (`advent`)

Shows from Dec 1 to Dec 31, right under the profile (races stay below). Gone on Jan 1. Runs on Chicago time for every viewer.

| Door | Shows |
|---|---|
| Future day | `?` |
| Today, before `dropTime` | red wrapped gift with a countdown |
| A day you've added, from its `dropTime` on | opened card: title, result, watch buttons (unwraps the first time each viewer sees it) |
| Past day not added yet | dashed "Soon" |
| Day 25 (`finale: true`) | full-width banner with a gold star; the Christmas Day finale |

Teaser: with `showFrom` set (e.g. the day before `start`), the calendar appears early with every door shut and Day 1 as the gift counting down to the first drop.

### Donate card (`advent.donate`)
A solid red card above the doors that links to the Toys for Tots Chicago fundraiser.
- `url`: the DonorDrive campaign page (chicago-il.toysfortots.org → "Fundraise Locally"). `""` hides the card.
- `title`, `note`: the two lines of text on the card.
- `until`: last day it shows (Chicago time). Set to `2026-12-25`, so it hides itself on Dec 26 even if nobody touches the config. The calendar stays up through Dec 31.

Settings: `title`, `start`, `showFrom`, `dropTime` (24h, Chicago; also shown in the subtitle), `finale`, `suggest` (the "Got a challenge for me?" DM link, `""` hides it), `playlist` (optional "Watch every episode" link), `snow`.

### Daily routine
After the episode is posted, add one line to `days` and push:

```js
{ day: 1, title: "Milk mile dressed as Santa", result: "9:58", ig: "https://instagram.com/reel/...", yt: "https://youtube.com/shorts/...", tt: "https://tiktok.com/@lifeoflucalisti/video/..." },
```

Only `title` is required; missing platform links just don't get a button. The door fits about 8 characters of `result` (e.g. `"10 mins"`). For more stats, add `detail`, which shows on the tap-open card instead, e.g. `result: "59 mi", detail: "59 mi · 3,300 ft · 3h 48m"`. Add `failed: true` to show the result in red instead of green. Day 25 uses the same format.

### Keep the plan private
- The challenge plan lives outside this repo (`~/Content/projects/2026-12-01_xmas24-24-days-of-challenges/README.md`).
- `config.js` is public, so only add a day on its day. The checker **fails the deploy** if a day's date is still in the future in Chicago.

### Preview any day
Add `?day=8` to the URL (Dec 8 at 2pm Chicago). Add `&time=17:58` to choose the time, e.g. to watch the countdown hit zero. `?day=0` = before it starts, `?day=25` = the finale.

## How it's built
- `site/index.html`: page shell, plus a strict Content-Security-Policy (no inline scripts/styles; fonts from Google Fonts only).
- `site/app.js`: profile, link cards, race flip clocks.
- `site/advent.js`: the December calendar, gift countdown, episode card, unwrap, snowfall. Loads after `app.js` and reuses its helpers.
- `site/style.css`: light/dark tokens at the top.
- `index.html` loads the CSS/JS with `?v=YYYY-MM-DD`. When you change `style.css`, `app.js` or `advent.js`, bump that date (all four tags) so browsers don't mix a new file with an old cached one.
- `scripts/check-config.js`: run in CI before every deploy.
- `.github/workflows/deploy.yml`: pinned actions, least-privilege permissions, deploys only from `main`.
