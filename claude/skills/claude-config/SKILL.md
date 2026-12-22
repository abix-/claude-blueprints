---
name: claude-config
description: Managing Claude configuration - skills, docs, plugins, CLAUDE.md, and hooks. Read first when modifying any Claude config.
user-invocable: false
version: "2.7"
---
# Claude Config

## Repo Structure

```
<repo>/
  CLAUDE.md              # rules and @ imports
  skills/                # SKILL.md directories (auto-discovered by plugin)
  docs/                  # reference material (@ imported from CLAUDE.md)
  memory/                # team/project context
  .claude-plugin/        # plugin marketplace config
```

## Sync

`rig sync` (`~\bin\rig.exe`) is the one tool that installs this repository
over the live runtime directories and reports what differs (replacing the retired `sync.ps1`).

```powershell
rig sync check                                   # check everything, both runtimes
rig sync apply                                   # write the repo over the live files
rig sync apply --runtime claude                  # Claude only
rig sync apply --include instructions,skills     # only those kinds
rig sync diff                                    # show line diffs
rig sync resolve                                 # decide each difference by hand
rig sync mcp                                     # audit MCP servers across Claude, Codex, Antigravity
```

Actions: `check` compares and changes nothing, exiting non-zero if
anything differs. `apply` copies the repository over the live files, skipping
identical ones. `resolve` walks each difference, shows the diff, and asks per
file, and it is the only way a hand edit gets promoted back into git.

Every parameter defaults to everything, so `rig sync check` checks all kinds for both
runtimes. `--include` narrows to `skills`, `hooks`, `settings` or `instructions`.

It compares by content, never by timestamp. Timestamps only decide the wording,
`REPO-NEWER` against `LOCAL-NEWER`, once the bytes already differ. Nothing on
disk is ever deleted, and a skill that exists only on disk is reported and left
alone.

### skills/ vs docs/

- `skills/`. Instructions that tell Claude *how to do something*: workflows, standards, troubleshooting steps, actions
- `docs/`. Reference material Claude reads for context: architecture docs, incident findings, migration plans, lookup tables

If it has no workflow or actionable instructions for Claude, it's a doc.

## Skills

### IMPORTANT: skills are public

`~/.claude/skills/` syncs to a **public GitHub repo** (claude-blueprints / dotfiles). Treat every `SKILL.md` as public documentation. **Never** put any of the following in a skill file (body or frontmatter):

- Absolute paths that include the username (`C:\Users\<name>\...`, `/home/<name>/...`).
- Machine-specific install paths (`C:\Games\Steam\steamapps\common\...`, hand-rolled drive letters, hostnames).
- Repo-specific absolute paths on this machine (`C:\code\<project>\...`); use repo-relative paths instead.
- API keys, tokens, credential filenames, secret env-var values, internal URLs.
- Personal info (email, full name, real-life identifiers beyond a public GitHub handle).

Use repo-relative paths (`scripts/deploy.ps1`, `src/...`), env vars (`$env:LOCALAPPDATA`, `$HOME`), or generic placeholders (`<install-root>`, `<game-root>`) when describing locations. Describe structure, let the reader / autodetect resolve absolutes.

Memory files (`~/.claude/projects/<repo>/memory/*.md`) are local-only. Those CAN hold machine paths if needed. Skills cannot.

Before saving a skill, scan the body for `C:\Users\`, `C:\Games\`, `C:\code\`, hostname strings, and email addresses; replace each with a generic equivalent.

### File Structure

Every skill is a directory with `SKILL.md`:

```
skills/
  my-skill/
    SKILL.md             # required -- instructions
    reference.md         # optional -- loaded on demand
    scripts/             # optional -- Claude can execute
