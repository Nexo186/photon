# Photon — Milestone 2 Scoping Report (investigation only, no implementation)

Date: 2026-12-22 · Status: for human review. No feature code written.
Evidence: shallow clones inspected in `.research/plugins/` (git-ignored),
GitHub API metadata, and benchmarks in BENCHMARKS.md. Plugin repos under the
lite-xl org are treated under the same no-upstream-submission rule as Lite XL
itself (none of the inspected repos contain an `AGENTS.md`; policy still applies
to Photon by our own decision). MIT code may be forked with attribution;
**code with no LICENSE file may not be copied at all** — see lintplus/lite-xl-ide.

Categories: **Native** = Photon core/bundled-first-party, always present.
**Plugin** = independently installable/removable Lua (or small native) plugin.
**External** = user-installed tool Photon invokes, never bundles or reimplements.

## 0. Dependency budget (applies to every M2 feature, measured like BENCHMARKS.md)

Baseline to protect: zip 3.69 MB · cold start 176 ms (empty) / 282 ms (medium
project) · idle RSS 28.7 MB (empty) / 30.7 MB (medium project).

| Budget | Limit for all of M2 | Rationale |
|---|---|---|
| Installer/bundle zip | ≤ 7.5 MB total (≈2× baseline, <30 MB target) | Headroom for plugins, not bloat |
| Idle RSS, feature off / no servers | ≤ 45 MB | Baseline 27–30 MB must remain recognizable |
| Cold startup to window | ≤ 350 ms median (medium project) | Baseline 282 ms |
| New bundled binaries/runtimes | **none**, except the terminal native lib (≤1 MB) if terminal adopted | No bundled servers/compilers/shells, ever |
| New third-party deps per feature | each named, MIT-compatible, pinned, size-counted in PR | No dependency monsters |
| Child processes | servers/shells/compilers are external, spawned on demand only, excluded from idle RSS but **reported separately when active** | Honest accounting |

Every M2 implementation PR must report: Δzip KB, Δcold-start ms, Δidle-RSS
(off and on), child processes spawned. Exceeding a budget requires a written
exception in DEVELOPMENT_LOG.md approved by the user.

## 1. Language intelligence (LSP)

Existing ecosystem (inspected):
- `lite-xl/lite-xl-lsp` — MIT, ★172, pushed 2026-11-01, **7,468 LOC Lua**,
  1,190 KB repo. Full client: completion, hover, signature, definition/
  implementation, references, document/workspace symbols, formatting,
  diagnostics (passive). Depends on `lite-xl-widgets` (**9,981 LOC**, MIT,
  ★51, pushed 2025-01-27). Optional: lintplus (diagnostics UI), snippets.
  Ships its own `json.lua`. Gracefully degrades without optionals.
- `lite-xl/lite-xl-lsp-servers` — MIT, 367 LOC of per-server configs. Useful
  as config *examples*; its install-the-binary model is rejected for Photon.
- `lite-xl-widgets` — UI toolkit the LSP plugin needs (message boxes etc.).

Proposal:
- **External:** language servers (clangd, rust-analyzer, pyright, gopls…) —
  user-installed, configured by command path in user/project config. Photon
  never downloads or bundles a server.
- **Plugin:** fork `lite-xl-lsp` + `lite-xl-widgets` (MIT, attribution kept)
  as bundled-but-disableable first-party plugins. They are pure Lua: zero
  native deps, hot-reloadable, removable without core changes. Cost to
  measure at implementation: widgets+lsp ≈ 17.5k LOC Lua (~300 KB source).
- **Native:** nothing new. Core already has the process API; JSON-RPC lives
  in the plugin. (Writing our own LSP client from scratch was considered and
  rejected: 7.5k LOC of maintained protocol code to save ~0 native bytes.)
- **Open license issue:** `liquidev/lintplus` (diagnostics rendering, 2,295
  LOC, ★63) has **no LICENSE file** → cannot be vendored. Options, in order:
  (a) ask maintainer for MIT license; (b) Photon writes a minimal diagnostics
  view (LSP plugin already has a diagnostics list without it). Do not copy
  lintplus code meanwhile.

## 2. Project management / workspace

Already native in Photon core (bundled `data/plugins`, measured):
`treeview` 894 LOC, `workspace` 246 (session save/restore), `projectsearch`
419, `autocomplete` 733, `autoreload`, `detectindent` — plus core mechanisms:
recent projects, `config.ignore_files`, dirwatch, and a **project module
hook** `core.load_project_module()` loading `.lite_project.lua` from the
project root (data/core/init.lua:1050).

Proposal:
- **Native:** keep exactly this core. Add only a documented Photon settings
  convention *inside* `.lite_project.lua` (standard `config.*` table) —
  no new config file format, no VS-Code-style settings sprawl. Project
  config stays one Lua file, user-owned, git-committable.
- **Plugin:** `editorconfig` (in `lite-xl-plugins`, optional), `search_ui`
  (29 KB single file) if projectsearch UX proves insufficient.
- **External:** none required. Optional later: system `rg` as a search
  accelerator behind a flag, only if projectsearch benchmarks demand it.

## 3. Git integration

Existing ecosystem (inspected):
- `lite-xl/lite-xl-scm` — MIT, ★7, **stagnant since 2023-05-16**, 2,786 LOC;
  git backend 449 lines via async `process` calls to the `git` binary;
  ships fossil backend too; needs widgets + language_diff for full UX.
- lite-xl-plugins single-files: `gitstatus` (5 KB, branch + +/− in status
  bar), `gitopen` (1.6 KB, open file at HEAD).
- External single-purpose: `gitdiff_highlight` (gutter), `gitblame` (per-line
  blame popup) — each tiny, MIT-class community plugins.

