---
name: "pane"
description: "Shared private Rust multi-crate backbone at C:/code/pane (abix-/pane): 15 crates covering Iced GUI, filesystem, Win32, SQLite, loopback HTTP/MCP/ops, logging, secrets, TLS, RPG, generic brain/planning primitives, workflow DAG cluster engine, and private game simulation. Authoritative on the pane-First + Zero-Domain-Nouns Rule and the Public/Private Visibility Law between public abix-/modforge and private abix-/pane. Read before writing shared Rust infra, GUI code, workflow orchestration, or game systems."
---
# pane (Private Rust Backbone)

`abix-/pane` (`C:\code\pane`) is the single private multi-crate Cargo workspace for shared Rust infrastructure, desktop GUI, generic planning/brain primitives, and private game simulation across this account. Every app, CLI, daemon, bot, or private game on top should be a **thin domain wrapper** around `pane`.

## pane-First + Zero-Domain-Nouns Rule

Do **not** wait for a 2nd caller to put reusable capabilities in `pane`. Build straight into `pane` on Day 1 (and wire it to Caller #1 in the same change so there is zero shelfware) whenever the module passes the **Zero-Domain-Nouns Test**:

> *"Can every type, method, doc comment, and unit test be named without using a single noun from the app being built right now?"*

- **YES (domain-free)** -> Build directly in `C:\code\pane\pane-*` and wire Caller #1 immediately.
- **NO (app-specific nouns)** -> Keep in the thin app wrapper.

Moving existing code into `pane-*`: code used in 2 or more places goes first
(operator 2026-12-22). That order is for migrating; new code follows the rule
above.

## Public/Private Visibility Law (Non-Negotiable)

A **PUBLIC** repo can **NEVER** depend on a **PRIVATE** repo. Dependency arrows may only point **Private -> Public**.

```text
  PUBLIC:   abix-/modforge  (42 hook/UE/Unity modules + 127 shared game-sim modules)
                ^        ^
                |        |  (all 39 public mods + external clones build cleanly)
                |        |
  PRIVATE:  abix-/topside ------> abix-/pane (PRIVATE, flat root pane/pane-*)
                                   ├── 13 fast infra/GUI/RPG/brain crates (default-members)
                                   └── pane-game (32 private topside-only modules -> modforge)
```

- **"Would a random modder cloning `abix-/modforge` need this?"** -> Put it in **public `abix-/modforge`** (`topside` consumes `modforge` directly with zero duplication).
- **"Is this for private desktop apps, CLIs, daemons, bots, or private games (`topside`, `factoriobot`, `jbot`)?"** -> Put it in **private `abix-/pane`**.
- **Never** add a `pane-*` path or git dependency to `abix-/modforge`, `abix-/endless`, or any other `PUBLIC` repo.

## Authoritative Crate Catalog (DRY)

Do not duplicate the crate table here. Read `C:\code\pane\README.md` for the live workspace crate table and `C:\code\pane\<crate>\README.md` for per-crate `Scope & Authority` (`Owns` / `Out of Scope`), module, and API maps. Both are auto-generated in ~30 ms from `Cargo.toml` and `//!` doc comments by `rig doc gen` (verified by `rig doc gen --check`).

- **`pane-workflow` + `pane-gui::workflow_view`:** First-class YAML `TemplateDef`, `WorkflowDef` (including nested `uses: workflow/<id>` sub-workflows with cycle guard), and `ScheduleDef` DAG engine with cross-node `ClusterStepExecutor` (`POST /workflow/exec-step`), durable SQLite `RunStore`, and edge-to-edge `Workflows | Templates | Schedules` workbench with non-overlapping orthogonal hover-highlighted DAG routing and Run History. Use AWX-aligned **Templates** terminology (never `Tasks`, which collides with `onelog` todo tasks).

## Invariants

1. **GUI renderer:** Always keep `wgpu` + `crisp` enabled across all `pane-gui` apps. Never downgrade to `tiny-skia`-only.
2. **Android `arm64-v8a` safety:** Crates consumed by `onelog` (`pane-fs`, `pane-win`, `pane-sqlite`, `pane-tls`, `pane-gui`) must compile cleanly on Android with no-op fallbacks for Windows-only features.
3. **Fast default tests:** Keep `default-members` in `C:\code\pane\Cargo.toml` limited to the fast infra/GUI/RPG/brain crates so bare `cargo test` finishes quickly without compiling `modforge`, while `cargo test --workspace` verifies every crate including `pane-game`.
4. **Zero shelfware:** Every new primitive in `pane` must be wired into at least one real caller in the same change.
5. **Clippy and docs clean:** Maintain `cargo clippy --workspace --all-targets -- -D warnings`, workspace unsafe lints (`unsafe_op_in_unsafe_fn = "deny"`, `undocumented_unsafe_blocks = "deny"`), and `rig -C C:\code\pane doc gen --check`.