```

Never use flat `.md` files in `skills/`. Always `skills/<name>/SKILL.md`.

### Frontmatter

All fields optional. Only `description` is recommended.

```yaml
---
name: skill-name                    # slash command name. defaults to directory name
description: When to use            # Claude uses this to decide when to load
version: "X.Y"                      # increment on every change (major.minor)
argument-hint: "[issue-number]"     # hint shown during autocomplete for expected args
disable-model-invocation: true      # only user can invoke via /name
user-invocable: false               # hidden from / menu, only Claude loads it
allowed-tools: Read, Grep, Glob     # tools allowed without asking permission
model: sonnet                       # model override when skill is active
context: fork                       # run in isolated subagent
agent: Explore                      # subagent type when context: fork
hooks:                              # hooks scoped to this skill's lifecycle
---
```

### Skill Types

| Type | Frontmatter | Who invokes | Examples |
|------|-------------|-------------|----------|
| **Action** | `disable-model-invocation: true` | User only, via `/name` | `/load`, `/deploy` |
| **Reference** | `user-invocable: false` | Claude only, when relevant | `code`, `powershell`, `ansible` |
| **Hybrid** | (defaults) | Both user and Claude | `infra-troubleshooting`, `rtfm`, `learn` |

- **Action**: description hidden from Claude's context. Claude can't trigger it.
- **Reference**: description always in context. Hidden from `/` menu.
- **Hybrid**: description in context and in `/` menu. Default behavior.

### Writing Skills

- Write for Claude, not humans
- Be explicit about scope. When does this skill apply?
- Say it once. Cut repetition.
- Keep SKILL.md under 500 lines. Move reference material to separate files.

| Bloat | Lean |
|-------|------|
| "You should always..." | Just state the rule |
| Headers for 2-3 lines | Skip the header |
| Paragraphs | Bullets |
| Same concept repeated | Say it once |

### Authoring Coding Skills

Coding skills (rust, go, python, csharp, typescript, bash, etc.) exist
so that code pops out near-final on the first try. They must encode
**this user's** preferences, not generic style guides. The web is the
**second** source, never the first.

**Order of operations:**

1. **Mine the user's repos first.** The authoritative source is what
   they actually ship. Read 3-5 real files per language to extract
   the patterns that recur. Look for:
   - Naming conventions (functions, types, modules, files)
   - Project structure (`cmd/`, `internal/`, workspace layout)
   - Error handling style (wrap vs bare return, panic boundaries)
   - Dependency choices (which crates / packages they pick)
   - Performance shortcuts they reach for (preallocation, sync vs
     async, zero-copy paths)
   - Test layout and harnesses
   - Build / release patterns (CI, profiles, features)

   Canonical repos by language:
   - **Rust:** [`abix-/endless`](https://github.com/abix-/endless), [`abix-/abixio`](https://github.com/abix-/abixio), [`abix-/abixio-ui`](https://github.com/abix-/abixio-ui),
     [`abix-/terse`](https://github.com/abix-/terse), [`abix-/Grounded2Mods`](https://github.com/abix-/Grounded2Mods), [`abix-/chromium-extensions`](https://github.com/abix-/chromium-extensions).
   - **Go:** [`abix-/k3sc`](https://github.com/abix-/k3sc).
   - **PowerShell:** [`abix-/powershell-practical`](https://github.com/abix-/powershell-practical), [`abix-/Join-Object`](https://github.com/abix-/Join-Object).
   - **C#:** [`abix-/TimberbornMods`](https://github.com/abix-/TimberbornMods), [`abix-/Schedule1Mods`](https://github.com/abix-/Schedule1Mods).
   - **Python:** [`abix-/TimberbornMods`](https://github.com/abix-/TimberbornMods), [`abix-/endless/scripts`](https://github.com/abix-/endless),
     `claude-blueprints/scripts`.
   - **TypeScript / JS:** [`abix-/chromium-extensions`](https://github.com/abix-/chromium-extensions),
     [`abix-/filter-anything-everywhere`](https://github.com/abix-/filter-anything-everywhere).
   - **Bash:** [`abix-/k3sc`](https://github.com/abix-/k3sc), [`abix-/awx-operator`](https://github.com/abix-/awx-operator), [`abix-/ascender-install`](https://github.com/abix-/ascender-install).
   - **Jinja / Ansible:** [`abix-/awx`](https://github.com/abix-/awx), [`abix-/awx-operator`](https://github.com/abix-/awx-operator).
   - **YAML:** any of the above, especially CI workflows.
   - **AHK:** [`abix-/Ahk-For-accordion-In-Atlas`](https://github.com/abix-/Ahk-For-accordion-In-Atlas).
   - **Lua:** [`abix-/Fluid-Void-Extra`](https://github.com/abix-/Fluid-Void-Extra), [`abix-/CustomizableContainers`](https://github.com/abix-/CustomizableContainers),
     `claude-blueprints/wezterm`.
   - **Assembly / RE:** [`abix-/Grounded2Mods`](https://github.com/abix-/Grounded2Mods) (image-relative offsets,
     UE4SS struct layouts, hook trampolines).

2. **Validate against canonical best-practices.** After the codebase
   pass, cross-check with the language's authoritative guides
   (Effective Go, PEP 8 / Ruff rules, PSScriptAnalyzer, the Rust
   API Guidelines, etc.). Flag where the user's style diverges and
   keep the user's style by default. The guides exist to catch gaps,
   not override taste.

3. **Verify performance claims.** Any perf rule in a skill ("X is
   faster than Y") must be tied to a measurement in the user's
   actual code or benches. If it can't be verified, mark it as
   "convention" not "performance" and move on.

4. **Cite the source.** Where a rule comes from a specific file in
   a user repo, note it inline (`see abixio/src/wal.rs`). This makes
   the skill auditable and lets future maintenance trace decisions
   back to real code.

**Anti-patterns:**

- Writing a coding skill from generic web research without opening
  any of the user's repos. The result drifts from what they actually
  write.
- Citing performance numbers without a bench. Skills are not blog
  posts.
- Recommending a crate / package the user has explicitly avoided.
  Check `Cargo.toml` / `go.mod` / `package.json` before suggesting.

### Versioning

- Increment on every change
- Format: `major.minor` (major = breaking, minor = additions/fixes)
- ALWAYS bump `version` in `.claude-plugin/marketplace.json` when adding or changing skills. NEVER skip this. Plugin cache won't update without it.

### Parameters and Substitutions

Skills accept arguments when invoked: `/fix-issue 123` passes `123` as arguments.

| Variable | What it does |
|----------|-------------|
| `$ARGUMENTS` | All arguments as a single string |
| `$ARGUMENTS[0]` or `$0` | First argument (0-based index) |
| `$ARGUMENTS[1]` or `$1` | Second argument |
| `${CLAUDE_SESSION_ID}` | Current session UUID |

If `$ARGUMENTS` is not in the content, Claude Code appends `ARGUMENTS: <value>` to the end automatically.

```yaml
---
name: fix-issue
description: Fix a GitHub issue
argument-hint: "[issue-number]"
disable-model-invocation: true
---
Fix GitHub issue $ARGUMENTS following our coding standards.
```

Positional example: `/migrate-component SearchBar React Vue`

```yaml
---
name: migrate-component
description: Migrate a component between frameworks
argument-hint: "[component] [from] [to]"
---
Migrate the $0 component from $1 to $2.
```

### Dynamic Context Injection

`` !`command` `` runs a shell command before the skill content is sent to Claude. Output replaces the placeholder.

```yaml
---
name: pr-summary
description: Summarize a pull request
context: fork
agent: Explore
---
PR diff: !`gh pr diff`
PR comments: !`gh pr view --comments`