Proposal:
- **External:** system `git` CLI (required, on PATH). Never libgit2, never a
  bundled git — the Lapce lesson (vendored libgit2/OpenSSL) is the anti-pattern.
- **Plugin:** evaluate-fork `lite-xl-scm` git backend *or* compose the tiny
  singles (gitstatus + gutter + blame). Given scm's 3.5-year stagnation,
  the likelier path is a small Photon-first-party git plugin (~500–1,000 LOC)
  modeled on scm's backend interface, plus gitstatus. Decision at M2
  implementation time with a spike measuring both.
- **Native:** nothing in C core. Status bar already exists.

## 4. Terminal

Existing ecosystem (inspected):
- `adamharrison/lite-xl-terminal` — MIT (Lite XL Team, 2023), ★59, pushed
  2026-10-27 (active), C 1,650 LOC + Lua 1,034 LOC. Full xterm-256color
  emulator: scrollback, alt-buffer (vim/htop), selection/copy, resize,
  signals. Native build via its build.sh; submodule `lib/lite-xl` is only
  headers. **No third-party libraries** — OS APIs only (ConPTY on Windows).
- Older `benjcollins/lite-xl-terminal` needs winpty → rejected (extra native dep).

Proposal:
- **Plugin (the one justified native dependency):** adopt lite-xl-terminal
  as an independently installable plugin, built per-platform in CI later.
  Pure-Lua terminal is impossible (PTY/ConPTY), so this is the single
  sanctioned native addition, budgeted ≤1 MB binary, zero library deps.
  Removable: deleting the plugin leaves a fully working Photon.
- **External:** the user's shell (`pwsh`/`cmd`/`bash`/`zsh`, `$SHELL`).
  Photon implements no shell.
- **Native:** nothing. Core `process` API stays as-is; no emulator in the C core.

## 5. Build system, tasks, diagnostics

Existing ecosystem (inspected):
- `lite-xl/lite-xl-ide` (`build` + `debugger`) — **no LICENSE file** (GitHub:
  license null, ★45, pushed 2026-04-17, self-described experimental).
  Build plugin: 941-line init + backends for make/cmake/meson/gradle/shell/
  internal-compile-commands, messages window, clickable errors. Debugger:
  `dap.lua` (174 LOC) + 809-line model/UI. **Cannot be copied.** Its backend
  *design* (adapt build system by detection, config targets in Lua) is the
  reference behavior.
- `liquidev/lintplus` — no LICENSE (see §1); linter definitions for many
  tools, ErrorLens-style rendering.
- Core already: `logview` (output pane), `process` API, status bar.

Proposal:
- **External:** compilers/build tools (make/cmake/meson/ninja/msbuild/cargo…)
  and linters/formatters — user-installed, invoked as configured commands.
- **Plugin (write Photon-first-party, clean-room from observed behavior):**
  a `photon-tasks` plugin: named tasks in `.lite_project.lua`
  (`config.tasks = { build = "make -j8", test = "…" }`), output to logview,
  parse `file:line:col` diagnostics → clickable list, run-on-save optional.
  Estimated 600–1,200 LOC Lua; zero deps. Build-system *detection* helpers
  (Makefile/CMakeLists/meson.build present?) are ~50 lines, not a framework.
- **Native:** nothing new in core. Clickable diagnostics live in the plugin.
- **Debugger/DAP:** defer post-M2. When done: Photon-written DAP client
  plugin (JSON-RPC over stdio to user-installed adapters), informed by
  lite-xl-ide's structure but not copied (license). Never bundle adapters.

## 6. Summary matrix

| Area | Native (core) | Plugin | External tool |
|---|---|---|---|
| LSP | — (process API exists) | fork lsp+widgets (MIT); own diagnostics if lintplus unlicensed | language servers |
| Project/workspace | treeview/workspace/search/recents/`.lite_project.lua` (exists) | editorconfig (optional) | (optional `rg` later) |
| Git | — | small Photon git plugin (scm-informed) | system `git` |
| Terminal | — | lite-xl-terminal (MIT, native lib ≤1 MB) | user's shell |
| Build/tasks/diag | logview (exists) | Photon tasks plugin (clean-room) | make/cmake/meson/compilers/linters |
| Debugger (later) | — | Photon DAP client (clean-room) | debug adapters |

Net new bundled code if all adopted: ~17.5k LOC Lua (lsp+widgets) + ~2–3k LOC
Lua (git+tasks) + 1 native terminal lib. Net new *dependencies*: none beyond
OS APIs. Everything except core stays deletable without breaking the editor —
that is the structural guard against becoming VS Code with extra steps.

## 7. Risks / unknowns

- lintplus & lite-xl-ide license absence blocks the two most convenient
  diagnostics/build codebases; clean-room rewrites cost more than forks.
- lite-xl-scm stagnant (2023); git spike must decide fork-vs-rewrite.
- Widgets (2025-01) and LSP are the maintenance-critical forks; Photon owns them.
- Terminal native plugin needs CI matrix work (MSYS2/ConPTY) at adoption time.
- `.lite_project.lua` is Lua executed from a cloned repo — same trust model as
  Lite XL today; document it, never auto-trust silently in docs.
- Benchmarks are single-machine (see BENCHMARKS.md caveats).

## 8. Decision requested

Approve/reject/amend per area, especially: (a) fork lsp+widgets as bundled
plugins; (b) terminal native-lib exception to the budget; (c) clean-room
tasks plugin instead of lite-xl-ide; (d) git spike fork-vs-rewrite.
No implementation until this review. Milestone 2 implementation order
suggested: project-config docs → git → tasks → LSP → terminal → (DAP later),
each behind the §0 budget report.
