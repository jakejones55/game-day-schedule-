# Slatee

A personal sports schedule for the NHL, PWHL, NFL, NBA, MLB, PGA Tour, F1, IMSA and NASCAR Cup.

## Features

- Switches for the leagues you follow. A league that is off disappears from tabs, games, events, teams, alerts and scores until it is turned back on
- League tabs, plus My mix for your own combination
- Favorite teams and a page for each team
- Alerts for favorite teams, single games and big events, exported as a calendar file
- Games in progress move to the top, tinted in both teams' colors, with live scores for the NHL, NFL, NBA and MLB
- Where to watch: national, local and streaming channels for the coming week of NHL, NFL, NBA and MLB games, when ESPN lists them
- Hide scores in Settings, for watching later. Tap a game to reveal its score
- Finished games and events disappear on their own
- Home venue and a simplified drawing for each game
- Track maps for F1 circuits and simplified diagrams for NASCAR ovals

## Files

- `index.html`: the whole app, including the schedules loaded on Dec 25, 2026
- `icon.svg`, `apple-touch-icon.png`: the app icon, and the 180px copy the iPhone Home Screen uses
- `updates.json`: schedule changes the app applies when it opens

There is no build step. Because the app fetches `updates.json`, open it through a web server:

    python3 -m http.server

Then go to http://localhost:8000.

## updates.json

Each entry is one string with fields split by `|`:

- `games`: `League|UTC start, or YYYY-MM-DD if the time is TBD|Away|Home|Note`
- `off`: `League|YYYY-MM-DD|Away|Home`
- `events`: `League|Start date|End date or blank|Name|Detail`

## Known limits

- **Add to calendar** saves a `slatee.ics` file to open with your calendar app.
- Live scores need a normal browser, because Claude artifact pages can't fetch other sites. There, games are highlighted by start time only. The PWHL has no score feed.
- Venue drawings show the type of playing surface, not each building's real shape. PWHL games show the team's main arena, so a one-off game elsewhere may be wrong.
- The daily refresh updates the Claude artifact, not this repository. Anywhere else, the page itself checks ESPN for the next 7 days of NHL, NFL, NBA and MLB games, at most every 12 hours. PWHL, golf and racing dates there change only when this repository does.
- Favorites are stored in the browser, so they don't move between devices.

## Credits

- Live scores: ESPN's public scoreboard, which is undocumented and could change
- Circuit outlines: simplified from [f1-circuits](https://github.com/bacinger/f1-circuits) by Tomislav Bacinger, MIT License. The notice is in `index.html`.
- NHL and NBA schedules: Hockey Reference and Basketball Reference
- Oval lengths and banking: Wikipedia
