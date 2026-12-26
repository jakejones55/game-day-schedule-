# Game Day Schedule

A personal sports schedule for the NHL, PWHL, NFL, NBA, MLB, PGA Tour, F1, IMSA and NASCAR Cup.

## Features

- League tabs, plus My mix for your own combination
- Favorite teams and a page for each team
- Alerts for favorite teams, single games and big events, exported as a calendar file
- Track maps for F1 circuits and simplified diagrams for NASCAR ovals

## Files

- `index.html`: the whole app, including the schedules loaded on Dec 25, 2026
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

- **Add to calendar** saves a `game-day.ics` file to open with your calendar app. It hasn't been confirmed on a real iPhone.
- The daily refresh updates the Claude artifact, not this repository.
- Favorites are stored in the browser, so they don't move between devices.

## Credits

- Circuit outlines: simplified from [f1-circuits](https://github.com/bacinger/f1-circuits) by Tomislav Bacinger, MIT License. The notice is in `index.html`.
- NHL and NBA schedules: Hockey Reference and Basketball Reference
- Oval lengths and banking: Wikipedia
