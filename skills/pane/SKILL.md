---
name: "pane"
description: "Shared private Rust multi-crate backbone at C:/code/pane (abix-/pane): 14 crates covering Iced GUI, filesystem, Win32, SQLite, loopback HTTP/MCP/ops, logging, secrets, TLS, RPG, generic brain/planning primitives, and private game simulation. Authoritative on the Public/Private Visibility Law between public abix-/modforge and private abix-/pane. Read before writing shared Rust infra, GUI code, or game systems."
---
# pane (Private Rust Backbone)

`abix-/pane` (`C:\code\pane`) is the single private multi-crate Cargo workspace for shared Rust infrastructure, desktop GUI, and private game simulation across this account. Check `pane` before re-implementing any shared helper in a consumer repo.

## Public/Private Visibility Law (Non-Negotiable)

A **PUBLIC** repo can **NEVER** depend on a **PRIVATE** repo. Dependency arrows may only point **Private -> Public**.

```text
  PUBLIC:   abix-/modforge  (42 hook/UE/Unity modules + 127 shared game-sim modules)
                ^        ^
                |        |  (all 39 public mods + external clones build cleanly)
                |        |
  PRIVATE:  abix-/topside ------> abix-/pane (PRIVATE, 14 crates)
                                   ├── 13 fast infra/GUI/RPG/brain crates (default-members)
                                   └── pane-game (32 private topside-only modules -> modforge)
```

### Placement Rule of Thumb
- **"Would a random modder cloning `abix-/modforge` need this?"** -> Put it in **public `abix-/modforge`**. Private games (`topside`) consume `modforge` directly with zero duplication.
- **"Is this for private desktop apps, CLIs, daemons, or private games (`topside`, `endless`)?"** -> Put it in **private `abix-/pane`**.
- **Never** add a `pane-*` path or git dependency to `abix-/modforge`, `abix-/endless`, or any other `PUBLIC` repo.

## Crate Inventory (`C:\code\pane\crates\`)

| Crate | Default Member | Scope | Primary Consumers |
| --- | --- | --- | --- |
| `pane-fmt` | Yes | Zero-dep byte, duration, age, count, and UTF-8 truncation helpers | `rig`, `abixio-ui` |
| `pane-fs` | Yes | Atomic file writes, APPDATA config paths, JSON helpers, `FileLockGuard` | `pane-gui`, `rig`, `onelog` |
| `pane-win` | Yes | Zero-dep `build.rs` `.res` icon linker, DWM dark chrome, detached Job-breakaway spawn, thread priority, `SingleInstance` mutex, shell open/reveal | All 7 GUI repos, `rig` |
| `pane-log` | Yes | Bounded O(1) `RingBuf<T>` and thread-safe `LogSink` | `abixio-ui` |
| `pane-secrets` | Yes | Thin OS keyring `SecretStore` wrapper (`keyring 4`) | `abixio-ui`, `awx-ui` |
| `pane-tls` | Yes | Pure-Rust Android-safe `rcgen` self-signed identity, SHA-256 fingerprint, PEM loaders | `onelog` |
| `pane-sqlite` | Yes | WAL opener, migrations, online backup, read-only open, integrity check | `rig`, `onelog`, `clipfinder`, `device-security` |
| `pane-ctrl` | Yes | Pure-std loopback HTTP control plane, health client, constant-time `ct_eq` | `rig`, `pane-mcp` |
| `pane-mcp` | Yes | Stateless MCP JSON-RPC 2.0 server (stdio and Streamable HTTP) and `StdioClient` | `rig` |
| `pane-ops` | Yes | Typed `OpRegistry`, panic-isolated dispatch, latency metrics, HTTP/MCP bridges | Private daemons and games |
| `pane-rpg` | Yes | Engine-agnostic RPG framework (13 modules: XP, skills, effects, triggers, store, tracker) | Private Rust games |
| `pane-brain` | Yes | Generic algorithmic agency primitives (`arbiter`, `goap`, `dag`, `watchdog`, `path`; 0 unsafe) | `factoriobot`, `jbot`, `topside` |
| `pane-gui` | Yes | Iced 0.14 (`wgpu` + `crisp`) design system: 4 themes (Tokyo Night default, Obsidian Dark, Ledger Dark, Ledger Light), shell, splitter, command palette, menu, toast, tree, file view, log view, editor, icons | `onelog`, `clipfinder` (`library`, `sesh`), `device-security`, `eufy`, `abixio-ui`, `awx-ui`, `lotj` (`jbot-ui`) |
| `pane-game` | No | 32 private game simulation modules (`arch_gen`, `combat_feel`, `craft_feel`, `dialogue_gen`, `gun_feel`, `heist_plan`, `loot_juice`, `map`, `movement_feel`, `multiplayer`, `palette`, `parry_block`, `places`, `style_meter`, `world2d`, etc.); depends on public `modforge` | `topside`, `topside-content` |

## Invariants

1. **GUI renderer:** Always keep `wgpu` + `crisp` enabled across all `pane-gui` apps. Never downgrade to `tiny-skia`-only.
2. **Android `arm64-v8a` safety:** Crates consumed by `onelog` (`pane-fs`, `pane-win`, `pane-sqlite`, `pane-tls`, `pane-gui`) must compile cleanly on Android with no-op fallbacks for Windows-only features.
3. **Fast default tests:** Keep `default-members` in `C:\code\pane\Cargo.toml` limited to the 13 fast infra/GUI/RPG/brain crates so bare `cargo test` finishes quickly without compiling `modforge`, while `cargo test --workspace` verifies all 14 crates including `pane-game`.
4. **Zero shelfware:** Only extract primitives into `pane` when at least one real consumer is collapsed onto them in the same change.
5. **Clippy clean:** Maintain `cargo clippy --workspace --all-targets -- -D warnings` with zero warnings and workspace lints (`unsafe_op_in_unsafe_fn = "deny"`, `undocumented_unsafe_blocks = "deny"`).
