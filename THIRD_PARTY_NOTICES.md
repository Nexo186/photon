# Third-Party Notices (Milestone 0 draft — finalized at fork time)

## Lite XL (intended foundation, MIT)
Copyright (c) 2020 rxi; 2020–2022 Francesco Abbate; 2022–present Lite XL Team.
Full MIT text ships in the upstream `LICENSE` file and is preserved verbatim in
any Photon fork. Upstream `licenses/licenses.md` also ships unchanged.

## Lite XL bundled dependencies (via Meson wraps)
- Lua 5.4.6 — MIT
- PCRE2 10.44 — BSD-2-Clause
- FreeType2 2.15.0 — FreeType License (FTL) / GPL dual; Photon uses FTL terms
- SDL3 — zlib License (system dependency, linked, not vendored by Photon)

## Not adopted (for the record)
Lapce (Apache-2.0), Helix (MPL-2.0), Zed (GPL-3.0/mixed), ecode/eepp (MIT) —
evaluated in MILESTONE0_REPORT.md, not redistributed by Photon. Any future
vendored plugin (e.g. an LSP client) gets its own entry here with license text
before it ships. No notice in this file may be removed while the code it
describes is present.
