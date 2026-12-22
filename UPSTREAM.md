# Upstream record

Photon is a hard fork of Lite XL. This file is the clean record of origin and
of every modification relative to upstream. MIT terms apply throughout;
Lite XL is not affiliated with or endorsing Photon.

## Fork point

- Repository: https://github.com/lite-xl/lite-xl (`upstream` git remote)
- Tag: **v2.1.8** — commit `0af4dae0e2748d6afe7bded41c13d96f627cb520` (2025-06-09)
  `chore: bump versions [skip ci]` — the exact release measured in Milestone 0
  (2.20 MB Windows zip, 27–30 MB idle RSS).
- Imported 2026-12-22 with full upstream history preserved (`main` branch
  starts at the v2.1.8 commit; the `v2.1.8` tag remains reachable).
- Master (post-2.1.8) was deliberately not chosen: a tagged, measured release
  is the reproducible baseline.

## Modifications relative to v2.1.8

### Commit: Photon Milestone 1 import (this commit)
- Added Photon project docs: README.md (replaced), MILESTONE0_REPORT.md,
  ARCHITECTURE.md, AI_DISCLOSURE.md, DEVELOPMENT_LOG.md,
  THIRD_PARTY_NOTICES.md, UPSTREAM.md (this file).
- `.gitignore`: upstream rules plus Photon rules (`.research/`, `photon*`).
- No source, build, or behavior changes.

### Commit: Photon M1 branding + CI (2026-12-22)
Minimal identity change only — no behavior or feature changes:
- `meson.build`: project `photon`, version `0.1.0`, manifest output
  `photon.exe.manifest`.
- `src/meson.build`: executable renamed `photon`.
- `src/main.c`: app metadata/title strings → Photon (`org.photon.Photon`);
  `PHOTON_RUNTIME` env var added (falls back to `LITE_XL_RUNTIME`).
- `data/core/start.lua`: config/data dirs `.config/photon`, `share/photon`.
- `data/core/init.lua`: window title and restart-error text → Photon.
- `resources/windows/lite-xl.exe.manifest.in`: assembly name → `Photon.*`.
- `resources/windows/manifest.rc`: references `photon.exe.manifest`.
- `scripts/build.sh`: root-dir message, SDL vendor info, PGO binary path.
- `.github/workflows/build.yml` (upstream) replaced by `photon-ci.yml`
  (Windows MSYS2 UCRT64 + Linux build-box jobs modeled on upstream's);
  upstream workflow remains in git history at v2.1.8.
- Added `BASELINE.md` (measured sizes/RSS before vs after branding).
- Deliberately NOT renamed yet: Linux/macOS packaging, icons, `lpm` addons
  tooling, upstream URLs in core messages, `.no-llms-allowed/` marker.
  Tracked for Milestone 5 packaging, not M1.

## Policy

- Upstream `LICENSE` and `licenses/licenses.md` are kept verbatim.
- No AI-generated contributions are sent upstream, in any form.
- Upstream fixes are evaluated by reading diffs and re-implemented/logged
  here, never silently cherry-picked without attribution.
