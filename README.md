# api.asifulmamun.info.bd

Small PHP API endpoints hosted at `api.asifulmamun.info.bd`. Each folder in this repository is one endpoint (a sub-project) that is deployed as-is to shared PHP hosting.

## Sub-projects

| Folder | What it does | README |
|---|---|---|
| `wp-theme-tws-master-pro/` | Update-check API for the **TWS Master Pro** WordPress theme. Reads the latest GitHub release of `asifulmamun/tws` and returns the version and download link as JSON. | [README](wp-theme-tws-master-pro/README.md) |

## History

- Made by **Al Mamun** (GitHub: [asifulmamun](https://github.com/asifulmamun)).
- Created on 2023-08-11 (Asia/Dhaka). All 17 commits were made between 2023-08-11 and 2023-08-12.
- Last code change: 2023-08-12, "now get version details from release tag name".

## Quick start

1. Clone the repository:
   ```bash
   git clone https://github.com/asifulmamun/api.asifulmamun.info.bd.git
   cd api.asifulmamun.info.bd
   ```
2. Pick a sub-project from the table above and follow its README.

## Requirements

- PHP 7.4 or newer with the `curl` and `json` extensions.
- No Composer, no database, no build step.

## Docs

- Agent guide: [AGENTS.md](AGENTS.md)
- Analysis: [docs/analysis.md](docs/analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Structure: [docs/structure.md](docs/structure.md)
- Tasks, plans and logs: [docs/tasks/index.md](docs/tasks/index.md), [docs/plans/index.md](docs/plans/index.md), [docs/logs/index.md](docs/logs/index.md)
