# António Torres

I build small web tools that run in the browser: a map of every route from fitness exports, viewers for field survey
data, and counters for events and pedestrians.

### Projects

| Project | What it does | Code |
|---|---|---|
| [allroutes.app](https://allroutes.app) | Puts every activity from a Strava, Garmin Connect, Komoot or RWGPS export on one map, with a heatmap. Runs in the browser. | private · [test reports](https://github.com/atorresferreira/allroutes-reports) |
| [Field](https://antoniotorres.eu/field/) | Keeps a local copy of KoboToolbox survey data, checks its quality and analyses it. | [field](https://github.com/antoniotorres-clients/field) |
| [Bici](https://antoniotorres.eu/bici/) | Analyses school bike bus surveys, with the KoboToolbox forms that collect them. | [bici](https://github.com/antoniotorres-clients/bici) |
| [Eco](https://antoniotorres.eu/eco/) | Counts events and occupancy in near real time. Demo with invented data. | [eco](https://github.com/antoniotorres-clients/eco) |
| [Folio](https://antoniotorres.eu/folio/) | Reads Trade Republic exports and shows the portfolio. Demo with an invented portfolio. | [folio](https://github.com/antoniotorres-clients/folio) |
| Field Counter | Android app for volunteer pedestrian counts. Sends each session to KoboToolbox, where Field reads it. | private |

### How they are built

- Plain JavaScript, no framework and no build step. Tests run with Node.
- Static pages on GitHub Pages, served at `antoniotorres.eu` through Cloudflare Workers.
- Data stays in the browser where it can (IndexedDB, localStorage). A small Worker relays the KoboToolbox API.
- Field Counter is native Android, in Java.

### Elsewhere

[antoniotorres.eu](https://antoniotorres.eu) · [antoniotorres-clients](https://github.com/antoniotorres-clients)
