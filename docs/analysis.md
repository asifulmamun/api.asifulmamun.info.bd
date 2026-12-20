# Analysis

Date: 2026-12-19

## What this is

A tiny repository of PHP API endpoints for the domain `api.asifulmamun.info.bd`. Today it holds one endpoint, `wp-theme-tws-master-pro/`, which serves update information for the **TWS Master Pro** WordPress theme (`asifulmamun/tws`).

## Who made it and when

- Author: Al Mamun (GitHub `asifulmamun`).
- Created 2023-08-11 (Asia/Dhaka). 17 commits, all on 2023-08-11 and 2023-08-12. No activity since.
- Main steps in history:
  1. Initial commit with README.
  2. "api system": first `index.php`, calling the GitHub API with a token written in the file.
  3. File was briefly renamed to `index-sample.php` and back; `token.php` was added to `.gitignore` and the token moved there.
  4. A `return-demo.json` sample response was added and then deleted.
  5. Last change: the version is read from the latest **release tag name** instead of a commit message.

## How it works

See [architecture.md](architecture.md).

## Stack

- Plain PHP (no framework, no Composer), `curl` and `json` extensions.
- Hosted on shared PHP hosting; no build, no database, no tests, no CI.

## Risks and issues

1. **Leaked secret (high).** A GitHub personal access token was hard-coded in `index.php` in the early commits of 2023-08-11. On 2026-12-20 it was replaced with `REMOVED_TOKEN` in every commit and `main` was force-pushed, so commit hashes changed. Old copies may still exist outside this repository, so the token must still be revoked on GitHub.
2. **No error handling.** If `token.php` is missing, PHP stops with a fatal error. If the GitHub call fails or returns no release, the endpoint returns an empty body with HTTP 200, which the theme may misread.
3. **Working-directory include.** `require_once './token.php'` depends on the current working directory, not on `__DIR__`.
4. **Unused code.** `$branch` and the `$git` switch are not used for anything.
5. **Tag format assumption.** `download_url` always adds a `v` prefix to the tag, so a release tagged `1.2.3` (no `v`) gives a broken link.
6. **No caching.** Every request calls the GitHub API, which counts against the token's rate limit.
7. **Misleading names.** Variables are named after commits (`$latest_commit_data`) though they hold release data.

These are listed for future tasks only. No app code was changed.
