# 2026-12-19 - Analysis and docs

> Do not read unless needed. Open this log only when a task or the logs index points to it.

## What was done

- Analysed the repository and its git history.
- Added the docs system: `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/tasks/`, `docs/plans/`, `docs/logs/`.
- Added `AGENTS.md` (main agent file), `CLAUDE.md` (links to AGENTS.md) and `skills/task-log-manage/SKILL.md`.
- Rewrote the root `README.md` and added `wp-theme-tws-master-pro/README.md`.

## Files changed

- New: `AGENTS.md`, `CLAUDE.md`, `skills/task-log-manage/SKILL.md`, `docs/**`, `wp-theme-tws-master-pro/README.md`
- Changed: `README.md`
- App code: none.

## Result

Docs only. Endpoint behaviour is unchanged.

## Open issues

- A GitHub personal access token was committed in early history (commits from 2023-08-11, before `token.php` was introduced). It must be revoked on GitHub. Removing it from history needs a history rewrite and force push, which was not done.
- See "Risks and issues" in `docs/analysis.md`.
