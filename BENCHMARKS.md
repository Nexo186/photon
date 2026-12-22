# Photon benchmarks

Machine: Windows 11 build 26300, Intel i7-9850H, 16 GB RAM, 2026-12-22.
Binary: `.research/bundle-photon/photon.exe` (Milestone 1 build, no LTO).
Method (script `.research/m2-bench.py`, git-ignored): spawn process, poll
EnumWindows for the pid's first visible titled window (core Lua initialized,
title set) = "window time"; RSS via psutil at window time and after settling.
Runs are sequential (warm OS file cache). Single machine — treat as baseline
indicators with the stated definitions, not universal claims.

## Cold startup, empty (no args), n=5
Window time ms: 201, 169, 176, 170, 181 → **median 176 ms** (min 169, max 201).
RSS at window: 26.4 MB every run. Idle RSS after 4 s: 26.7–29.2 MB,
**median 28.7 MB**.

## Cold startup, medium project, n=3
Representative medium project: the Helix clone in `.research/helix` —
**2,016 files, 9.6 MB** working tree (109k LOC Rust).
Window time ms: 271, 293, 282 → **median 282 ms**.
Idle RSS after 4 s: 28.6–31.0 MB, **median 30.7 MB**.

## Memory after opening the medium project (10 s watch)
- Project open, no files: flat **28.6 MB** at 1/2/3/5/8/10 s, 9 threads.
- Project + 3 files open (README.md, helix-core/src/lib.rs,
  helix-term/src/application.rs 59 KB, syntax highlighting active):
  flat **27.6 MB** at every sample, 9 threads.
Run-to-run variance is ~±2 MB (allocator behaviour), i.e. a 2,016-file
project and typical files cost ≈ **0–2 MB** over empty idle in this build.

## Baseline reference (BASELINE.md)
Zip 3.69 MB · exe 5.29 MB · bundle 9.57 MB · idle 27–30 MB (M0/M1 samples).
M2 budget gates are defined in MILESTONE2_SCOPING.md §0 against these numbers:
zip ≤7.5 MB, idle ≤45 MB, cold start ≤350 ms (medium project), all-features-off.
