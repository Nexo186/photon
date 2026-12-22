# Photon — Milestone 0: Foundation Selection Report

Date: 2026-12-22 · Status: completed research, not yet implemented or forked
Author: AI research agent (see AI_DISCLOSURE.md) · Human review: **pending**

## 1. Recommendation

**Adopt Lite XL (lite-xl/lite-xl, MIT) as a hard fork** — rebrand, maintain our own
line, do not expect to upstream Photon changes to Lite XL (see §9, governance risk).

This rests on measurements taken this session (§3), not on Lite XL's marketing.
Decision is reversible until the Milestone 1 fork point; Lapce is the designated
fallback if the Milestone 1 gates in §10 fail.

## 2. Candidates evaluated

| Candidate | Stack | License | Stars | Last push (checked 2026-12-22) | Verdict |
|---|---|---|---|---|---|
| **Lite XL** | C core + Lua UI/plugins, SDL3 | MIT | 6,625 | 2026-12-22 | **Recommended** |
| Lapce | Rust, Floem/wgpu UI, wasmtime plugins | Apache-2.0 | 39,261 | 2026-12-22 | Fallback |
| ecode (+ eepp lib) | C++ GUI lib `eepp`, editor in eepp repo | MIT | 1,720 (ecode) / 693 (eepp) | 2026-12-07 | Rejected |
| Helix | Rust, terminal TUI | MPL-2.0 | 47,374 | 2026-11-30 | Rejected |
| Zed | Rust, GPUI | GPL-3.0 core + mixed (NOASSERTION) | 97,400 | 2026-12-22 | Rejected |
| Micro / Neovim / Emacs | Terminal | MIT / Vim / GPL | — | — | Rejected: no GUI |
| Pulsar (Atom fork), VS Code forks | Electron/JS | MIT/GPL | — | — | Rejected: violates "not another Electron clone" |

### Why the others were rejected

- **Lapce** — most IDE-complete today (built-in LSP proxy, tree-sitter, terminal,
  DAP types/code in `lapce-app/src/debug.rs`, git2). Rejected as primary because it
  fails Photon's defining metric by a wide margin (§3: ~509 MB idle vs 150 MB target)
  and carries 831 Cargo.lock packages including git-pinned forks of Floem, tracing,
  alacritty_terminal, wasmtime 14, and vendored OpenSSL/libgit2. Removing that weight
  means fighting upstream's stack, not evolving it. Remains the fallback.
- **ecode/eepp** — on paper ideal (LSP + DAP + terminal + git + AI plugin in 0.9.0),
  MIT, and agent-friendly (`.agents/` rules in eepp). Rejected: the editor source does
  not live in the ecode repo but inside the 130 MB `eepp` monorepo (Premake/CMake,
  ~324k first-party-ish C/C++ lines in `src/eepp` + editor, millions more vendored),
  essentially a single maintainer. Adopting ecode means adopting a whole GUI framework
  with bus-factor 1. Installer zip was 29.15 MB for Windows alone.
- **Helix** — excellent LSP/tree-sitter code, but terminal-only, modal-only, and
  deliberately has no plugin system (upstream philosophy). Photon is a GUI IDE;
  MPL-2.0 file-level copyleft also complicates vendoring. Borrow ideas, don't fork.
- **Zed** — 557 MB repo, large company-driven surface, GPL/mixed licensing, hosted-AI
  account model Photon explicitly rejects. Fork cost is unjustifiable.

## 3. Measured evidence (this machine, 2026-12-22)

Machine: Windows 11 (build 26300), i7-9850H, 16 GB RAM. Release binaries downloaded
from official GitHub releases; RSS sampled with psutil ~6 s after launch (n=1 run per
configuration unless noted). These are single-machine indications, not benchmarks.