Summarize this pull request.
```

Commands execute during preprocessing. Claude only sees the output, not the commands.

### Subagent Execution

`context: fork` runs the skill in an isolated subagent. The skill content becomes the subagent's task. No access to conversation history.

- `agent: Explore`. Read-only codebase exploration
- `agent: Plan`. Architecture and design
- `agent: general-purpose`. Full tool access (default if omitted)
- `agent: <custom>`. Any agent defined in `.claude/agents/`

Only use `context: fork` for skills with explicit tasks. Reference-only skills (guidelines, conventions) should run inline.

## CLAUDE.md

### @ Imports

`@` inlines another file. Claude reads the target as if it were pasted in place.

```markdown
@skills/code/SKILL.md
@docs/some-reference-doc.md
@memory/team.md
```

- Relative paths resolve from the file containing the `@`
- `@/c/code/path` uses absolute path
- Skills with `user-invocable: false` or default frontmatter are auto-discovered by description. No `@` import needed
- Docs always need `@` imports (they're not auto-discovered)

### Directives

ALWAYS pair ALWAYS with NEVER. NEVER use one without the other.

Keep lean: one rule per line, no headers for short sections.

## Plugins

Team skills are distributed via plugins. No clone required. Marketplace can be a git URL.

### What plugins load

| Loaded | Not loaded |
|--------|-----------|
| `skills/` | `CLAUDE.md` |
| `commands/` | `memory/` |
| `agents/` | `docs/` |
| `hooks/hooks.json` | |
| `.mcp.json` | |

Plugins do NOT load CLAUDE.md or memory files. Use a `SessionStart` hook to inject that content (see Hooks section below).

### Install

```
/plugin marketplace add <git-url>
/plugin install <plugin-name>
```

### Cache and Versioning

Plugins are **copied** to `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/`. Claude loads from cache, not the live repo.

**Critical**: if the `version` in `marketplace.json` hasn't changed, update is a no-op. **Always bump the version** when changing skills, hooks, or docs.

To force-refresh: `rm -rf ~/.claude/plugins/cache/<plugin>/` then `/plugin marketplace update`.

### Auto-Update

Enable via `/plugin` > Marketplaces > select marketplace > Enable auto-update. Per-user toggle, no way to default it on.

## Memory

Two memory systems:

### Team memory (`memory/` in repo)

Shared team context loaded via `@` imports in CLAUDE.md. Checked into git.

- `memory/team.md`. Team stack, responsibilities, priorities, custom tooling
- Add new files for stable team knowledge that all members need

Only put things here that are:
- Stable across sessions (not in-progress work)
- Relevant to the whole team (not personal preferences)
- Factual (verified, not speculative)

### Personal memory (`~/.claude/projects/<project>/memory/`)

Claude's auto-memory per project. Persists across conversations for one user. Claude manages this automatically. It writes learnings, patterns, and project state here.

- `MEMORY.md` is always loaded into context (keep under 200 lines)
- Create topic files for detailed notes, link from MEMORY.md
- Don't duplicate what's in team memory or CLAUDE.md

## Hooks

| Event | When | Use Case |
|-------|------|----------|
| `SessionStart` | Session begins | Inject context, set env vars |
| `PreToolUse` | Before tool executes | Block/modify tool calls |
| `PostToolUse` | After tool executes | Sanitize output |
| `Stop` | Session ends | Cleanup |

### Hooks belong to one runtime

Claude and Codex read different config trees. A hook written for one runtime
must never fire for the other, and never for a third tool:

- Keep Claude hooks under the Claude tree (`claude/hooks`, `claude/settings.json`)
  and Codex hooks under the Codex tree. `rig sync apply --runtime <name>` installs one
  side; a hook that lands in both trees will fire twice.
- Never wire a runtime's hook proofs into a shared repo script. A restart
  script that ran Codex hook guardrail proofs blocked the game launch for the
  other runtime and had to have the gate deleted.
- A hook enforces only mechanically decidable facts (destructive action
  protection, a required file exists, an exact commit is pushed). Judgment,
  priority, and phase belong in a skill, not a hook.
- Test the hook by running its command directly with a sample JSON payload on
  stdin before trusting it in a session; a broken hook fails on every tool
  call and reads as the model misbehaving.

### Plugin hooks

Plugin hooks live in `hooks/hooks.json` at the plugin root. They ship with the plugin and run when the plugin is enabled. Use `${CLAUDE_PLUGIN_ROOT}` for paths.

### SessionStart context injection

`SessionStart` and `UserPromptSubmit` are the only hooks whose stdout is added as context Claude can see. Use this to inject always-on team rules from the plugin cache. Replaces the need for `@` imports and local clones.

```json
{
  "hooks": {
    "SessionStart": [{
      "matcher": "startup",
      "hooks": [{
        "type": "command",
        "command": "python ${CLAUDE_PLUGIN_ROOT}/scripts/session-start.py"
      }]
    }]
  }
}
```

Script outputs JSON with `additionalContext`:

```python
import json, os
root = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
parts = []
for path in [os.path.join(root, "CLAUDE.md"), os.path.join(root, "memory", "team.md")]:
    try:
        with open(path, encoding="utf-8") as f:
            parts.append(f.read())
    except OSError:
        pass
