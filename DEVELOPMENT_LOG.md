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

## 2026-12-22 — Milestone 1: fork, branding, reproducible build (AI agent)

- **Authorization:** user explicitly accepted the hard-fork approach and
  authorized Milestone 1 (no IDE features). MIT obligations acknowledged:
  preserve notices, no implied upstream endorsement, no upstream submissions.
- **What:** Imported Lite XL v2.1.8 (commit 0af4dae) with full history as
  `upstream` remote; Photon docs commit `2f86acf`. Built unmodified v2.1.8 via
  upstream `scripts/build.sh` under MSYS2 UCRT64 (installed `meson`, `ninja`,
  `cmake`, `git` into the existing MSYS2 toolchain; SDL 3.2.14 built statically
  by build.sh — this resolves the Milestone 0 raw-Meson SDL3 failure properly).
  Applied minimal branding (see UPSTREAM.md), replaced upstream CI workflow
  with `photon-ci.yml` (Windows MSYS2 + Linux build-box), rebuilt, re-measured.
- **Tests performed:** unmodified baseline bundle 9.57 MB / zip 3.69 MB /
  RSS 26.5–29.5 MB; Photon 0.1.0 bundle 9.57 MB / zip 3.69 MB / RSS 29.4 MB
  (same method/machine; BASELINE.md). Photon process launched and stayed alive.
- **Failures encountered (all fixed, none hidden):** (1) M0 raw `meson setup`
  failed — no SDL3/pkg-config; resolved by using upstream build.sh + MSYS2.
  (2) First MSYS2 build failed — `git` missing from MSYS2 PATH for Meson wrap
  download; installed MSYS2 git. (3) First Photon build failed —
  `resources/windows/manifest.rc` still referenced `lite-xl.exe.manifest`;
  fixed the reference, clean rebuild succeeded.
- **Uncertainties:** GitHub Actions workflow written but not yet executed on
  GitHub (no Photon remote exists yet); Linux/macOS packaging still carries
  Lite XL names; RSS single-sample variance ~±3 MB.
- **Human review status:** scope authorized by user 2026-12-22; branding/CI
  diff pending user's review of this commit. No IDE features added.

## 2026-12-22 — GitHub publication + CI validation (AI agent)

- **What:** Created public repo and pushed preserved history (`main` +
  `v2.1.8` tag) for end-to-end GitHub Actions validation. No code changes
  beyond CI bundle-step fixes; Milestone 2 not started.
- **Account discrepancy (resolved with user):** `muhammodnader-design` does
  not exist on github.com (API 404); the gh token belongs to `Nexo186`
  (matches git identity `NeXo`). User approved pushing to
  **Nexo186/photon** instead. Repo: https://github.com/Nexo186/photon
- **CI runs (all Photon CI):**
  - `51115799641` (workflow_dispatch, 6c9195c): both jobs **compiled Photon**
    (incl. static SDL3); Bundle failed — Windows: meson destdir relative to
    build dir vs `cd photon-bundle`; Linux: host `meson` not found (127).
  - `51116894003` (push, 93016be): Windows **green incl. artifact**; Linux
    still 127 — stray host `meson install` line left in Bundle step.
  - `51117757289` (push, e369a5a): **both jobs green**, artifacts uploaded
    (`photon-windows-x86_64` 3,517 KB, `photon-linux-x86_64` 3,602 KB).
    Only warning: Node 20 actions deprecation notice (upstream-pinned
    checkout/upload-artifact v4; cosmetic for now).
- **Tests performed:** three full CI runs watched to completion; artifact
  listing verified via API. First-push run registration raced default-branch
  creation (hence the initial dispatch); subsequent push triggers fire.
- **Known failures:** the two Bundle failures above (fixed, commits
  93016be/e369a5a). Linux/macOS packaging names still Lite XL (tracked M5).
- **Uncertainties:** artifacts are CI bundles, not signed releases; bundle
  contains meson subproject metadata (noted in BASELINE.md).
- **Human review status:** owner substitution approved by user in-session;
  Milestone 2 scoping (LSP, workspace, git, terminal, tasks + dependency
  budget, protecting the 27–30 MB baseline) is next, code later.

## 2026-12-22 — Milestone 2 scoping (AI agent, investigation only)

- **What:** Inspected Lite XL plugin ecosystem for LSP, project/workspace,
  git, terminal, build/tasks/diagnostics (clones in `.research/plugins/`:
  lite-xl-lsp, lite-xl-scm, lite-xl-terminal, lintplus, lite-xl-ide,
  lite-xl-widgets, lite-xl-plugins, lite-xl-lsp-servers) + Photon core
  inventory. Wrote MILESTONE2_SCOPING.md (Native/Plugin/External split per
  area + dependency budget) and BENCHMARKS.md. **No implementation.**
- **Tests performed (benchmarks):** cold startup empty median 176 ms / idle
  28.7 MB (n=5); cold startup with medium project (Helix, 2,016 files)
  median 282 ms / idle 30.7 MB (n=3); project+3 files RSS flat ~28 MB/10 s.
  Method and caveats in BENCHMARKS.md.
- **Key findings:** lite-xl-lsp MIT active (7,468 LOC + widgets 9,981 LOC);
  lite-xl-terminal MIT active, native ≤1 lib, zero third-party deps;
  lite-xl-scm MIT but stagnant since 2023-05; **lintplus and lite-xl-ide
  have no LICENSE → cannot be vendored**, clean-room or license-request only;
  core already ships treeview/workspace/projectsearch + `.lite_project.lua`.
- **Failures/uncertainties:** single-machine benchmarks; git fork-vs-rewrite
  and terminal CI build unresolved until implementation spikes.
- **Human review status: PENDING.** Decisions requested in scoping §8
  (fork lsp+widgets, terminal native exception, clean-room tasks, git spike).
  No feature code until reviewed.
