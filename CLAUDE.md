# Training dashboard

One file, no build step: `index.html` (vanilla JS, CSS and SVG), hosted on GitHub Pages from `main`.

## Two modes, same file
- **Shared app** at the address in `HOSTED.at`. No server. Works without an account; watch sync uses Intervals.icu OAuth with PKCE once `HOSTED.clientId` is set.
- **Personal copy** at any other address. Uses the owner's own Intervals.icu API key, and optionally Garmin through `.github/workflows/garmin.yml` and `garmin_pull.py`.

## Rules
- This repo is public. Never commit personal details, keys, tokens or a client secret.
- Never ask for a personal API key on the shared app. Intervals.icu's API terms require OAuth there.
- Advice stays conservative: no push days without enough history, no hard sessions before `PUSH_WEEK`, none ever when `CFG.caution` is set.
- All browser storage goes through `store`. New settings need a default in `CFG_DEFAULT`, so existing users don't break.
- Keep files at the top level, except the workflow.
- Plain, short wording. If data handling changes, update `privacy.html`.

## Where things are (search `index.html`)
`QUIZ` first-time questions · `shapePlan` answers to weekly mix · `phase` and `planWeek` the plan · `coachCall` the daily decision · `startSignIn` OAuth

## Test before pushing
`npm i playwright-core && CHROME=/path/to/chrome node test.js`
Everything is simulated; no real account is used.
