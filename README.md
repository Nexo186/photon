# Photon

Power without bloat. Freedom without lock-in. Transparency without excuses.

A lightweight, open-source, developer-focused IDE. **Photon is an independent
fork of [Lite XL](https://github.com/lite-xl/lite-xl)** (MIT License), created
under the permissions of that license. Photon is not endorsed by, affiliated
with, or maintained by the Lite XL team, and no AI-generated work is submitted
upstream (see AI_DISCLOSURE.md). Upstream copyright notices and the MIT license
are preserved verbatim — see LICENSE and THIRD_PARTY_NOTICES.md.

No Electron. No bundled toolchains or language runtimes. No account, no
telemetry, core editing works fully offline. AI (planned Milestone 4) will be
an optional BYOK/local-first extension, never a requirement.

Status: **Milestone 1 in progress** — fork, branding, reproducible builds,
baseline measurements. No IDE features yet. Start with MILESTONE0_REPORT.md,
then UPSTREAM.md for exactly what changed relative to Lite XL v2.1.8.

## Building (Windows, MSYS2 UCRT64)

Upstream's `scripts/build.sh` is the supported path: it downloads SDL 3.2.14,
builds it statically with CMake, then builds Photon with Meson/Ninja and
force-fallback wraps (Lua, PCRE2, FreeType2).

```bash
# in MSYS2 UCRT64 shell, with gcc/meson/ninja/cmake/pkgconf installed
bash scripts/build.sh --portable --release --forcefallback -b build
```

GitHub Actions (`.github/workflows/photon-ci.yml`) runs the same build on
Windows and Linux. See BASELINE.md for measured sizes/memory.
