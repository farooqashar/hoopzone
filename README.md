# HoopZone

A single-page New York Knicks fan site (page title "Knicks Central") showing tonight's scores, Eastern Conference standings, and Knicks stat leaders. It is a front-end demo: all data is hard-coded mock data and no live feed is connected.

Live site: https://farooqashar.github.io/hoopzone/

## Features

- **Scores** – a featured Knicks game plus a few other games, with live (quarter and clock), final, and scheduled states.
- **Standings** – Eastern Conference table with wins, losses, win percentage, and streak.
- **Players** – Knicks stat leaders with season averages.
- Team badges in team colors, with text colors picked for at least 4.5:1 contrast.
- Responsive layout with a collapsible mobile menu and active-section highlighting in the nav.

## Tech stack

Plain HTML, CSS, and vanilla JavaScript in one file (`index.html`). No build step or dependencies.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then visit http://localhost:8000
```

## Editing the data

The mock data lives in the `<script>` block of `index.html`:

- `TEAMS` – team names and badge colors, keyed by NBA abbreviation
- `games` – tonight's games and scores
- `standings` – conference standings
- `players` – Knicks stat leaders
