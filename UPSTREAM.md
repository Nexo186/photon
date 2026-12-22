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

### Later commits (each recorded here when made)
- (pending) Branding + CI commit: binary/project rename, Photon CI workflow,
  baseline measurements. Enumerated in DEVELOPMENT_LOG.md.

## Policy

- Upstream `LICENSE` and `licenses/licenses.md` are kept verbatim.
- No AI-generated contributions are sent upstream, in any form.
- Upstream fixes are evaluated by reading diffs and re-implemented/logged
  here, never silently cherry-picked without attribution.
