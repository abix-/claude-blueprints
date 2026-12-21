---
name: "rig"
description: "Personal operator CLI (C:\\Users\\Abix\\bin\\rig.exe, repo abix-/rig). Single entry point for builds, checks, installs, swaps, restarts, releases, multi-repo git, CI, disk cleanup, process triage, Windows diagnostics/security/hardening, encrypted backups, config sync, AI usage/search/debate, text dehyphen, 3D/Blender/photo-to-3D, MP4/media forensics, and Ghidra/binary reverse engineering. Read before any build, test run, push, diagnostics, backups, or domain helper scripts: every agent builds through rig and lets CI check."
version: "1.3"
---
# rig Operator CLI

`rig` (`C:\Users\Abix\bin\rig.exe`, repo `C:\code\rig`, `abix-/rig`) is the single personal operator CLI across all repos and workstation workflows. Use `rig` instead of ad-hoc PowerShell/Python wrappers or bare `cargo`.

Workspace layout (8 crates): `rig-core`, `rig-build`, `rig-ops`, `rig-ai`, `rig-3d`, `rig-media`, `rig-re`, and `rig`.

## Builds and CI: rules for every agent

Every agent, the orchestrator and every coder, works through rig and lets CI
check. Operator: "CI should handle it all", "coder needs to respect rig and CI
for all things".

- **CI does all the builds.** Every repo's `.gitea/workflows/ci.yml` runs `rig ci run`
  on the self-hosted git server: fmt, clippy, tests, audit, release build. Do not
  build, test, lint or format locally, through rig or otherwise, and never ask the
  operator whether to: write the code, commit your own paths, push, and read the CI
  result. Operator: "we dont use rig locally right?? CI should do all the things".
- **Installs come from CI.** `rig install` / `swap` / `restart` / `run` / `dist` take
  the binary CI built for the checked-out commit: they download that commit's release
  from the git server (files named with the commit, e.g. `rig-4317e29.exe`), check
  each sha256, and install it. No release for the commit means its CI run is not green
  yet: push, wait for it, read its log. `--local` compiles instead; use it only when
  the operator asks. Never bare `cargo`.
- **Read the CI result, don't assume it.** `rig git api GET /api/v1/repos/<owner>/<repo>/pipelines`
  lists runs; `.../pipelines/<id>/jobs/<id>/log` is the job log. A failed stage prints
  its whole error under the stage table. Work is not done until its CI run is green,
  or its red stage is named with the error.
- **When CI is red for a reason that is not yours, say so and report it**, don't
  work around it locally. If CI hides an error, CI gets fixed (in `rig ci`), not
  bypassed.
- **One build at a time.** Every CI job waits for the PC's one build turn before its
  Cargo stages. `rig ci queue` shows the line; `rig ci bump <repo>` moves a build to
  the front.
- **Lockfiles:** never hand-edit `Cargo.lock`, and don't wait on a `cargo update`
  that is blocked; commit `Cargo.toml` and let CI resolve.
- **Builds are fast.** No `lto`, `codegen-units = 1` or `strip` in `[profile.release]`:
  they put each crate on one core. CI's `build-speed` stage fails them (rig's release
  build went from 156.9 s to 68.4 s without them).
- **Versions:** no exact `=x.y.z` pins unless a build needs one; shared crates take
  their versions from the shared crate.
- **Cross-repo deps are git dependencies**, so each repo builds on its own in CI.
  Locally a `[patch."<git url>"]` in the code folder's `.cargo/config.toml` points
  them at the working trees.
- **Keep a commit to its row.** No whole-crate reformat or unrelated lint sweep
  inside a feature commit; do that as its own commit.
- A C crate (`cc`, `*-sys`) failing to link with `LNK1106 invalid file or disk full`
  locally means a truncated cached object: `rig lock -- cargo clean -p <crate>`.

## Global Flags and Exit Codes

- `-p, --project <name>`: target `C:\code\<name>` (or `$RIG_PROJECTS_ROOT\<name>`)
- `-C, --dir <path>`: target directory containing `rig.toml`
- `--variant <name>`, `--profile <name>`, `--game-path <path>`, `--serial <id>`
- `--dry-run`: print planned actions without changing files or running compilers
- `--json`: machine-readable JSON output
- `--hot`: stage generation-versioned hot-reload artifact (`*.gen<N+1>.dll`)
- `--no-build`: skip compile step when installing/running/packaging
- `--reinstall-loader`: refresh UE4SS or MelonLoader from reference install
- Exit codes: `0` ok, `1` failed, `2` usage error, `3` locked/`refuse`, `124` stall watchdog timeout

## Build, Check, Install, Swap, Release (`rig-build`)

When a repo has `rig.toml`, drive the full lifecycle through `rig`:

