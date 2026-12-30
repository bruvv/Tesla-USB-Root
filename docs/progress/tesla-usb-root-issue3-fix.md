# Tesla-USB-Root issue #3 fix record

- Issue: #3 "Cannot connect to local service 1.0.1 Windows problem" (z777za, 2026-12-26 03:52Z)
- Conclusion: **confirmed a v1.0.1 token-injection bug, and not Windows-specific — it affects all platforms**.
- Fix PR: #5 → merged, merge commit `b420a6b` (fix commit `1b856d4`)
- New version: `v1.0.2` — https://github.com/Kaiser-DMr/Tesla-USB-Root/releases/tag/v1.0.2
- Replied and closed under the issue (COMPLETED); a ⚠️ note was added to the top of the v1.0.1 release.

## Root cause

`app.py`'s `UI_INDEX.read_text(...).replace("__TESLA_API_TOKEN__", API_TOKEN)` is a **global replace**.
`ui/index.html`'s JS also has `meta.content !== "__TESLA_API_TOKEN__"`, which was also replaced with the real token,
so the condition is always false → the frontend `API_TOKEN` is always an empty string → all `/api/*` requests get 403 "invalid request token".
(Previously `tests/test_http_security.py` only asserted the token appears in the HTML, not that it appears exactly once, so it wasn't caught.)

## Changes

- `app.py`: replace only the content attribute of `<meta name="tesla-api-token" content="__TESLA_API_TOKEN__">` (literal replace, count=1)
- `ui/index.html`: split the JS comparison literal into `"__TESLA_API_" + "TOKEN__"` so the template doesn't replace it
- `tests/test_http_security.py`: `html.count(token) == 1` + JS literal assertion
- Version 1.0.1 → 1.0.2

## Verification

- Local: 132 tests passed, 1 skipped; simulated JS getting a non-empty token.
- CI: PR #5's pull_request run 51899871891 success (ubuntu+macos); main run 51900673742 success.
- v1.0.2 release has 5 assets, `shasum -a 256 -c SHA256SUMS.txt` all OK:
  - zip 2,451,453 B / sha256 74551d7b…a484c
  - tar.gz 2,435,631 B / sha256 02b4ed43…bfc1a