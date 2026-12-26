# Slatee

Personal sports schedule app (called Game Day until Dec 2026; the repository, web address, localStorage keys and calendar UIDs keep the old name on purpose), used mostly on an iPhone. One static page, no build step, no dependencies beyond a Google Font.

## Files

- `index.html`: everything (CSS, HTML, data, script). Keep it plain and unminified.
- `icon.svg`: the app icon. After changing it, export it again at 180×180 with no transparency as `apple-touch-icon.png`.
- `updates.json`: schedule changes merged over the built-in data on load. Format is in README.md.

## What the owner wants

- A clean, sleek, modern look: near-black background, gray cards, white text, color only from teams and small league dots.
- Toggles for sports and favorite teams, a way to see every game in a league, and alerts for favorite teams and events.
- Every feature must work at 375px wide with no sideways scroll.

## How index.html is organized

- `T` / `team`: teams per league as `ABBR|City|Name|color`. `G`: games. `E`: dated events, tournaments and races.
- `season(...)` loads NHL and NBA as `MMDD`, then an Eastern time (`19`, `1930`) followed by `AWAY@HOME` games. `#note` adds a note. US clocks change on 2027-03-14 and the loader handles it.
- PWHL lines: `*` means venue TBD, `?` means time TBD.
- `O`: F1 circuit outlines (plus Watkins Glen), from f1-circuits, MIT. Keep the notice. `OV`/`SH`: simplified NASCAR oval diagrams.
- `HV`: home venues, in the same order as `T`. `NV`: neutral-site venues by game note. `PL`: venue drawings per sport, drawn by `place()`.
- `scores()`: polls ESPN every 30 seconds while a game is on and sets `g.sc`. It is skipped inside Claude. `on(g)` and `over(g)` say if a game is in progress, or final or postponed. `live(g)` and `evLive(e)` are false once it has ended, and ended items are never shown.
- `refresh()`: outside Claude, loads ESPN's next 7 days through `merge()` and caches them in localStorage key `gameday-feed`.
- `g.tv`: channels for the coming week, set by `setTV()` from the `tv` list `refresh()` caches. `watch(g)` is the short form, `tvAll(g)` the full list in an opened game. ESPN+ next to local channels means it is blacked out locally, so it goes under "Outside local areas".
- `S.on`: leagues the owner follows, set only in Settings, like favorites (a team page also has a star). Buttons elsewhere link there with `data-go`. Anything new that lists games, events or teams must respect it. Team search covers every league, and starring a team turns its league on.
- Settings has sub tabs `ST` (alerts, teams, leagues, scores), each a `#st-…` panel. `S.st` is the open one.
- My mix (`mix()`): Your teams, On now, the next day of games, then later days folded. Rows stay slim: tapping the time opens the venue drawing and notes.
- `S.hs`: hide scores. Show a score, game clock or anything else that hints at the result only when `shown(g)` is true, never just `pts(g)`.
- A Content-Security-Policy is added by the first script in `<head>`, outside Claude only. Contacting a new site means adding it there.
- `S`: saved state in localStorage key `gameday`. `S.n` is the migration version. When adding a league, bump it and add the league to `S.on`, so existing users see it. Never rename saved ids.
- `draw()` re-renders everything. `merge()` applies updates.json and must strip markup from its values.

## Where it runs

- The public site is https://jakejones55.github.io/game-day-schedule-/, served by GitHub Pages from the branch `claude/amazing-hamilton-wqe9hq`. A push there goes live in a minute or two. Live scores work only here. Calendar import is confirmed on the owner's iPhone.
- The Claude copy is a private Claude artifact: https://claude.ai/artifact/RNGQkKmr4dAiSfrqAkN4bv
- Pushing here does not update that artifact. It has to be republished with the new `index.html`.
- A daily scheduled task (4:41 AM Eastern) rewrites `updates.json` in the artifact only. Never overwrite the artifact's `updates.json` with the copy in this repository, and keep the format compatible.
- Artifact pages can't fetch other sites or load remote images. "Add to calendar" uses the artifact `downloads` capability inside Claude and a normal browser download (`saveFile()`) everywhere else.

## Checks

- Open it with `python3 -m http.server`, then test at 375px: every league tab, month buttons, a team page, game bells, and the alerts file.
- NHL teams play 84 games and NBA teams 82. After changing schedule data, count games per team.

## Known gaps and ideas

- MLB has key dates only (lockout since Dec 2, 2026). No 2027 games are loaded.
- Most IMSA tracks and NASCAR road courses have no drawing, so those rows don't expand. Golf uses one generic hole drawing.
- Satellite map links were removed at the owner's request. Don't add them back.
- Ideas discussed: live scores with a spoiler option, where to watch, Home Screen widget, month calendar view, must-watch tags, free-night finder, watch log, more sports, favorite golfers and drivers.