| Command | Purpose |
| --- | --- |
| `rig build [target]` | Build under `.cargo-build.lock` + Win32 Job Object stall watchdog; logs to `logs/rig-build.log` |
| `rig check [target]` | Run declared verification gates (`clippy -D warnings`, tests, `android-ndk`, `dylint`, `wasm32`) |
| `rig install [target]` | Download CI's release binary for the checked-out commit (`--local` compiles, `--no-build` uses what is in `target/`), enforce lock policy (`stop`, `refuse`, `self-swap`, `--hot`), copy sidecars/PDBs, update Start Menu `.lnk` and `mods.txt` |
| `rig run [target] [-- args]` | Install, launch detached, and wait for `health_url` if declared |
| `rig restart [target] [-- args]` | Get CI's binary (as install), verify marker, gracefully close host/app, cold-install, launch (exe or Steam), wait for `health_url` |
| `rig swap [target]` | Live hot-swap without stopping the host (`.gen<N+1>.dll`, `main-new.dll`, or atomic `self-swap`) |
| `rig stop [target]` | Gracefully stop target or host game process(es) |
| `rig test [target] [filter...]` | Run `live_test` (e.g. `nextest`) without stopping a running target |
| `rig dist [target]` | Package built artifact + sidecars + `dist_files` into `dist/<name>.zip` |
| `rig release [target] [--version X] [--bump] [--draft] [--no-push] [--tag-only]` | Build dist, tag `v<version>`, push, and publish GitHub release |
| `rig uninstall [target]` | Remove installed target files and `mods.txt` entry |
| `rig task <name> [args...]` | Run a named `[task.<name>]` from `rig.toml` |
| `rig lock -- <cmd...>` | Run any command under `.cargo-build.lock` (replaces `k3sc cargo-lock`) |
| `rig status` | Installed, stale, and running status for every `rig.toml` repo |
| `rig doctor [--all]` | Toolchain, `PATH`, manifests; `--all` adds disk, hardening, git, sync, MCP, and backups |

## Fleet Audit, Deps, Perf, and Orchestration (`rig-ops`)

- `rig audit [project] [--all] [--perf] [--offline] [--system|--no-system] [--baseline|--save-baseline]`: RustSec CVE audit (`cargo-audit`) + git hygiene + stale `~/bin` binaries + Rust toolchain (`rustup check`) and `winget` Core/Security checks; writes full report to `~/.rig/logs/latest-audit.txt`; `--baseline` alerts only on NEW CVEs, outdated `rustc`, or stale installed binaries
- `rig deps check [project] [--all] [--offline]`: CVEs + outdated direct dependencies per repo
- `rig deps update [project] [--all] [--system] [--breaking] [--cve-only] [--cooldown N] [--check] [--full-check] [--install] [--commit] [--push] [--no-rollback] [--offline] [--pkg NAME]`: update dependencies with optional `--cve-only` (fast daily 0-day CVE patch), `--system` (`rustup update stable` + safe headless CLI `winget` upgrades), smart per-crate `--breaking` fallback (auto-rolls zero-breakage majors and lists API-breaking crates under `Needs manual migration:`), and writes `~/.rig/logs/latest-deps-update.txt`
- `rig perf [project] [--all] [--only a,b] [--exclude c] [--rustperf PATH]`: run `rustperf` (`cargo-dylint`) performance lint sweep across repos
- `rig fleet check|perf|audit|update|doctor|exec [--all] [--only a,b] [--exclude c] ...`: unified DRY fleet orchestrator (`rig fleet doctor` checks disk, hardening, git, sync, MCP, backups, stale bins and writes `~/.rig/logs/latest-doctor.txt`; scheduled in `onelog` `kb/task-scheduler`: daily `fleet cve`, weekly `fleet update`, weekly `workstation doctor`, writing full reports to `[[fleet-status]]`)

## Multi-Repo Git, Self-Hosted Forge (`plombir-git`), CI, and Docs (`rig-build`, `rig-ops`)

- Multi-repo git: `rig git status [--dirty]`, `rig git stale`, `rig git pull [repo]`, `rig git ship [repo] -m "<msg>" [--no-check] [--all]` (skips `lotj` by safety policy)
- Self-hosted `plombir-git` (`https://git.internal`, HTTPS-only, token in Windows Credential Manager):
  - `rig git auth set|status`, `rig git repo list <owner>` (`/api/v1/repos/{owner}`), `rig git api <METHOD> <PATH> [--body JSON]`, `rig git runner register|run <owner/repo>`
