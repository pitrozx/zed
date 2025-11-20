<!-- .github/copilot-instructions.md for Zed repository -->
# Copilot / AI agent instructions (concise)

Purpose: quickly orient an AI coding agent to be productive in this monorepo.

- **Big picture**: Zed is a Rust workspace with many crates under `crates/` (UI, agents, clients, servers). Core patterns are:
  - Cargo workspace in `Cargo.toml` — most work is done at the crate level (`cargo build -p <crate>` or `cargo test -p <crate>`).
  - Nix and container support for reproducible dev environments: see `shell.nix` and `flake.nix`.
  - UI primitives live in GPUI-style crates (see `CLAUDE.md` for UI conventions — `cx` context, `Entity<T>`, `spawn` patterns).

- **Key directories to inspect when reasoning about a change**:
  - `crates/agent*`, `crates/agent_servers/`, `crates/agent_ui/` — agent implementations and UI glue.
  - `crates/extension_host/`, `crates/extension_cli/` — extension hosting and CLI integration.
  - `crates/client/`, `crates/remote/` — network clients and remote protocols (example: `crates/remote/src/remote_client.rs`).
  - `docs/src/ai/` — user-facing AI rules and how external agents are wired (`rules.md`, `external-agents.md`).

- **Project-specific conventions (do not invent alternatives)**:
  - Prefer explicit error propagation; avoid `unwrap()` (see `CLAUDE.md`). Use `?`, `match`, or `.log_err()` when intentionally ignoring errors.
  - Use descriptive variable names and avoid one-letter names.
  - Prefer `src/some_module.rs` over `mod.rs` style modules.
  - Use `./script/clippy` instead of calling `cargo clippy` directly — the script runs workspace-wide checks and extra tools.
  - GPUI patterns: functions taking `cx` (context) put callbacks after `cx`; use `cx.spawn(async move |cx| ...)` and `Task::ready` for simple tasks — see `CLAUDE.md`.

- **Build / test / lint workflows**:
  - Local build: `cargo build --workspace` or `cargo build -p <crate>`.
  - Run tests selectively: `cargo test -p <crate>` or workspace tests `cargo test --workspace`.
  - Lint: `./script/clippy` (runs clippy workspace-wide and additional checks locally).
  - Reproducible dev shells: `nix develop` or open the provided devcontainer if available.

- **AI / agent-specific files the agent should look for**:
  - `CLAUDE.md` — project coding guidelines and GPUI explanations (already present in repo root).
  - `docs/src/ai/rules.md` and `docs/src/ai/external-agents.md` — explain `.cursorrules`, `.clinerules`, `CLAUDE.md`, and how external agents are discovered.
  - Project uses ad-hoc rule files: `.cursorrules`, `.windsurfrules`, `.clinerules` and optional `CLAUDE.md` in project roots — prefer reading these over guessing behavior.

- **Integration points & communication patterns**:
  - Many components communicate via well-defined crates and APIs. Look for inter-crate types in `crates/*/src/*.rs` and shared types in `crates/*/*_types` crates.
  - External agent integrations are documented in `docs/src/ai/external-agents.md` and may depend on Agent Client Protocol (ACP) conventions.

- **When editing code — practical checklist**:
  - Run `./script/clippy` after changes (fast feedback on style/warnings).
  - If changing public APIs, update the crate's `Cargo.toml` and ensure other crates build.
  - For UI code, follow GPUI patterns in `CLAUDE.md`: prefer `Entity<T>`, explicit `Window` args, `cx.notify()` when state changes.
  - Avoid broad workspace test runs during iterative edits; use `-p <crate>` to save time.

- **Examples**:
  - To understand remote client behavior, open `crates/remote/src/remote_client.rs` and follow types back to `crates/remote/Cargo.toml` and caller sites under `crates/*`.
  - To implement UI changes, search for `cx.spawn` and `Entity<T>` implementations across `crates/*/src`.

- **Limitations / What not to change**:
  - Do not change global build tooling without mentioning `script/clippy`, `shell.nix`, or `flake.nix` in the PR description.
  - Do not replace GPUI idioms with unrelated frameworks — adhere to `CLAUDE.md` conventions.

If anything here is unclear or you'd like me to expand a section (examples, specific crates to mention, or CI commands), tell me which part and I will iterate.
