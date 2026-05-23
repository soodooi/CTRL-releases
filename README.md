# CTRL Releases

Public release artifacts for [CTRL](https://github.com/soodooi/CTRL) — Tauri 2 auto-update endpoint.

Each release tag carries:
- `CTRL_<version>_aarch64.app.tar.gz` — signed macOS Apple Silicon bundle
- `latest.json` — Tauri updater manifest (version + signature + download URL)

The CTRL app's updater plugin polls `releases/latest/download/latest.json` and installs newer versions automatically when the user clicks **Settings → About → Check for Updates**.

Source code lives in the private [soodooi/CTRL](https://github.com/soodooi/CTRL) repo. This sibling repo holds only the binary artifacts so Tauri's downloader can fetch without auth.
