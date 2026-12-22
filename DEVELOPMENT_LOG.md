# Development Log

## 2026-12-22 — Milestone 0 research (AI agent, human review pending)

- **What:** Evaluated Lite XL, Lapce, ecode/eepp, Helix, Zed (+ terminal/Electron
  editors) as Photon foundations. Shallow-cloned lite-xl, lapce, helix, eepp into
  `.research/`; measured LOC/repo sizes; downloaded official Windows releases of
  Lite XL v2.1.8, Lapce v0.4.6, ecode 0.9.0 (asset listing); sampled idle RSS with
  psutil (~6 s after launch, i7-9850H/16 GB, Windows 11 build 26300).
- **Why:** Select foundation by measured lightness/complexity/license, not preference.
- **Components affected:** none (research only; no fork, no code changes).
- **Tests performed:** Lite XL idle RSS 27.0 MB (folder open) / 30.2 MB (no folder);
  Lapce idle RSS ~509–526 MB across 3 runs; extracted sizes Lite XL 5.32 MB,
  Lapce exe 50.92 MB. Attempted Lite XL master source build: Meson 1.13 (local venv
  in `.research/` only, no system install), Ninja 1.13.2, MinGW GCC 16.2.0 —
  **configure failed**: `sdl3` dependency has no in-tree Meson wrap and no
  pkg-config/SDL3 exists on this machine (upstream CI uses MSYS2/MSVC). Lapce not
  source-built (needs MSVC Rust target; only `x86_64-pc-windows-gnu` installed).
- **Known failures:** source build blocked as above; ecode idle RSS not measured.
- **Uncertainties:** single-machine, small-n memory samples; Lapce wgpu allocation
  may vary by GPU/settings; large-file performance untested for all candidates.
- **Decision:** recommend Lite XL hard fork (MIT), Lapce fallback. Full reasoning:
  MILESTONE0_REPORT.md. **Human review status: PENDING — especially the decision
  to accept hard-fork divergence from Lite XL given its no-AI-contributions policy.**
