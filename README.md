# António Torres

I build web tools (and android apps) that solve problems.

### Projects

| Project | What it does | Code |
|---|---|---|
| [allroutes.app](https://allroutes.app) | a web tool for cyclists, runners and hikers to see and share all their adventures on a single map. | private · [test reports](https://github.com/atorresferreira/allroutes-reports) |
| [Folio](https://antoniotorres.eu/folio/) | helps ETF investors see what their portfolio is worth, how much risk it carries and how much tax they will owe in Portugal. The data stays in the browser: 100% private. | [folio](https://github.com/antoniotorres-clients/folio) |
| [Eco](https://antoniotorres.eu/eco/) | a platform that monitors the occupancy of cultural and business events in real time and warns before they get too full. | [eco](https://github.com/antoniotorres-clients/eco) |
| [Field](https://antoniotorres.eu/field/) | automatic analysis of KoboToolbox surveys for field teams, with AI only on request. It includes an Android app I built for the counts. | [field](https://github.com/antoniotorres-clients/field) |
| [Bici](https://antoniotorres.eu/bici/) | a school mobility tool for following bike buses on the way to school: stops, safety and impact. | [bici](https://github.com/antoniotorres-clients/bici) |

| Field Counter | Android app for volunteer pedestrian counts. Sends each session to KoboToolbox, where Field reads it. | private |

### How they are built

- Plain JavaScript, no framework and no build step. Tests run with Node.
- Static pages on GitHub Pages, served at `antoniotorres.eu` through Cloudflare Workers.
- Data stays in the browser where it can (IndexedDB, localStorage). A small Worker relays the KoboToolbox API.
- Field Counter is native Android, in Java.

### Elsewhere

[antoniotorres.eu](https://antoniotorres.eu)
