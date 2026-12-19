# Architecture

## Overview

```
WordPress site (TWS Master Pro theme)
        |  GET https://api.asifulmamun.info.bd/wp-theme-tws-master-pro/
        v
wp-theme-tws-master-pro/index.php  (shared PHP hosting)
        |  GET https://api.github.com/repos/asifulmamun/tws/releases/latest
        |  Authorization: Bearer <token from token.php>
        v
GitHub REST API
```

## Request flow (`wp-theme-tws-master-pro/index.php`)

1. Sends `Content-Type: application/json`.
2. Loads `./token.php`, which defines `$git_access_token`.
3. Calls `GET /repos/asifulmamun/tws/releases/latest` with headers `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28` and `User-Agent: TWS MASTER PRO`.
4. Decodes the JSON. If it decodes, takes `tag_name` and extracts `x.y.z` with `/v?(\d+\.\d+\.\d+)/`. Falls back to `1.0.0`.
5. `theme_update_data()` prints:
   - `version`: the extracted version
   - `download_url`: `https://github.com/asifulmamun/tws/archive/refs/tags/v<version>.zip`
   - `details_url`: `https://github.com/asifulmamun/tws`

## Configuration

| Item | Where | Notes |
|---|---|---|
| GitHub token | `token.php` (`$git_access_token`) | Gitignored. Create on each server. |
| Theme repository | `$repository` in `index.php` | `asifulmamun/tws` |

## Contract

The JSON keys `version`, `download_url` and `details_url` are the public contract with live theme installs. Do not rename or remove them.

## Adding a new endpoint

1. Create a new folder named after the product.
2. Put the entry point in `index.php` and secrets in a gitignored file.
3. Add a README in the folder and a row in the root README table.
