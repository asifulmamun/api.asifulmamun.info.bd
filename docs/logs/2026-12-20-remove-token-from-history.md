# 2026-12-20 - Remove leaked token from history

> Do not read unless needed. Open this log only when a task or the logs index points to it.

## What was done

- Ran `git filter-repo --replace-text` with a regex that replaces any `ghp_...` or `github_pat_...` value with `REMOVED_TOKEN`, keeping every commit (`--prune-empty never`).
- Force-pushed `main` with lease. Commit messages, authors and dates are unchanged; all commit hashes changed.
- Checked: no token pattern left anywhere in history; the final file tree is identical to the tree before the rewrite.

## Files changed

- History of `wp-theme-tws-master-pro/index.php` (2023-08-11 commits) only.
- Docs: `docs/analysis.md`, this log, `docs/logs/index.md`.

## Open issues

- The token itself must be revoked on GitHub. Old commits may still be cached by GitHub or copied elsewhere.
- Any other clone of this repository must be re-cloned or hard-reset to the new `main`.
