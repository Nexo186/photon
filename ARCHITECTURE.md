# Photon Architecture (proposed, pre-implementation)

Status: draft from Milestone 0. Human review pending. See MILESTONE0_REPORT.md §7.

## Principles
External tools over bundled ones. LSP/DAP speak to user-installed servers/adapters.
Git = system `git` CLI. Shells/compilers = user's own. AI optional, BYOK/local-first,
MCP over stdio, no Photon account, core fully functional offline with AI removed.

## Layers (on the Lite XL fork)

1. **C core (upstream, bugfix-only)**: SDL3 window/input/render, FreeType, PCRE2,
   Lua 5.4 VM, process/dirmonitor APIs. Change only for defects; every change logged.
2. **Photon core Lua** (`data/core`, first-party): workspace/session, settings
   (TOML-ish user config, no telemetry), command palette, keymaps.
3. **Bundled IDE plugins** (first-party Lua, in-tree, MIT):
   `photon-lsp` (JSON-RPC over stdio to external servers; diagnostics, completion,
   hover, references), `photon-dap` (same pattern), `photon-terminal` (ConPTY/ptys
   via shell subprocess; degrade gracefully where unsupported), `photon-git`
   (system git), `photon-tasks` (build/run configs in workspace file).
4. **Optional AI plugin** (`photon-ai`, can be deleted with zero core impact):
   provider abstraction (OpenAI-compatible HTTP, Ollama, user endpoint), context
   packer (selection/file/workspace symbol), edit proposals as diffs requiring
   explicit approval, agent loop bounded + cancelable, MCP client. API keys read
   from environment/keychain-file only; never transmitted anywhere except the
   user-chosen endpoint; never required.
5. **Plugin distribution** (`photon-pm`): pinned manifests with hashes, MIT-clean.

## Data flow
Editor ⇄ Lua plugins ⇄ subprocesses (LSP/DAP/shell/git/compilers) — no daemon,
no cloud, no bundled runtimes. Optional HTTP helper in C only if a Lua subprocess
approach measurably fails; decision recorded in DEVELOPMENT_LOG.md.

## Non-goals
No Electron, no bundled toolchains/language runtimes, no account/telemetry,
no rewriting the C core, no upstreaming AI-generated patches to Lite XL.
