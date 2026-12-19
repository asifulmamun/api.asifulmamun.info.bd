# api.asifulmamun.info.bd - agent guide

Small PHP endpoints served from `api.asifulmamun.info.bd`. One folder per endpoint. Each endpoint is plain PHP uploaded to shared hosting with no build step, so treat every change as production code.

## Sub-projects

- `wp-theme-tws-master-pro/`: update-check API for the TWS Master Pro WordPress theme. Calls the GitHub releases API for `asifulmamun/tws` and returns `{version, download_url, details_url}` as JSON. See its [README](wp-theme-tws-master-pro/README.md).

## Stack

- PHP 7.4+ with `curl` and `json`. No framework, no Composer, no database.

## Hard rules

1. Never commit secrets. `token.php` is gitignored and holds `$git_access_token`. Never print or log a token.
2. Keep the JSON response shape (`version`, `download_url`, `details_url`) unchanged. Live WordPress sites depend on it.
3. Keep endpoint URLs (folder names and `index.php`) unchanged.
4. Every endpoint lives in its own folder with its own README, linked from the root README.
5. Code comments and technical docs in English.
6. Default branch is `main`.

## Run

```bash
cd wp-theme-tws-master-pro
php -S localhost:8000   # needs token.php, see the sub-project README
curl http://localhost:8000/
```

There are no automated tests. Check by calling the endpoint and reading the JSON.

## Docs and workflow

- Analysis: [docs/analysis.md](docs/analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Full structure: [docs/structure.md](docs/structure.md)
- Plans: [docs/plans/index.md](docs/plans/index.md)
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, and writing a log |