output = {"hookSpecificOutput": {"hookEventName": "SessionStart", "additionalContext": "\n\n".join(parts)}}
print(json.dumps(output))
```

### Config (settings.json)

```json
"PreToolUse": [{
  "matcher": "Read|Edit|Write",
  "hooks": [{ "type": "command", "command": "powershell.exe -NoProfile -File hook.ps1" }]
}]
```

Matcher: `"Bash"` (single), `"Read|Edit|Write"` (multiple), `""` (all)

### Blocking

Return JSON with `"permissionDecision": "deny"` or exit code 2.

### Input

JSON on stdin with `hook_event_name` and `tool_input`.

## Status Line

Custom bash script that renders session info below the prompt. File: `~/.claude/statusline.sh`

### Windows: DISABLED. Zombie process bug

Measured 2026-03-04, not since: on Windows the statusline spawned `bash.exe` (Git Bash) per update, and they were never killed when the parent exited. 88 zombies in under 2 hours. An inline `jq` command spawned bash.exe too.

Reported on [#18405](https://github.com/anthropics/claude-code/issues/18405), which was closed 2026-04-01 for inactivity, with no fix named (checked 2026-12-22). Before turning the statusline on again, count `bash.exe` processes over an hour.

### Setup

Create `~/.claude/statusline.sh` (must be executable). Claude Code pipes JSON to stdin on every render.

### Available JSON Fields

```
session_id                                      # UUID for current session
transcript_path                                 # path to .jsonl transcript file
cwd                                             # current working directory
model.id                                        # full model ID (us.anthropic.claude-opus-4-6-v1)
model.display_name                              # display name (same as id usually)
workspace.current_dir                           # same as cwd
workspace.project_dir                           # project root (where CLAUDE.md lives)
workspace.added_dirs                            # array of extra dirs added via /add-dir
version                                         # Claude Code version (e.g. 2.1.63)
output_style.name                               # "default" or "streamlined" (/compact toggle)
cost.total_cost_usd                             # session cost in USD
cost.total_duration_ms                          # total wall clock time
cost.total_api_duration_ms                      # time waiting on API only
cost.total_lines_added                          # lines of code added this session
cost.total_lines_removed                        # lines of code removed this session
context_window.total_input_tokens               # cumulative input tokens (all turns)
context_window.total_output_tokens              # cumulative output tokens (all turns)
context_window.context_window_size              # max context window (e.g. 200000)
context_window.used_percentage                  # percent of context used
context_window.remaining_percentage             # percent of context remaining
context_window.current_usage.input_tokens       # input tokens on last API call
context_window.current_usage.output_tokens      # output tokens on last API call
context_window.current_usage.cache_creation_input_tokens  # tokens written to cache (last call)
context_window.current_usage.cache_read_input_tokens      # tokens served from cache (last call, ~90% cheaper)
exceeds_200k_tokens                             # true if context exceeds 200k
```

### Gotchas

- `printf '%b'` interprets backslash escapes. Windows paths get mangled (`\Users` -> bell + `Users`). Escape with `${VAR//\\/\\\\}` before printing.
- `cwd`, `workspace.current_dir`, and `workspace.project_dir` are usually identical. Only differ if you `cd` or `/add-dir`.
- `printf '%b'` does NOT eat `%` signs (unlike `printf` format strings). Single `%` works.

### Example (single-line, compact)

```bash
#!/usr/bin/env bash
input=$(cat)

CWD=$(echo "$input" | jq -r '.cwd // "?"')
CWD="${CWD//\\/\\\\}"
USED_PCT=$(echo "$input" | jq -r '.context_window.used_percentage // 0')
TOTAL_IN=$(echo "$input" | jq -r '.context_window.total_input_tokens // 0')
TOTAL_OUT=$(echo "$input" | jq -r '.context_window.total_output_tokens // 0')
TURN_IN=$(echo "$input" | jq -r '.context_window.current_usage.input_tokens // 0')
TURN_OUT=$(echo "$input" | jq -r '.context_window.current_usage.output_tokens // 0')
CACHE_W=$(echo "$input" | jq -r '.context_window.current_usage.cache_creation_input_tokens // 0')
CACHE_R=$(echo "$input" | jq -r '.context_window.current_usage.cache_read_input_tokens // 0')
TOTAL_COST=$(echo "$input" | jq -r '.cost.total_cost_usd // 0')
TOTAL_DURATION_MS=$(echo "$input" | jq -r '.cost.total_duration_ms // 0')
API_DURATION_MS=$(echo "$input" | jq -r '.cost.total_api_duration_ms // 0')
LINES_ADDED=$(echo "$input" | jq -r '.cost.total_lines_added // 0')
LINES_REMOVED=$(echo "$input" | jq -r '.cost.total_lines_removed // 0')

G='\033[32m'; Y='\033[33m'; R='\033[31m'; C='\033[36m'; D='\033[2m'; N='\033[0m'
if [ "$USED_PCT" -ge 90 ]; then BC="$R"; elif [ "$USED_PCT" -ge 70 ]; then BC="$Y"; else BC="$G"; fi
TM=$((TOTAL_DURATION_MS / 60000)); TS=$(((TOTAL_DURATION_MS % 60000) / 1000))
AM=$((API_DURATION_MS / 60000)); AS=$(((API_DURATION_MS % 60000) / 1000))
COST=$(printf '$%.4f' "$TOTAL_COST")

printf '%b\n' "${C}${CWD}${N} ${BC}${USED_PCT}% Context${N} ${D}|${N} session_in:${TOTAL_IN} session_out:${TOTAL_OUT} ${D}|${N} last_turn_in:${TURN_IN} last_turn_out:${TURN_OUT} cached_new:${CACHE_W} cached_reused:${CACHE_R} ${D}|${N} ${Y}${COST}${N} ${D}${TM}m${TS}s api:${AM}m${AS}s${N} ${G}+${LINES_ADDED}${N}/${R}-${LINES_REMOVED}${N}"
```

Output: `C:\code\test 34% Context | session_in:3344 session_out:18428 | last_turn_in:1 last_turn_out:125 cached_new:382 cached_reused:65746 | $1.9855 13m55s api:5m12s +190/-181`

### Debug

To dump raw JSON and see all available fields, temporarily replace the script:

```bash
#!/usr/bin/env bash
input=$(cat)
echo "$input" | jq '.' 2>/dev/null || echo "$input"
```

## Permissions

Every permission prompt is an interruption the operator pays for. Read-only
commands should never prompt.

- Allowlist patterns live in `permissions.allow` in the project
  `.claude/settings.json` (or the user settings for machine-wide tools).
  Format: `Bash(rg *)`, `Bash(git status)`, `Bash(rig status *)`,
  `mcp__server__tool`.
- Mine the transcripts for what actually prompted (see Session transcripts
  below), then add the read-only ones by frequency. Guessing the list adds
  patterns nobody hits.
- Prefer the approved tool over a shell equivalent: Read, Grep, and Glob do not
  prompt, while `cat`, `rg`, and `Get-ChildItem` may. Reaching for a shell
  one-liner when a dedicated tool exists is what produces most prompts.
- Keep write and destructive commands OUT of the allowlist. The prompt is the
  point there.

## Session transcripts

`~/.claude/projects/<flattened-cwd>/<session-id>.jsonl`, one JSON object per
line, plus a same-named directory holding that session's persisted tool
results. A working directory flattens by replacing every separator and colon
with a dash, so a repo at `<drive>:\code\<repo>` becomes `C--code-<repo>`.

- This is how a crashed or compacted session is recovered, and how past
  decisions are found ("what did we agree on last week").
- Operator messages are `{"type":"user"}` lines whose `message.content` is a
  string, or a list containing a `text` block. Skip lines whose content holds
  `tool_result`, and skip injected text: `<system-reminder>` blocks, skill
  bodies ("Base directory for this skill:"), `<task-notification>`, Stop hook
  feedback, and context-continuation summaries. Filtering those cut a 30-day
  sweep from 2.3M characters to 190K.
- Transcripts are local and may contain anything the operator pasted. Never
  copy them into a public repo, a skill, or an artifact.

## Notes

`permissions.deny` in settings.json works: [#6699](https://github.com/anthropics/claude-code/issues/6699), which said it did not, was closed as completed 2025-09-02 (checked 2026-12-22). The path form matters: in that issue `Read(~/.env)` blocked the home folder's file, `Read(/.env)` the project's, and `Read(/**/.env)` any in the project's subfolders. Test a new rule before relying on it.
