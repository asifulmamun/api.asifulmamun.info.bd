# wp-theme-tws-master-pro

Update-check API for the **TWS Master Pro** WordPress theme (source repository: [asifulmamun/tws](https://github.com/asifulmamun/tws)).

The theme calls this endpoint to find out whether a newer version exists. The endpoint asks the GitHub API for the latest release of `asifulmamun/tws`, reads the version number from the release tag name (for example `v1.2.3`), and returns:

```json
{
    "version": "1.2.3",
    "download_url": "https://github.com/asifulmamun/tws/archive/refs/tags/v1.2.3.zip",
    "details_url": "https://github.com/asifulmamun/tws"
}
```

If the tag has no `x.y.z` number, `version` falls back to `1.0.0`. If the GitHub call fails, the endpoint returns an empty body.

## Files

| File | Purpose |
|---|---|
| `index.php` | The endpoint. |
| `.gitignore` | Keeps `token.php` out of git. |
| `token.php` | **Not in git.** You create it. Holds the GitHub token. |

## Run it locally

1. Check PHP and curl:
   ```bash
   php -v
   php -m | grep -i curl
   ```
2. Create a GitHub token with read access to `asifulmamun/tws` releases (a fine-grained token with "Contents: Read-only" on that repository is enough).
3. Create `wp-theme-tws-master-pro/token.php`:
   ```php
   <?php
   $git_access_token = 'YOUR_TOKEN_HERE';
   ```
   Never commit this file.
4. Start the PHP built-in server from this folder (the script loads `./token.php` relative to the working directory):
   ```bash
   cd wp-theme-tws-master-pro
   php -S localhost:8000
   ```
5. Open http://localhost:8000/ or run:
   ```bash
   curl http://localhost:8000/
   ```
   You should see the JSON above with the current release.

## Deploy

1. Upload `index.php` to `wp-theme-tws-master-pro/` under the document root of `api.asifulmamun.info.bd` (cPanel File Manager or FTP).
2. Create `token.php` next to it on the server, as in step 3 above.
3. Set file permissions to 644 (folders 755).
4. Test with `curl https://api.asifulmamun.info.bd/wp-theme-tws-master-pro/`.

## Release flow for the theme

1. Push the theme changes to `asifulmamun/tws`.
2. Create a GitHub release with a tag like `v1.2.3`.
3. The endpoint reports the new version at once. No change is needed here.
