---
name: "rust"
description: "Rust development standards and patterns: concurrency primitives, zero-alloc hot paths, unsafe + FFI doctrine, async patterns, workspace structure, build profiles, testing, crate preferences. Cites canonical examples in public abix- repos. **Rust is the default language for new work.** Use when writing Rust; for ECS / Bevy code read the `bevy` skill, for WGSL shaders the `wgsl` skill."
---
# Rust

**Rust is the default language for new work in this account.**
Reach for another language only when forced by the target
environment (C# for Unity IL2CPP / MelonLoader; GDScript for
Godot; PowerShell for Windows admin; Go where an existing Go
codebase has gravity). When a task could be done in Rust OR
another language and there's no environmental constraint,
pick Rust.

Distilled from doing it across [`abix-/Grounded2Mods`](https://github.com/abix-/Grounded2Mods) (`ueforge`
+ consumer mods), [`abix-/abixio`](https://github.com/abix-/abixio) + [`abix-/abixio-ui`](https://github.com/abix-/abixio-ui) (S3
server), [`abix-/chromium-extensions`](https://github.com/abix-/chromium-extensions) (Rust/WASM extension),
and [`abix-/endless`](https://github.com/abix-/endless) (Bevy game). When you need a concrete
canonical example, look in those repos.

For ECS / Bevy code read the `bevy` skill (different idiom).
For WGSL shaders, the `wgsl` skill. For the abixio S3 server,
the `abixio` skill. For UE4SS Rust mod doctrine, `ueforge`.
For shared private workspace crates (GUI, FS, Win32, SQLite, HTTP/MCP, TLS, secrets, private game sim) and the public `modforge` vs private `pane` visibility law, read the `pane` skill.

## Concurrency primitives: which to reach for

The std types are rarely the right choice. Default picks:

| Need | Use | Why |
|---|---|---|
| Mutex (any) | **`parking_lot::Mutex`** | Faster, smaller, no poison. The standard pick across every project. |
| Read-mostly hot state | **`arc_swap::ArcSwap<T>`** | Snapshot via `load_full()`: no lock on hot path. Writers swap an `Arc<T>` atomically. Reference site: ueforge's `ProcessEventHook` snapshots the live handler this way; abixio's hot config. |
| Concurrent map | **`dashmap::DashMap`** | Shard-locked. Used for abixio's write cache, read cache, hush's per-host detector state. |
| String-keyed map (small keys) | **`foldhash::HashMap`** | Faster than std SipHash + FxHash + aHash on small-string keys per maintainer benchmarks. Hush + abixio both swapped to it. |
| Atomic flag / counter | `std::sync::atomic::Atomic*` | Std is fine. Use `Relaxed` unless you need a memory order. |
| One-time init | `std::sync::OnceLock<T>` (sync) or `tokio::sync::OnceCell` (async) | Pinned by stable since 1.70. Use this, not `lazy_static` / `once_cell` crates. |
| Channel | `tokio::sync::mpsc` (async) or `crossbeam-channel` (sync) | `std::sync::mpsc` is fine for trivial cases but loses to crossbeam at any non-trivial throughput. |
| Empty-check fast path | `AtomicUsize` shadow | Mirror your real-state length in an atomic so the hot path bails with one `load(Relaxed)` instead of taking the mutex. ueforge's PE_QUEUE does this. |

`Arc<T>` is fine; **do not reach for `Rc`/`Arc` reflexively** to
work around ownership: restructure ownership first.

## Zero allocations on hot paths

The non-negotiable default in performance-sensitive code:
per-frame callbacks, `ProcessEvent` trampolines, request
handlers, render loops, tight inner loops.

Hot-path budget is single-digit nanoseconds and **zero
allocator traffic per fire**. To meet that:

- Do NOT allocate `String` / `Vec` / `Box` / `HashMap` /
  formatted strings on hot paths. Use `&str`, slices, stack
  buffers (`[u8; N]`), or pre-allocated reusable storage.
- Do NOT lock mutexes unless work is actually about to happen.
  Use atomic shadows: an `AtomicUsize` mirroring queue length
  lets the hot path bail with one relaxed load when the queue
  is empty, without ever taking the mutex.
- Resolve external identifiers (UE object names, file paths,
  hash keys) **ONCE**; cache the resolved pointer / index /
  handle in an `AtomicUsize` / `OnceLock` / `ArcSwap`. Per-fire
  compare is then a pointer / integer compare, not a string
  compare. See ueforge's `LazyFunctionPtr`,
  `find_class_fast` (name-cached), `NameResolver::to_string`
  (FName u64 -> String cache), `UClass::cached_native_properties`
  (`Arc<[NativeProperty]>` after first lookup).
- Branch out of the hot path **EARLY**. First lines of any
  per-frame callback: cheap atomic loads + branches that bail
  when there's nothing to do.
- Prefer **`Arc<str>` over `Arc<String>`** for shared read-only
  strings (one less allocation; `Arc::from(s.as_str())`).
- Prefer **`Arc<[T]>` over `Arc<Vec<T>>`** for shared read-only
  slices (same reason).
- For mmap-backed bytes: use **`bytes::Bytes::from_owner(...)`**
  to hand out a `Bytes` view without copying the mmap. abixio
  cold-GET populate uses this.
- For serialization into mmap-backed targets: use
  **`serialize_into(&mut writer, value)`** so bytes flow
  straight from serde into the mmap without an intermediate
  `Vec`. abixio's `needle::serialize_into` does this.

Cold paths (init, user clicks, error reporting) can allocate
freely. Discipline is about hot paths only. Apply from day
one: don't ship-then-optimize.

## Async patterns (tokio)

- **`mpsc::try_send` for fire-and-forget back-pressure.** When
  the producer should NEVER block the hot path, use `try_send`
  + log-and-drop on `Full`. abixio's WAL writes use this:
  fire-and-forget channel send, ack after append not after
  send. Channel `try_send` returns `TrySendError` immediately.
- **Pipeline large writes via `mpsc(N)` + spawned writer task.**
  abixio's `encode_and_write` does this for >= 1MB PUTs:
  `mpsc(8)` between encode task and writer task. Matches
  rustfs's mpsc pattern + minio's ring-buffer-per-writer
  design. 1GB PUT went 317 -> 449 MB/s.
- **Choose between buffering and streaming based on size.**
  abixio's `WalShardWriter` is dual-mode: <= 64KB buffered in
  RAM, >= 1MB promoted to streaming so disk write overlaps
  network receive.
- **Ack-after-work, not ack-after-channel.** If a worker
  consumes from a channel, the producer's "success" signal
  should fire after the worker has done the durable work:
  not after `send` returned. Channels are conduits, not
  promises.
- `tokio::sync::broadcast` for one-to-many fan-out; `watch` for
  current-value-only single-slot pub/sub.
- Don't sprinkle `.await` across hot paths that don't need it.
  Async tax is real; sync code in an async runtime is fine.

## Unsafe doctrine

- **Every `unsafe { ... }` block carries a `// SAFETY: <reason>`
  comment.** Enforce via the workspace lint:
  ```toml
  [workspace.lints.clippy]
  undocumented_unsafe_blocks = "warn"
  ```
  Set to `warn` while legacy blocks get annotated; bump to
  `deny` once clean. Reviewers grep `SAFETY:` to audit invariants.
- **Premature `unsafe` is a code smell.** Prove the safe
  alternative is insufficient first.
- **`catch_unwind` at every Rust -> foreign boundary.** Any
  callback the host calls from C / FFI / a vtable / a
  `ProcessEvent` trampoline must `catch_unwind` so a Rust
  panic doesn't unwind into a frame that doesn't know what
  unwinding is. ueforge does this in every PE trampoline.
- **`catch_unwind` per item when walking foreign data**, so
  one bad item doesn't kill the walk. ueforge's discovery
  iterator wraps each UObject visit this way.
- **On Windows: SEH-wrap calls into native code that may
  raise structured exceptions** (page faults from bad reads,
  etc.). `catch_unwind` does NOT catch SEH; use the
  `windows-sys` `SetUnhandledExceptionFilter` /
  `AddVectoredExceptionHandler` family, or a small C shim.
  ueforge's `AppendString` and FString walker do this.
- **Bounds-check before deref** when reading foreign indices.
  Don't trust an FName index, an FProperty offset, a
  GObjectsView slot count, etc. Bound the read, then deref.
- **Cap recursive walks + detect cycles.** ueforge caps
  is_a super-chain at 64; FString walk caps total bytes +
  detects cycles. Fix what looked like an infinite loop ONCE,
  in the walker, not in every caller.
- **`VirtualQuery` guard pointer reads on Windows** when
  walking foreign data structures that may have stale or
  freed pointers (FFieldClass, Children, etc.).

## Project structure

### Workspace layout

For multiple crates:

```toml
# Cargo.toml at repo root
[workspace]
resolver = "3"
members = ["crate-a", "crate-b", "framework"]

[workspace.package]
version = "0.1.0"
edition = "2024"
rust-version = "1.95"
license = "MIT"
publish = false

[workspace.dependencies]
# Pinned shared deps -- crates opt in with `serde.workspace = true`.
serde = { version = "1", features = ["derive"] }
serde_json = "1"
parking_lot = "0.12"
arc-swap = "1"
anyhow = "1"
# etc.

[workspace.lints.clippy]
undocumented_unsafe_blocks = "warn"
# project-wide lints land here; crates opt in with `[lints] workspace = true`
```

Per crate:

```toml
[package]
name = "my-crate"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
serde = { workspace = true }
serde_json.workspace = true
local-thing = { path = "../local-thing" }

[lints]
workspace = true
```

Pin shared deps in `[workspace.dependencies]`. Project-wide
lints in `[workspace.lints]`. Per-tool config goes in
`[package.metadata.<tool>]`: the cargo-tool ecosystem reads
that section without polluting the public manifest.

### `rust-toolchain.toml` + `.cargo/config.toml`

```toml
# rust-toolchain.toml
[toolchain]
channel = "stable"
components = ["clippy", "rustfmt"]
targets = ["x86_64-pc-windows-msvc"]

# .cargo/config.toml
[build]
target = "x86_64-pc-windows-msvc"

[alias]
deploy = "run --release --bin <deploy-cli> --"

[target.'cfg(not(target_arch = "wasm32"))']
rustflags = ["-C", "target-cpu=native"]
```

Pinning toolchain via `rust-toolchain.toml` makes builds
reproducible; cargo auto-installs the target. Aliases let you
expose project-specific subcommands (`cargo deploy`).

### `[[bin]]` targets vs separate crates

When a project needs a helper CLI built on top of its library
(deploy tool, fixture generator, fuzzer), prefer **`[[bin]]`
targets inside the same crate** over a sibling crate:

```toml
[[bin]]
name = "deploy"
path = "src/bin/deploy.rs"
```

ueforge collapsed `ueforge-deploy` (separate crate) into a
`[[bin]]` after this lesson. Wins: one fewer crate, the bin
shares lints / dev-deps / `[lints]` config, faster compile
because the library is built once. Use a sibling crate only
when the bin has fundamentally different dep tree (e.g. needs
heavy GUI deps the library shouldn't carry).

### Multiple cdylibs in one workspace: per-crate `target_dir`

Two cdylibs both compile to `main.dll`: they collide on
`target/release/main.dll`. Fix:

```toml
[package.metadata.ueforge]
target_dir = "target/my-mod"
```

Then your deploy tool (or `cargo build -p <mod> --target-dir
target/<mod> --release`) honors that path.

## Build profiles

### Release: the build that runs

**Why release, not debug.** Every binary is built and run as release
(`target/release`), the build the onelog task manager starts; debug
only when asked. Tests stay debug (they are not what runs).

- What we run is what we measure. A debug build is unoptimized, often
  several times slower, so a profile of it shows costs the real
  program does not have. On 2026-10-17 a debug profile of onelog
  could not be compared with a release one, so the chart fix's gain
  could not be measured cleanly.
- One build everywhere. The task manager, `rig` (`rig swap`,
  `rig run`, `rig restart`), and Claude all start the same exe, so a fix
  tested by one is the fix the others run.

**Why this profile.** The release build is rebuilt all day, so it must
be fast to rebuild as well as fast to run:

```toml
[profile.release]
panic = "abort"
opt-level = 3
```

| Setting | What it does | Why |
|---|---|---|
| `opt-level = 3` (Cargo's default) | full inlining, vectorizing, loop unrolling | the speed release exists for; `s` / `z` only when binary size is the product |
| `panic = "abort"` | no unwinding tables | smaller, faster hot paths; dev keeps `unwind` for backtraces (below) |
| no `lto` (Cargo's default: within each crate only) | `lto = "thin"` / `"fat"` re-optimize the whole program together at link time | that link runs on EVERY rebuild and was most of the time: onelog 196 s rebuild, 29 s of it compiling onelog, the rest the LTO link. It buys a few percent of runtime speed at most (not measured on onelog), paid every edit |
| no `codegen-units = 1` (Cargo's default: 16) | `1` makes each crate one unit on one thread | the other cores sit idle; the default splits each crate across cores |
| no `strip` | `strip` deletes the function names from the exe | profilers (ETW, dbghelp, the onelog Profiler) then guess names from the nearest export (`core::fmt::num::impl$36::fmt`, `_xgetbv`), so a profile of the running program is unreadable |

When fat LTO + `codegen-units = 1` + `strip` ARE right: a program
built once and handed to others (a release download, a shipped mod),
where a few percent of speed or size matters more than build time.
Measure what they buy at runtime first; never on the build that is
rebuilt all day.

**CI does every build**: follow the `rig` skill's "Builds and CI" rules
(no local builds, tests or lints; push and read CI; a change is done
when its CI run is green). The table below is what CI and `rig install`
run, not something to run by hand.

**How to do each.** There is one `[profile.release]` in Cargo.toml,
the fast one above. The slow build for handing out is the same
profile with the three settings switched on for one command through
Cargo's own `CARGO_PROFILE_RELEASE_*` overrides, so no second profile
is kept.

| Build | When | Command |
|---|---|---|
| Fast build | every day, everything we run (`rig build`, `rig swap`, `rig restart`) | `rig build` (or `rig lock -- cargo build --release`) |
| Release build for handing out | once, for a program given to others | `CARGO_PROFILE_RELEASE_LTO=fat CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1 CARGO_PROFILE_RELEASE_STRIP=symbols rig lock -- cargo build --release --target-dir target/ship` |

`--target-dir target/ship` keeps the handing-out build apart: changed
profile settings rebuild every crate, and in `target/` that would throw
away the fast build's work, so the next everyday rebuild would take the
full ~5.5 min again. The handed-out exe is `target/ship/release/`.

Measured on onelog (iced + wgpu + rustls + rusqlite, ~540 crates),
`k3sc cargo-lock build --release`, 2026-10-17:

| Profile | Full build | Rebuild after one file changes |
|---|---|---|
| `lto = "fat"`, `codegen-units = 1`, `strip = "symbols"` | ~5.5 min | not measured |
| `lto = "thin"` | 5m 26s | 3 to 7 min |
| Cargo defaults (above) | 5m 33s | **52 s** |

- Thin LTO is no cure: it still re-links the whole program on every
  rebuild; only no LTO makes the rebuild fast.
- A full build (~5.5 min) still happens once whenever the profile or a
  dependency changes; every profile edit costs that once.
- To see where a build's time goes: `cargo build --release --timings`
  writes `target/cargo-timings/cargo-timing-*.html` with each crate's
  time.

### Dev: optimize for debuggability

```toml
[profile.dev]
panic = "unwind"
```

Keep dev unwinding so a stray panic in a worker leaves a
backtrace instead of aborting the whole binary. Release stays
on `abort` for size/perf. This split caught real bugs in
ueforge that `abort` would have masked.

### Bench: matches release knobs

```toml
[profile.bench]
opt-level = 3
lto = "fat"
codegen-units = 1
panic = "abort"
strip = "symbols"
debug = false
```

Criterion picks this up automatically.

### WASM: runtime > size (usually)

```toml
[profile.release]
opt-level = 3     # NOT "s" / "z" if runtime perf matters
lto = "fat"
codegen-units = 1
panic = "abort"
strip = "symbols"
debug = false

[package.metadata.wasm-pack.profile.release]
wasm-opt = false  # if rustc emits features the bundled wasm-opt can't validate
```

Hush traded ~700 KB at `opt-level=z` for ~1.0-1.5 MB at
`opt-level=3` to win in-browser hot-path speed. Bundle loads
once per tab session; hot paths run thousands of times. Make
this trade explicitly, with evidence.

## Error handling

- Binary crates: `anyhow::Result` for app-level errors.
- Library crates: custom error enum with `thiserror` at the
  public boundary; `anyhow` is fine internally.
- `?` propagation over explicit `match` unless you need to
  transform the error.
- **Never `.unwrap()` in production paths.** Use `.expect("<why
  this can't fail>")` if truly impossible (and the message is
  documentation). Better: restructure to `let-else` or `?`.
  abixio's "unwrap plague" close (commit `29ec3df`) found 530
  of 533 unwraps were test-only: the one production unwrap
  became `let-else`.
- Prefer **`let-else`** over `match` / `if let` for the
  "extract or bail" pattern:
  ```rust
  let Some(x) = thing.get() else {
      return Err(MyError::Missing);
  };
  ```
- `io::Result<T>` (alias for `Result<T, std::io::Error>`) at
  any I/O boundary, not `Result<T, String>`. Real error types
  preserve the kind and chain.

## Code organization patterns

### Static registries of Drop-having types (the two-static pattern)

When you want `static REGISTRY: Registry = Registry::new(&[Def::new(...)])`
and `Def` contains state with non-trivial `Drop` (mutex,
atomic-with-cache, owned heap), const-eval rejects the
temporary array literal: `E0493: destructor of [Def; N] cannot
be evaluated at compile-time`.

**Don't reach for the hoisted-array workaround**
(`static DEFS: [Def; N] = [...]; static REGISTRY = Registry::new(&DEFS);`)
-- that's clunky.

**Do** declare each Def as its own named `static` and store
`&[&'static Def]` in the registry. References are `Copy` +
`Drop`-free, so the slice literal const-evaluates fine:

```rust
static MATERIALS_DEF: StackDef = StackDef::new("materials", ...);
static CRAFTING_DEF:  StackDef = StackDef::new("crafting",  ...);

pub static STACKS: StackRegistry =
    StackRegistry::new(&[&MATERIALS_DEF, &CRAFTING_DEF]);
```

Bonus: each Def is a named symbol: better for debug,
introspection, and direct ref access from other modules.

For Drop-free Defs (`&'static str`s, primitives, fn pointers),
`&[Def]` (slice of values) works without the indirection: pick
based on whether the Def has Drop-having state.

### Def -> Registry -> Instance -> Controller (k8s-style)

For any subsystem with "schema + storage + runtime instance +
behavior" shape (skills, hooks, ops, building types, debug
selectors, shutdown handlers, etc.), layer it as four roles:

- **Def** (CRD): the schema. Static, immutable, no runtime state.
  Named `<Subject>Def`. **Always Def-suffixed: no exceptions.**
- **Registry** (etcd): the collection. `<Subject>Registry`
  holding `entries: &'static [<Subject>Def]` (or `&[&'static
  <Subject>Def]` for Drop-having Defs). Lookup is
  `registry.def(key) -> Option<&'static <Subject>Def>`.
- **Instance** (CR): one runtime object derived from a Def.
- **Controller**: function/system that reads Def + writes
  Instance. Re-derives at every reconcile: never caches Def
  fields in Instance.

Naming contract is strict. See ueforge's `architecture.md` for
the full compliance scorecard. Adopt the pattern wherever a
subsystem has more than one "kind" of a thing.

### Closure-populated runtime registries

Some registries can't be `static` const literals because their
entries are runtime closures (PE hooks holding handler
closures; debug ops with `Box<dyn Fn(...)>` handlers). Shape:

- One singleton: `pub static FOO_REGISTRY: FooRegistry = FooRegistry::new();`
- Init function: `pub fn register_builtins() { FOO_REGISTRY.register(...); }`
- Called once at worker init.

Same surface as compile-time registries (`def(key)`,
`shutdown_all`, etc.); just imperative population. ueforge's
`HOOK_REGISTRY`, `OP_REGISTRY`, `SELECTOR_REGISTRY`,
`SHUTDOWN_REGISTRY` all follow this shape.

## Testing

- Unit tests in `#[cfg(test)] mod tests` at the bottom of each
  file. Test names describe the scenario:
  `fn empty_input_returns_none()`.
- Integration tests in `tests/`. Each `.rs` is a separate test
  binary: structure for parallel compilation.
- `assert_eq!` over `assert!(a == b)` for better error messages.
- **`--test-threads=1` when tests share global state** (a
  process-singleton resource, a running HTTP server, a static
  Mutex). Document the requirement in the test file's header
  comment.
- **Skip cleanly when external prereqs are missing.** A test
  that needs a running game / server / database should early-
  return with `eprintln!("skipping: $VAR unset")` when the env
  isn't there, so `cargo test` stays green for CI / smoke
  checks. grounded2-rpg's `BBP_DEBUG_PORT` pattern.
- **Scenario DSL for HTTP-driven integration tests.** When you
  have an integration test surface (an HTTP debug endpoint, a
  CLI), build a thin Pester-style DSL that expresses
  "do this, expect this state change" as a chain. ueforge's
  `client::scenario`: migration from imperative tests cut
  ~340 LoC and added 9 assertions.
- **Diff helpers for snapshot comparison.** When tests assert
  "X changed and nothing else did", a `client::diff` helper
  beats per-field asserts. ueforge ships this; abixio's
  benchmark baseline-compare uses it too.
- **`cargo test` stops at the first failing target, so name the
  targets that actually ran.** Targets run in order (lib unit tests,
  then each `tests/*.rs`, then bins), and a red `--lib` means the
  integration and binary targets never executed at all. Run the
  target you mean explicitly (`--lib`, `--test <name>`,
  `--bin <name>`) and state which targets ran and which did not.
  "Tests pass" with no target names has already covered a suite that
  never executed once for a whole evening.
- **Diagnose a slow suite by measurement, not theory.** One
  single-threaded run with per-test timing names the guilty tests;
  guessing which test is slow costs more than measuring it. Suspect
  first the tests that build or link a second artifact, spawn a
  process, or wait on a shared lock. A suite the author will not sit
  through gets skipped, which is how a green gate stops meaning
  anything.
- **Criterion benches in `benches/`** with `harness = false`:
  ```toml
  [[bench]]
  name = "compute_suggestions"
  harness = false
  ```
  Criterion's HTML reports + outlier filtering are worth it.
  Compare to a saved baseline JSON across changes.

## Cargo hygiene

- `cargo clippy: -D warnings` in CI. Fix; don't suppress.
  Hush + chromium-extensions land this gate. Annotation
  comments (`#[allow(...)]`) need a reason or a follow-up
  ticket.
- `cargo fmt`. No custom `rustfmt.toml` unless necessary.
- `Cargo.lock` committed for binaries; not for libraries.
- Features: **additive only.** No feature that REMOVES
  functionality (that's a different crate / shape). Default
  feature set is what `cargo build` users get; document the
  trade.
- `--release` for every binary that runs, benchmarks and perf
  testing; debug for tests (see Build profiles).

## Crate preferences (updated)

| Need | Preferred crate |
|---|---|
| Serialization | `serde` + `serde_json`; `simd-json` (~30% faster) only when a hot path benchmarks as the bottleneck |
| CLI | `clap` with derive |
| HTTP client (async) | `reqwest` |
| HTTP client (blocking) | `ureq` |
| HTTP server (low-ceremony) | `tiny_http` |
| HTTP server (production) | `hyper` + tower / `s3s` for S3-flavored protocol |
| Async runtime | `tokio` (multi-thread): only if actually needed |
| Logging / tracing | `tracing` over `log` |
| Mutex | `parking_lot::Mutex` |
| Read-mostly state | `arc_swap::ArcSwap` |
| Concurrent map | `dashmap::DashMap` |
| Small-string-key hashing | `foldhash` |
| Bounded byte buffers | `bytes::Bytes` / `BytesMut` |
| Raft consensus | `openraft` |
| Memory mapping | `memmap2` |
| WASM bindings | `wasm-bindgen` + `web-sys` + `js-sys` + `serde-wasm-bindgen` |
| WASM UI | `leptos` (csr feature for browser) |
| Criterion bench | `criterion` with `harness = false` |
| `#[non_exhaustive]` consideration | Only on types crossing API boundaries. NOT on types every consumer constructs as a struct literal in the same workspace (you update atomically). |
| Once-init | `std::sync::OnceLock` (stdlib); skip `lazy_static` / `once_cell` |
| Error types | `thiserror` (library boundary) + `anyhow` (binary) |

## Windows specifics

- `std::path::PathBuf`, not string concat.
- `std::fs::canonicalize` returns `\\?\` prefix: handle or
  avoid in user-facing paths.
- `.lines()` handles `\n` and `\r\n` uniformly.
- Strip UTF-8 BOM before parsing if you accept user-edited
  files.
- Loopback TCP connect is ~0.2 ms on Windows vs ~0.03 ms on
  Linux: factor into benchmark methodology.
- Use `127.0.0.1`, never `localhost` (Windows DNS adds ~200 ms).
- `TCP_NODELAY` must be set explicitly.
- hyper needs `writev(true)` + `max_buf_size(4 MB)` for
  optimal throughput.

## TLS gotcha

When your dep tree pulls both `aws-lc-rs` and `ring`, rustls
0.23 refuses to auto-pick. Top of `main()`:

```rust
tokio_rustls::rustls::crypto::ring::default_provider()
    .install_default()
    .expect("install rustls ring crypto provider");
```

abixio's pattern. Same fix in any rustls 0.23+ binary with both
providers in the tree.

## Patterns to avoid

- `Rc` / `Arc` as first resort: restructure ownership first.
- Channels when a `Mutex` is simpler.
- Premature `unsafe`: prove the safe alternative insufficient.
- `.clone()` to silence borrow errors: scope the borrow instead.
- `.unwrap()` in production paths.
- Adding error handling for scenarios that can't happen
  (global instruction rule). Validate at system boundaries; trust
  internal code + framework guarantees.
- `#[non_exhaustive]` on workspace-internal types every
  consumer constructs as a struct literal: you update
  atomically.
- Single-letter / cryptic variable names (one-letter loop
  indices are OK).
- Comments that explain WHAT (the well-named identifier already
  does). Comments only for WHY: hidden invariants,
  workarounds, surprising behavior.

## Hardening doctrine (from kovarex reviews)

These landed across multiple projects. Apply by default:

- `parking_lot::Mutex` everywhere.
- Dev `panic=unwind`, release `panic=abort`.
- Hot paths use `try_*` + soft fallback; no allocs on miss.
- Persisted state carries a `schema_version` field for
  forward-compat; mutation only via the tracker / store API,
  not by external mutation.
- Atomic file saves: temp + fsync + rename. Validate the
  destination path before writing.
- Worker threads return a handle with stop flag + panic
  counter + last_panic + named thread. No orphaned threads.
  ueforge's `PollerHandle` pattern.
- Bound recursive walks; detect cycles.
- Dispatch handlers **outside** the registry mutex so a panic
  / SEH inside a handler doesn't poison the lock.
- Every `unsafe { ... }` carries a `// SAFETY:` line.
- Every Rust -> foreign boundary `catch_unwind`s.

## Canonical references

When uncertain, these are authoritative:

- **Rust API Guidelines** (rust-lang.github.io/api-guidelines).
  Naming, error types, predictability, flexibility.
- **The Rustonomicon** for unsafe + FFI questions.
- **rust-lang/rust** issue tracker: search for the exact behavior
  before assuming.
- **clippy** lint catalog. Every warning has a reason; don't
  `#[allow]` without a one-line comment explaining why.
- **docs.rs** for crate API; cargo docs (`cargo doc --open`) for
  the local view.
- **godbolt.org** to see what the compiler does with a snippet.

## Trait design

- **One trait per coherent concept.** `Read`, `Write`, `Iterator`
  are split because consumers usually want one, not both.
- **Default methods** are how you grow a trait without breaking
  implementors. Keep the required surface tiny; default the rest.
- **Object-safe vs. not.** A trait is object-safe if its methods
  take `&self` or `&mut self` and have no generic parameters or
  `Self` returns (with exceptions). If you want `dyn Trait`, design
  for object safety from the start.
- **Marker traits** (`Send`, `Sync`, `Copy`, etc.). Never add a
  marker trait of your own. Use `PhantomData` to express affinity.
- **Sealed traits** (`pub trait X: sealed::Sealed`) when the trait
  is part of your public API but you don't want downstream impls.
  Lets you extend it later without breaking changes.
- **Don't lean on inherited methods** from `Deref`. They look like
  methods on your type but are actually on `Target`. Confusing for
  readers and breaks autocomplete predictability.

## Generics vs dyn

| | `impl Trait` / generics | `dyn Trait` |
|--|--|--|
| Dispatch | static (monomorphized) | dynamic (vtable) |
| Code size | grows per type instantiation | constant |
| Inlining | yes | no |
| Hot path | yes | no. One indirect call per use |
| Stored in struct field | need a type param | `Box<dyn Trait>` works directly |
| Heterogeneous collection | no | yes (`Vec<Box<dyn Trait>>`) |

- **Default to generics** for hot paths and library APIs.
- **Reach for `dyn Trait`** when you genuinely need heterogeneity or
  want to constrain compile time / binary size.
- **`Box<dyn Trait>`** for owned, `&dyn Trait` for borrowed. Both
  pay the one indirection.
- **GAT-heavy traits** (lending iterators, async trait methods)
  can't be made `dyn` easily; reach for `async-trait` macro or
  enum dispatch.
- **Enum dispatch** beats `dyn` when the set of impls is closed.
  Add `EnumDispatch` macro or just write the enum + match by hand.

## Lifetime hygiene

- **Most lifetimes can be elided.** Don't add `'a` to a signature
  unless the compiler asks. Elision is the readable form.
- **Named lifetimes only when you have a relationship** between
  inputs and outputs that elision can't express.
- **`'static` is a constraint, not a feature.** Lots of types need
  `'static` because they're stored in threads or async tasks. Plan
  for it from the start; retrofitting is painful.
- **Self-referential structs** (a field borrowing from another)
  require Pin or interior unsafety. `ouroboros` / `self_cell`
  crates exist for this; usually a redesign is cheaper.
- **`'_` placeholder** in `impl<'_>` is fine and reads better than
  inventing `'a` for a single use.
- **Higher-ranked trait bounds** (`for<'a> Fn(&'a T) -> &'a U`) when
  a closure must work for any lifetime. Rare outside library code.

## std performance characteristics

Know what each std type costs. Pick deliberately.

| Type | Lookup | Insert | Memory | Notes |
|------|--------|--------|--------|-------|
| `Vec<T>` | O(1) by index, O(n) search | O(1) amortized push | tight | default sequence |
| `VecDeque<T>` | O(1) by index | O(1) push front/back | tight | FIFO queue |
| `HashMap<K, V>` | O(1) avg | O(1) amortized | ~2-3x payload | uses SipHash by default; switch to `ahash` / `foldhash` for speed |
| `BTreeMap<K, V>` | O(log n) | O(log n) | tight, sorted | range queries, ordered iteration |
| `HashSet<T>` | O(1) avg | O(1) | same as HashMap | |
| `IndexMap<K, V>` (`indexmap` crate) | O(1) | O(1) | + Vec for order | preserves insertion order |
| `SmallVec<T, N>` (smallvec crate) | O(1) | O(1) | inline if `<= N` | avoids heap for small sequences |

- **HashMap's default hasher (SipHash) is slow.** For internal use
  where DoS isn't a concern (game data, build tooling), swap in
  `ahash`, `foldhash`, or `rustc-hash`. 2-5x faster for typical
  workloads.
- **`Vec::with_capacity(n)`** when you know the size. Avoids
  reallocation.
- **`Vec::extend`** beats a `push` loop on slices (vectorized memcpy).
- **`String::from_utf8_unchecked`** is unsafe but the bound check
  is rarely worth the cost in hot paths; benchmark.
- **`std::mem::swap` / `take` / `replace`** to avoid clones when
  you need to move out of `&mut`.
- **`Vec<u8>` over `String`** when you don't need UTF-8 validation.
- **`Arc<T>` vs `Rc<T>`:** `Arc` uses atomic refcount; ~2x slower
  to clone. Single-threaded code should use `Rc` (or just `&T`).
- **`Cow<'a, T>`** to avoid clones when most calls borrow. Pays
  off when read-heavy.
- **`Box<[T]>` over `Vec<T>`** for immutable sequences; saves 8
  bytes (no capacity) and signals intent.

## Iterator performance

- **Iterator chains compile to tight loops** when LLVM can see all
  the closures. Adding `.collect::<Vec<_>>()` mid-chain breaks
  fusion. Inline the work instead.
- **`iter().copied()`** to convert `&T` to `T` when `T: Copy`.
  Faster and clearer than `.map(|x| *x)`.
- **`.fold(init, f)`** over `for` loops when you're accumulating.
  Compiler often produces better code.
- **`.try_fold`** to short-circuit on error.
- **`Iterator::sum`** / **`product`** / **`min`** / **`max`** are
  faster than rolling your own; SIMD-vectorized for primitives.
- **`rayon::par_iter`** for embarrassingly parallel work over
  large collections. Setup cost is ~1us; not worth it for <1ms of
  serial work.

## Allocation profiling

- **`heaptrack`** (Linux) or **`dhat`** for heap profiling.
- **`#[global_allocator] = Jemalloc`** (jemalloc-sys) when the
  default system allocator is slow on Windows / for many small
  allocations.
- **`mimalloc`** is competitive with jemalloc and easier to drop in.
- **In hot paths, count allocations.** Use `dhat-rs` to see exact
  call counts per stack. Often the answer is "preallocate once and
  reuse."

## Building, checking, installing & running (`rig`)

**`rig` (`C:\Users\Abix\bin\rig.exe`, repo [`abix-/rig`](https://github.com/abix-/rig)) is the single canonical build/check/install/run CLI across all repos.**
When a repo has a `rig.toml`, use `rig` instead of inventing `cargo build`, PowerShell copy scripts, or `build.py` invocations:

- `rig check` and `rig build` compile on this PC: use them only when the operator asks. `rig install`, `swap`, `restart`, `run` and `dist` download the version CI built for the checked-out commit; `--local` compiles instead.
- `rig check [target]`: runs declared gates (`clippy -D warnings`, tests, `android-ndk`, `dylint`, `wasm32`) under `.cargo-build.lock` + Win32 Job Object stall watchdog.
- `rig build [target]`: builds via Cargo JSON artifact resolution (or `mod` + `dotnet` shim, `wasm-pack`, `android-ndk`, `go`, `dylint`) with logs in `logs/rig-build.log`.
- `rig install [target]`: gets CI's build, enforces Windows lock policy (`stop` exact-path, `refuse` exit `3`, `self-swap`, or `--hot` `.gen<N+1>.dll`), copies sidecars/PDBs, updates Start Menu `.lnk` and UE4SS `mods.txt`.
- `rig restart [target]`: gets CI's build, verifies `verify_marker`, gracefully closes host/app (`WM_CLOSE`, then force kill fallback), cold-installs (wiping stale `.gen*`/`main-new.dll`), launches (exe or `steam://rungameid/<id>`), and waits for `health_url` (`GET` or `POST` JSON ping).
- `rig swap [target]`: live hot-swap without stopping the host (`.gen<N+1>.dll`, UE4SS `main-new.dll`, or atomic `self-swap`).
- `rig stop [target]`: gracefully closes the running target or host game process(es).
- `rig run [target]` / `rig test [target]` / `rig dist [target]` / `rig release [target]` / `rig uninstall [target]` / `rig task <name> [args]`: detached launch + HTTP `health_url` wait, live `nextest` without stopping the running app, zip or standalone-dir dist packaging, tag + GitHub release, clean mod removal, and named repo tasks (`--reinstall-loader` refreshes UE4SS/MelonLoader).
- `rig lock -- <cmd>`: drop-in replacement for `k3sc cargo-lock` using the same `.cargo-build.lock`.
- `rig status` / `rig doctor [--all]`: checks toolchain availability, validates every `rig.toml`, and flags stale or missing binaries in `C:\Users\Abix\bin`.
- Cross-repo invocation: `rig -p <project> <verb>` or `rig -C <dir> <verb>`; pass `--dry-run` or `--json` for machine-readable output (exit codes: `0` ok, `1` fail, `2` usage, `3` locked/`refuse`, `124` stall).
- CI compiles, checks and tests every push. Never run `cargo` locally, not even one test or a check (see the rig skill, Builds and CI).

## When in doubt

- Read the `code` skill for universal cross-language rules
  (terse functions, no over-engineering, no comments-as-what).
- Read the `try-harder` skill for response calibration.
- Concrete examples of every pattern above live in
  [`abix-/Grounded2Mods`](https://github.com/abix-/Grounded2Mods) (ueforge crate), [`abix-/abixio`](https://github.com/abix-/abixio), or
  [`abix-/chromium-extensions`](https://github.com/abix-/chromium-extensions) (hush crate). Grep for the
  pattern name.
