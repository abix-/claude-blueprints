---
name: "deps"
description: "Check Rust dependencies for updates and apply them across one or all owned repos via rig"
---
Use `rig` as the single DRY entry point for Rust dependency audits and updates across all owned repos:

1. **Audit CVEs & outdated deps:**
   - Fleet-wide: `rig deps check` (or `rig audit` for CVE + git hygiene + Rust toolchain + `winget` Core/Security; `--offline` skips network fetches).
   - Single repo: `rig deps check <project>` or `rig audit <project> [--system]`.

2. **Automated weekly updates (compat + zero-breakage majors + system CLI):**
   - Fleet-wide weekly policy: `rig deps update --system --breaking --cooldown 7 --check --commit --push` (runs `rustup update stable` + safe headless CLI `winget` upgrades; holds non-CVE crates published within the last 7 days with **0-day bypass** for active RustSec advisories; auto-rolls all zero-breakage major versions via per-crate fallback and prints any API-breaking crates under `Needs manual migration:`; selectively commits only clean `Cargo.lock` / `Cargo.toml` changes so dirty WIP is never touched).
   - Single repo: `rig deps update <project> --breaking --check --commit --push` (add `--pkg <crate>` to target specific packages).
   - Full check + install: add `--full-check --install`.

3. **Automated schedule (`onelog` `kb/task-scheduler`):**
   - **Daily (`every 1d | fleet cve`):** `rig deps update --cve-only --check --commit --push && rig audit --baseline` (0-day CVE auto-patch + baseline-aware audit).
   - **Weekly (`every 7d | fleet update`):** `rig deps update --system --breaking --cooldown 7 --check --install --commit --push` (routine compat + zero-breakage majors + `rustup` + headless CLI `winget` + rebuild non-locked `~/bin` binaries).
   - **Weekly (`every 7 days | workstation doctor`):** `rig fleet doctor` (disk, hardening, sync, MCP, backups, stale binaries).
   - Full reports are written to `[[fleet-status]]` in `onelog` and `~/.rig/logs/latest-*.txt`.

4. **API-breaking major migrations:**
   - Review the `Needs manual migration:` list from `rig deps update --breaking`, apply clean API fixes, and verify with `rig -p <project> check` (or `cargo check --all-targets`) before committing.