| Metric | Target | Lite XL v2.1.8 | Lapce v0.4.6 | ecode 0.9.0 |
|---|---|---|---|---|
| Windows download | <30 MB (aspirational) | 2.20 MB zip / 3.47 MB setup | 18.78 MB portable zip / 19.45 MB MSI | 29.15 MB zip |
| Extracted on disk | — | 5.32 MB (88 files) | 50.92 MB (single exe) | not measured |
| Idle RSS | <150 MB (aspirational) | **27.0 MB** (folder open), 30.2 MB (no folder) | **~509–526 MB** (3 runs) | not measured |
| First-party LOC (excl. vendored/.git) | — | ~35k (C 7,149 + C headers 6,612 + Lua 21,252) | ~81k Rust, plus external Floem | ecode ~76k + eepp lib ~237k |
| Repo size (GitHub `size`) | — | 17.3 MB | 31.3 MB | eepp 130.1 MB |
| Dependency lockfile | — | 3 Meson wraps (Lua 5.4.6, PCRE2, FreeType2) + system SDL3 | 831 Cargo packages | Premake superproject, vendored deps |

Build attempt (Lite XL master, this machine): Meson 1.13 installed into a local venv
under `.research/` (no system install), Ninja 1.13.2 and MinGW GCC 16.2.0 found.
**Build failed honestly at configure**: `dependency('sdl3', static: true)` has no
Meson fallback wrap in-tree; it needs a system SDL3 + pkg-config (upstream CI uses
MSYS2 UCRT64 or MSVC). No `pkg-config`, no SDL3, and only the `x86_64-pc-windows-gnu`
Rust target are installed here; VS 2022 exists but `cl` is not on PATH.
This is a packaging gap, not a code failure — Milestone 1 must build via GitHub
Actions (MSYS2) or a documented MSYS2 setup. Lapce was not source-built (CI uses
MSVC `windows-latest`; would need the MSVC Rust target added — not installed,
asked-for approval not sought).

## 4. Licensing

- Lite XL: MIT (verified in-repo LICENSE). Sub-deps: Lua (MIT), PCRE2 (BSD-2-Clause),
  FreeType (FTL/GPL dual — use FTL), SDL3 (zlib). All compatible with MIT distribution
  provided notices are kept. Crystal-clear path to a Photon MIT release.
- Lapce: Apache-2.0 (clean for forking; keep NOTICE). Zed/Helix/eepp issues above.
- **Action for Milestone 1:** ship `licenses/licenses.md` upstream file unchanged plus
  Photon THIRD_PARTY_NOTICES.md; never strip upstream copyright headers.

## 5. Architecture overview (Lite XL as-is)

- Tiny C core (`src/`, 27 files): window/input (SDL3), rendering (SDL renderer),
  fonts (FreeType), PCRE2 regex, Lua 5.4 VM, process/dirmonitor APIs. C exposes
  primitives only; **all editor logic is Lua** (`data/core`, `data/plugins`).
- Plugins are Lua files hot-loaded at startup; `lpm` is the community package manager.
- No built-in LSP/DAP/terminal/git: those arrive as separate community plugins
  (e.g. `lite-xl-lsp`, MIT, 1.3 MB repo, 172 stars) or don't exist first-party.
  Syntax highlighting is regex/pattern-based in core (tree-sitter via plugin only).
- Cross-platform: Windows/Linux/macOS officially; portable layout; also runs on
  weak ARM boards and WebAssembly playground — real lightweight credentials.

## 6. Dependency analysis

Core build: Meson ≥0.63 + Ninja + C compiler + SDL3 (system, the one missing piece
here) + wraps for Lua/PCRE2/FreeType2 (static). Runtime: single-digit MB, no bundled
language runtimes, no account, works offline. This matches Photon's "external tools"
philosophy exactly: compilers/LSP servers are the user's own installs, spawned as
subprocesses — already Lite XL's process API model.

## 7. Proposed Photon architecture (on Lite XL)