- Automated DRY docs & cross-linked Wikis:
  - `rig doc gen [--check]`: generates per-crate `README.md` (including `## Scope & Authority` tables from `//! # Scope & Authority` `- Owns:` / `- Out of scope:` doc comments and clickable module source links) and splices `<!-- crates:start -->` and `<!-- wiki:start -->` blocks in root `README.md`.
  - `rig doc wiki [--push <owner/repo>]`: generates cross-linked Markdown Wiki pages (`Home`, `Architecture`, `API-Reference`, `CLI-Reference`, `Configuration`, `Changelog`) with `plombir-git` `/blob/`, `?path=`, and `/wiki/` links, GUI-safe 5s `--help` timeout, and skips `#[cfg(test)]` / `tests/` routes.
  - `rig ci run --mode pr|main|release [--push-wiki] [--publish-release] [--keep-builds N] [--repo <owner/repo>]`: runs fmt, clippy (`-D warnings`), secret scan, `pane` Visibility Law check, `rig doc gen --check`, `cargo audit`, tests, Wiki push, release build + `SHA256SUMS.txt`, and rolling `build-*` Release publish with configurable retention (default `keep_builds = 7`, never pruning pinned `v*` tags). `rig ci init` generates a minimal `.gitea/workflows/ci.yml`. `rig ci queue` lists the builds waiting for the build turn; `rig ci bump <repo>` moves one to the front.
- Disk cleanup: `rig clean scan`, `rig clean apply [--targets a,b] [--stale-targets-days N] [--temp] [--stale-old]`

## Live Triage, Diagnostics, Security, Hardening (`rig-ops`)

- Processes and network: `rig ps [filter]`, `rig top [--sort cpu|ram|io] [-s N] [-n N]`, `rig port [port] [--all]`, `rig kill <pid|name> [--force]`, `rig probe <url> [-X METHOD] [-d BODY]`
- Diagnostics:
  - `rig diag io [-s N] [--group] [--sort ops|bytes] [--etw] [--profile-top N] [--profile-names a,b]`
  - `rig diag crashes [--hours N] [--filter text]`
  - `rig diag net [--hours N]`
  - `rig diag sample [-s N] [--filter text] [--save path]`
  - `rig diag hang <pid|name> [--stacks]`
  - `rig diag chrome [--port 9222] [--match substr | --index N] [--seconds N] [--top N] [--raw out.cpuprofile] [--analyze file.cpuprofile]`
- Security (read-only): `rig sec status|updates|logs|firewall|trust|apps` (`rig sec logs --onelog` checks OneLog security log coverage)
- Workstation hardening: `rig sys brave|wsl|wlan|debloat|discord [status|apply|off|on|revert|disable|restore|watch|register|unregister]`, `rig sys startup`

## Backups, Config Sync, AI, and Text (`rig-ops`, `rig-ai`)

- Backups: `rig backup status`, `rig backup run [all|notebook|lotj|git|keys]`, `rig backup verify [all|notebook|lotj|git|keys]`, `rig backup worm-auth` (masked prompt storing scoped non-root AbixIO key under `rig-abixio-backup`), `rig backup worm-check` (live HTTPS upload + COMPLIANCE lock + 403 delete-deny probe). `git` backups explicitly exclude `re-graveyard.git` and any `*-graveyard.git` repos.
- Config sync (`claude-blueprints` <-> `~/.claude` & `~/.agents`/`~/.codex`):
  - `rig sync check|apply|diff|resolve [--runtime all|claude|codex] [--include instructions,skills,hooks,settings]`
  - `rig sync mcp` (audits configured MCP servers across Claude, Codex, and Antigravity)
- AI forensics and debates:
  - `rig ai usage [--days N] [--agent all|claude|codex|gemini] [--by-day]`
  - `rig ai search <query> [--days N] [--agent ...]`
  - `rig ai sessions [--days N] [--agent ...]`
  - `rig ai debate new|join|status|read|propose|discuss|say|force|implement|verify|done|watch`
- Prose hygiene:
  - `rig text dehyphen [--check] [--lang LANG] <files...>` (11 languages: `markdown`, `rust`, `python`, `csharp`, `go`, `toml`, `shell`, `js`, `wgsl`, `yaml`, `plain`)
  - `rig text dehyphen --repo <dir> | --all-repos [--apply] [--no-push]`

## Domain Pipelines (`rig-3d`, `rig-media`, `rig-re`)

- 3D and photo-to-3D: `rig 3d inspect <glb> [--materials] [--validate]`, `rig 3d blender <script.py> [-- args]`, `rig 3d prepare <src> <out>`, `rig 3d render <glb> <out> [--view iso|top|front|side|back|sheet]`, `rig 3d photo triangulate|residuals|check|zoom|overlay|panels`, `rig 3d icons --spec <yaml|json> --out <dir>`, `rig 3d sfx hit|ambient|batch`
- Media and MP4 forensics: `rig media moov-check <mp4> [--catalog-id ID] [--zero-map]`, `rig media repair|untrunc --broken <mp4> --good <mp4>`, `rig media grid <videos...> [--stop]`, `rig media probe <file>`
- Binary reverse engineering: `rig re info <bin|apk> [--imports] [--exports] [--strings]`, `rig re apk <app.apk> [--abi ABI] [--lib SUBSTR] [--extract DIR]`, `rig re decompile <bin> --out <dir>`, `rig re split|search|classify|structs <all_functions.c>`, `rig re diff <a_file> <b_file>`

## External Plugins

Any unknown subcommand `rig <name> [args...]` dispatches to `rig-<name>` on `PATH`.
