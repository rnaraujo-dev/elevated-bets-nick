# Elevated Bets (Nick): a sports props analytics dashboard

Elevated Bets is a full-stack analytics project that collects player prop lines from several sportsbooks, converts them to fair probabilities, compares books, and shows the results in a web dashboard for NBA and NFL (MLB in progress). This is my personal portfolio write-up of the parts I built: I built the data pipeline, the probability and projection models, the API, and the front end.

This repo is a write-up of the project. It does not include live scrapers, scoring weights, credentials, or any pick history.

## Screenshots

| Board | Player detail | Game lines |
|---|---|---|
| ![Board](docs/img/board.png) | ![Detail](docs/img/detail.png) | ![Game lines](docs/img/game-lines.png) |

## Architecture

```mermaid
flowchart LR
    A[Book odds collectors] --> B[Normalize + name matching]
    G[Game logs / schedules] --> B
    B --> C[No-vig probability + EV]
    B --> D[Projection + Monte Carlo]
    C --> E[(JSON snapshots)]
    D --> E
    E --> F[FastAPI service]
    F --> H[Next.js dashboard]
    I[Scheduled line snapshots] --> E
```

## Tech stack

- Python 3.11, FastAPI, pandas, NumPy
- Next.js, React, TypeScript, Tailwind CSS
- cron for scheduled collection, JSON snapshot files for storage

## Features

- Prop board per sport with each book's line and price side by side
- Best-price highlighting that only compares books on the same line
- Per-player detail: recent games, hit rates against the line, opponent history
- Game lines with opening and current spread, total and moneyline, and the movement between them
- Freshness label showing when odds were last collected
- Streak and trend tables for recent over/under results

## Data flow

1. Collectors pull props and game lines on a schedule and write timestamped snapshots.
2. A normalization step maps player and team names from each source to one canonical ID.
3. The model layer computes fair probability, expected value and a projection per prop.
4. The API reads the latest snapshots and serves them as JSON.
5. The dashboard renders the board, detail panels and game cards from those endpoints.

## Modeling methods

**No-vig probability.** Convert each side's American odds to an implied probability, then remove the book's margin by normalizing the two sides so they sum to 1.

**Expected value.** For a price with decimal payout `d` and fair win probability `p`, `EV = p * (d - 1) - (1 - p)` per unit staked.

**Projection.** Player projections combine a recent-form average with a season baseline, adjusted for opponent and pace. Exact weights are not published.

**Monte Carlo.** Count stats are simulated with a Poisson draw and continuous stats with a log-normal or Gaussian draw. The share of simulated outcomes above the line gives a model probability to compare against the market.

## Scale

About 33 API endpoints, 36 front-end components, three sports, and several sportsbook sources feeding one normalized schema.

## What I learned and would improve

- Name matching across sources caused most data bugs. A single canonical ID table with tests would have saved time.
- Books often post different lines for the same prop, so comparing prices without checking the line gives wrong answers. The UI now handles this explicitly.
- A scheduled job failed silently for weeks because cron used a different Python than my shell. I would add a freshness alert from the start.
- JSON files worked early on but a small database would make history queries easier.
- I would add backtesting of the projection model with proper out-of-sample splits before trusting any of its output.

## Disclaimer

This is an educational analytics project. Nothing here is betting advice.

## License

MIT
