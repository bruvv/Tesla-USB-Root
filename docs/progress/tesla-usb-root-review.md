# Tesla-USB-Root review report

- Reviewed: https://github.com/Kaiser-DMr/Tesla-USB-Root
- Baseline: `main` @ `ceff435` (local `/Users/k/WorkBuddy/2026-12-24-13-59-53/tesla-usb-root`, matching `origin/main`, clean tree)
- Ran: `python3 -m unittest discover -s tests` → **125 pass, 1 skipped** (the asyncssh live-tunnel case); 6 Python modules `py_compile` pass; `app.build_state()` smoke OK; downloaded and unpacked the v1.0.0 zip / tar.gz and compared file-by-file against main.
- Overall: the main-flow code structure is clear and the security design (independent N-2 re-check, backup-before-write, read-back verify) is decent. But the local HTTP layer and the LAN service have 2 high-severity trust-boundary issues, plus a failed-state recording gap and a stale release package; fix these first.

## Fix first

### 1. [High] The 127.0.0.1:8686 local HTTP API has no Origin / Host / CSRF defense

- `app.py:716-726` `_read_json()` only looks at `Content-Length`, doesn't check `Content-Type`; `app.py:761-772` `do_POST()` doesn't validate `Origin` / `Referer` / `Sec-Fetch-Site`, and the whole file has no `Host` allowlist. Binding only `127.0.0.1` doesn't stop a browser (nor DNS rebinding).
- Tested: `POST /api/preview` with `Origin: http://evil.example` + `Host: evil.example` + `Content-Type: text/plain` returns 200 (a normal page can send it with a no-CORS `fetch(..., {headers:{'Content-Type':'text/plain'}})`, no preflight).
- Blindly-hittable endpoints include `/api/write` (with guessed `disk2`/`sda` device ids), `/api/rootssh/exec` (when the tunnel is up = car root command), `files/save`, `config/write`, `install-deps`, `rootssh/stop`; with DNS rebinding it can also read `/api/state`, `files/download`.
- Fix: validate `Host` must be `127.0.0.1:<port>` / `localhost:<port>`; validate `Origin`/`Sec-Fetch-Site` same-origin; have the server generate a per-process random token injected into the page and require it in a request header; POST must be `application/json`.

### 2. [High] The unauthenticated `0.0.0.0:8000` fixip.sh dispatch contains the `id_rev` private key

- `rootssh_kit.py:489-493` substitutes the `rev` private key (`__REV_PRIVATE_KEY__`) into fixip.sh; `rootssh_kit.py:600` binds the HTTP service to `0.0.0.0:8000`; `rootssh_kit.py:561-576` returns it to anyone `GET /fixip.sh`. On the same subnet `curl http://<PC-IP>:8000/fixip.sh | grep 'PRIVATE KEY'` takes it.
- With it, connect as `rev` to `0.0.0.0:2222` (`rootssh_kit.py:801`) and, per the `792-795` whitelist, request the `127.0.0.1:2200` remote forward — you can occupy that listening port (the user's `ssh -p 2200` entry) before the car and MITM it. README:228 treats "2222 only accepts the id_rev public key" as security design, but the private key for that public key is broadcast publicly.
- Fix: bind HTTP only to the selected NIC IP (not `0.0.0.0`); use a one-time random path/token (in the stage-1 command written to the USB), stop after one fetch; don't distribute a long-lived private key (generate and rotate per session).

### 3. [Medium] A failed write record is hidden by `load_backups` → retry treats the payload as the original-sector backup

- `usb_core.py:539-540` only returns `written` / `restored`; `find_active_backup()` (`usb_core.py:554-564`) can't see `failed`; `app.py:166-197` records `status` as `failed` when the read-back mismatches or result.json can't be read (timeout).
- If the helper already wrote N-2 but the read-back failed/timed out: N-2 is already the payload, but the "unrestored write" check can't see it → clicking write again makes `cmd_write` back up the current N-2 (the payload) as `original_sector.bin`, losing the original sector permanently.
- Fix: block re-writing as needs_restore whenever `original_sha256` exists (or a backup file is in the op dir); at minimum `find_active_backup` must not exclude `failed` from "this disk may already be written".

### 4. [Medium] The v1.0.0 release package is two commits behind main

- `v1.0.0` tag → `63cf765`; `main` → `ceff435` (with `8f5a6d7` and `ceff435` after). Downloaded zip/tar.gz compared: **no LICENSE** (added only in `ceff435`), the README still keeps the "see tesla-rootssh" line deleted in `8f5a6d7`, and the release notes still say 123 tests (main has 125).
- But main's README:242/289 already lists LICENSE and declares MITNC-1.0. The release package disagrees with the repo declaration, and downloaders don't get the LICENSE file.
- Fix: repack assets from HEAD, update SHA256SUMS, publish v1.0.1 (or replace the v1.0.0 assets).

## Other worth-fixing-while-you're-there

- `car_kit.py:108` `stage1_command()` throws `UnicodeEncodeError` on a non-ASCII URL (e.g. `https://example.com/install.sh`; the URL regex `car_kit.py:34-35` allows Chinese domains), and `app.py:332-339` only catches `KitError` → 500 "internal error". Check `url.isascii()` first and raise KitError.
- `app.py:489-500` `api_rootssh_make_usb` calls `rsk.service_start()` then `api_write()`; on USB-write failure there's no rollback and the HTTP/rev services stay up. Add `rsk.service_stop()` in the failure branch.
- Docs: `rootssh/README.md:115` writes `/api/rootssh/config/{dump,...}` but only `GET /api/rootssh/config` exists; README:15 says the scripts bundle is "~15 KB" while :178 says "~20 KB" (measured 15,159 B).
- No `.github` / CI. The 125 tests can only be run by hand; add a workflow (ubuntu + macos, `unittest` + `py_compile`). Existing tests call `api_*` functions directly; the `Handler`/`do_POST`/`_read_json` routing layer has 0 coverage — worth adding port-level Host/Origin cases.
- `app.py:235` `api_restore` only compares `total_sectors` / `sector`, not `name` (another disk of the same capacity can be taken as the target); `app.py:270`'s `OPS_LOCK.locked()` only peeks without holding the lock, and the Darwin branch never takes the lock (TOCTOU).
- `rootssh_kit.py:910-911`'s `StrictHostKeyChecking=no` + `UserKnownHostsFile=/dev/null` gives up host verification (acceptable for the local-tunnel case; know it).

## Confirmed fine

- All 125 unittests pass (1 skipped); `py_compile` no warnings (pyflakes only two unused imports, in tests).
- `SHA256SUMS.txt` matches the existing v1.0.0 assets; v1.0.0 zip / tar both have 39 files, exec bits preserved.
- README relative links all resolve; `app.build_state()` starts on macOS, devices 0 normal.
- The N-2 independent re-check chain (`helper.py prepare_target`: 512B sector, N-2, MBR 0x55AA, reject GPT 0xEE, reject inside a partition) is logically correct.