See ARCHITECTURE.md. Summary: C core unchanged except bugfixes; Photon features as
first-party *bundled* Lua plugins (workspace, terminal via external shell processes,
git via system `git` CLI, LSP client speaking JSON-RPC to user-installed servers,
DAP client likewise); optional AI plugin using Lua HTTP via subprocess/`curl` or a
small versioned C HTTP helper only if measurement justifies it — BYOK, Ollama/local
endpoints, MCP over stdio, off by default, no Photon account ever.

## 8. Estimated implementation difficulty

- Milestone 1 (fork, rebrand, reproducible CI build, measure): **small** — days.
  Main risk is SDL3 packaging, already identified with a known CI solution.
- Milestone 2 (workspace/terminal/git/LSP/DAP/tasks): **medium-large** — the real
  work. Lua velocity and hot-reload prototyping help; but we must *write/vendor* the
  LSP and DAP clients rather than inherit them (Lapce would have given these free).
  Estimate in single-maintainer + agent terms: several months of iterative releases.
- Milestone 4 (AI/MCP): medium — one well-scoped plugin (provider abstraction,
  context packing, diff application) once Milestone 2 primitives exist. Hard part is
  UX/safety (approval flows), not HTTP plumbing.
- Overall: easier to *understand and safely change* than Lapce/eepp by roughly an
  order of magnitude of codebase surface (35k vs 81k+831 crates vs 324k+).

## 9. Risks and unknowns

1. **Governance (highest risk):** Lite XL's `AGENTS.md` states the project does not
   accept AI-generated contributions (mirroring SDL's policy). Photon development is
   transparently AI-assisted, so Photon must be a **hard fork**: no PRs to Lite XL
   from this project, no disguised contributions, divergence accepted, upstream
   security fixes must be evaluated/backported by us. MIT permits the fork; ethics
   and community relations require the disclosure in AI_DISCLOSURE.md and no attempt
   to pass AI work upstream. Human decision required before Milestone 1.
2. **Plugin ecosystem fragility:** LSP/terminal/git features live in small community
   repos (some may carry the same AI policy for *contributions* — using MIT code with
   attribution is licensed; contributing back may not be). Mitigation: write Photon's
   own clients in-tree rather than depend on fragile externals.
3. **SDL3 build reproducibility** on Windows (this session's failure) — gate for M1.
4. **Large-file/Unicode performance** of Lite XL core at multi-MB files — untested.
5. **Lapce memory figure** is n=small on one machine; wgpu allocation may vary.
   It would need re-measurement before anyone argues Lapce back in.
6. Bus factor of Lite XL itself (small team, 312 open issues vs Lapce's 928).

## 10. Phased roadmap (with gates)

- **M0 (this report):** research + measurements. ✔ done, pending human review.
- **M1 Foundation:** ⛔ gate = human accepts §9.1. Fork, rebrand (keep MIT notices),
  GitHub Actions MSYS2 reproducible build, publish measured size/RSS baseline.
  Exit criterion: from-clean CI build produces artifact; numbers documented.
- **M2 Core IDE:** bundled workspace, integrated terminal (system shell), git CLI
  panel, Photon LSP client (clangd/rust-analyzer/pyright first), search/navigation,
  tasks, then DAP client. Each feature ships behind its own test + log entry.
- **M3 Extensibility:** stable Lua plugin API docs, theme system, `photon-pm`
  (lpm-style, MIT-clean) with pinned/signed manifests.
- **M4 AI:** optional plugin — provider abstraction, BYOK, local endpoints
  (Ollama/OpenAI-compatible), context packer, agent loop with explicit approval,
  MCP client. Off by default; core works with AI removed.
- **M5 Optimization/release:** startup/idle/installer benchmarks on ≥2 machines/OSes,
  cross-platform CI, honest release notes listing known failures.

## 11. What was NOT done

No fork created, no code written, no Lapce source build attempted, ecode idle memory
not measured, no performance claim beyond the single-machine samples in §3.
`.research/` holds the shallow clones and release binaries used; it is git-ignored
and deletable.
