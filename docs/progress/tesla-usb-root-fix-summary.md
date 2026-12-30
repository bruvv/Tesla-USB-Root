# Tesla-USB-Root optimization record (done)

- PR: https://github.com/Kaiser-DMr/Tesla-USB-Root/pull/1 — MERGED, merge commit `d32b6bb`
- Commits: `f9f7615` (security hardening) + `abf32f0` (CI / v1.0.1 / id_rev rotation)
- Tag: `v1.0.1` → `d32b6bb`
- Release: https://github.com/Kaiser-DMr/Tesla-USB-Root/releases/tag/v1.0.1
- CI: PR run 51820349262 success (ubuntu + macos); main run 51822542187 success (ubuntu + macos)
- Local main is already `d32b6bb`, clean tree

## Changed

- Local HTTP API: `Host` / `Origin` / `Sec-Fetch-Site` validation + per-process random `X-Tesla-USB-Root-Token`; POST only accepts `application/json` (`app.py` + `ui/index.html`).
- fixip.sh: `?t=<random token>` dispatch, 404 without token, HTTP binds only the selected NIC IP (`bind_host`); `service_start` rotates the `id_rev` key.
- Failed writes: `needs_restore` state prevents a retry from treating the payload as the original-sector backup; supported in `load_backups` / `find_active_backup` / `api_restore`.
- Other: `api_restore` device-name comparison, `api_unmount` holds the lock throughout, `api_rootssh_make_usb` rolls back services on failure, `car_kit.stage1_command` raises KitError on non-ASCII URLs.
- Added `.github/workflows/ci.yml` (ubuntu-latest + macos-latest: compileall, unittest, JS/Shell syntax).
- Version: `app.py` / `ui/index.html` 1.0.0 → 1.0.1; README points at the v1.0.1 assets.
- Added `tests/test_http_security.py` etc.: **132 tests passed, 1 skipped**.

## v1.0.1 release assets (5, SHA256SUMS verified)

- `Tesla-USB-Root-v1.0.1.zip` 2,451,194 B — `11f575f317dc55bb3aab7469ca40d3e54c7f0d5c725b2c03e79a402d24070368`
- `Tesla-USB-Root-v1.0.1.tar.gz` 2,435,376 B — `b7c62b491af8e4c3b2de746f672b3fc71f372e18409fe51bf3e327f00a24991b`
- `tailscale-kit-offline-1.106.6-amd64.tar.gz` (unchanged)
- `tailscale-kit-scripts-1.106.6.tar.gz` (unchanged)
- `SHA256SUMS.txt`

The old v1.0.0 package (63cf765 snapshot, missing LICENSE) is kept but no longer latest. The repacked v1.0.1 includes LICENSE, the new tests and CI; after unpacking, 132 tests pass.