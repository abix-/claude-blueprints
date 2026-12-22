---
name: "debug"
description: "Check Rust compiler errors and runtime logs"
---
Debug the Endless Bevy project:

1. Check for compiler errors: push, then read the CI run of that commit. CI
   compiles; never compile on this PC (see the rig skill, Builds and CI).

2. If CI is green, start the version it built with `rig -p endless run` and
   read the game's log output.

3. Look for:
- Rust compiler errors (fix in source)
- Runtime panics (check stack trace)
- Bevy ERROR/WARN logs (investigate cause)
- Missing assets (check file paths)

Common fixes:
- "Path not found" for assets: Check AssetPlugin file_path config
- Panic in system: Check query filters and component access
- wgpu errors: Check GPU buffer sizes and shader bindings

Summarize what was found and fixed.
