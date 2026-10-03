# DevMap + Android CLI Agent Guide

Use both tools as the default workflow in this repo:
- DevMap for repository analysis, ownership checks, and impact tracing (with GitPulse Insights for what other worktrees and sessions are editing).
- Android CLI for runtime debugging and device/app workflows.

## Most common commands we use daily

- `android -h`
- `android info`
- `.\scripts\install-debug-preserve.ps1 [-Device <serial>]`
- `android layout [--pretty] [--output=<path>] [--diff]`
- `android screen capture [--output=<path>] [--annotate]`
- `android screen resolve --screenshot=<path> --string="<command #N>"`
- `android sdk list <pattern>`
- `android sdk install <package[@version]>`
- `android docs search "<query>"`
- `android docs fetch kb://...`
- `android skills list [--long]`
- `android -V`
- `devmap status --json`
- `devmap explore <query>`
- `devmap impact <target>`
- `devmap trace <from> <to>`
- `devmap affected <targets...>`

## 1) Quick start

- Verify CLI is available:

  ```bash
  which android
  ```

- Confirm command help (always use this before running a new path):

  ```bash
  android -h
  ```

## 2) Project flow (development)

- Create scaffold:

  ```bash
  android create --name=<app-name> --output=<path> [template]
  ```

  - `android create list` to view templates
  - Add `--dry-run` to validate without writing files
  - Add `--verbose` to show copied files

- Inspect project outputs:

  ```bash
  android describe [--project_dir=<path>]
  ```

- Read docs from terminal:

  ```bash
  android docs search "<query>"
  android docs fetch kb://...
  ```

## 3) Emulator/devices

> Note: `emulator` command has reported Windows issues in Android’s CLI docs. Use your existing emulator tooling if the command is unavailable.

- List/create/start/stop:

  ```bash
  android emulator create [--list-profiles] [--profile=<name>]
  android emulator list
  android emulator start <device-name>
  android emulator stop <serial-number>
  ```

## 4) Build/debug loop on device/emulator

- Install required dependencies:

  ```bash
  android sdk list <pattern>
  android sdk install <package[@version]> [--beta|--canary]
  android sdk update [--beta|--canary] [<package>]
  ```

- Run app APKs (no rebuild step):

  ```bash
  android run --apks=<apk1>,<apk2> [--debug] [--device=<serial>] [--activity=<activity>] [--type=<type>]
  ```

  - Use `--device` when multiple targets are attached.
  - `--type` options: `ACTIVITY`, `WATCH_FACE`, `TILE`, `COMPLICATION`, `DECLARATIVE_WATCH_FACE`.
  - For ChronosFlow phone app debugging, prefer `.\scripts\install-debug-preserve.ps1 [-Device <serial>]`. It builds the debug APK, deploys with `adb install -r`, and launches `.MainActivity` without uninstalling the existing package.

## 5) UI investigation

- Capture and inspect layout:

  ```bash
  android layout [--pretty] [--output=<path>] [--diff]
  ```

- Screenshot + coordinate resolve:

  ```bash
  android screen capture [--output=<path>] [--annotate]
  android screen resolve --screenshot=<path> --string="<command #N>"
  ```

## 6) Agent skills

- Manage installed skills:

  ```bash
  android skills list [--long]
  android skills find <query>
  android skills add [--all] [--agent=<agent>] [--skill=<skill>]
  android skills remove --skill=<skill> [--agent=<agent>]
  ```

## 7) Default agent debug path

When anything fails:

1. `android -h`
2. `android info`
3. `android sdk list`
4. `.\scripts\install-debug-preserve.ps1 [-Device <serial>]`
5. `android layout` and `android screen capture --annotate`

## 8) Daily one-liner sequence

Copy/paste when starting work:

```bash
android -h
android info
android sdk list "platforms|build-tools"
.\scripts\install-debug-preserve.ps1
android layout --pretty --output=./layout.json
android screen capture --annotate --output=./ui.png
```

If a command fails:

```bash
android info
android sdk list <pattern>
```

Then re-run the exact failing step with `-h` first.

## 9) DevMap workflow

Use DevMap for any non-trivial change (MCP tool first; the `devmap` CLI answers the same questions):

1. `devmap_status`: confirm the index is built and fresh — an unbuilt index answers "nothing" to every question.
2. `devmap_impact`: identify blast radius and sibling files; `gitpulse_collision_risk` before touching a file another worktree may hold.
3. `devmap_explore` / `devmap_search`: verify architecture context before touching code.
4. `devmap_trace`: follow how two symbols connect when logs are unclear.
5. Make the minimal fix, re-check with `devmap_impact`, and run what `devmap_affected_tests` names.

## 10) Daily integration pattern

- Start with a DevMap impact pass.
- Apply fix with Android CLI commands.
- Finish with a DevMap verification pass (`devmap_affected_tests`).

<!-- agent-navigation:start -->
## Navigate with DevMap and GitPulse Insights

Ask these two before reading files. They answer different questions, neither substitutes for the other, and neither is `rg`.

**DevMap — where the code is and what it touches.** `devmap_search` to locate, `devmap_explore` for structure, `devmap_neighbors` and `devmap_impact` for callers and blast radius, `devmap_trace` for how two symbols connect, `devmap_affected_tests` for what to run, `devmap_dead_symbols` before deleting, `devmap_clones` before adding a near-copy, `devmap_preview` to ask what an unsaved edit would break. The `devmap` CLI answers the same questions when the MCP tools are not loaded. Pass `repo_path` (the absolute repository path) on every `devmap_*` call and check `repository.root` in the envelope. Read `truncated` and `walk_incomplete` before treating an empty list as "nothing exists" — on an unbuilt or degraded index every question answers "nothing", and `devmap_status` is what distinguishes the two. Generated state is per-worktree and is not copied by Git; if the store is missing, run `devmap build --manifest` from this worktree's root rather than copying a sibling's database.

**GitPulse Insights — who else is in this repository right now.** `gitpulse_insights` first: it names the other worktrees, the running agent sessions, uncommitted work, contended files and index health in one call. Then `gitpulse_collision_risk` before touching a file another worktree may hold, `gitpulse_active_changes` for what is in flight, `gitpulse_change_context` / `gitpulse_provenance` for what changed and why, and `gitpulse_ledger_events` for the recorded history. It is served over MCP only — there is no `gitpulse` CLI. Its facets fail independently: check each `ok`, because a facet that could not scan is not a facet that came back clean.

Navigating the graph perfectly and then editing a file a sibling lane is holding is still a collision, which is why both are named here.

This binds every agent working in this repository, not only the one reading this file. When you delegate — a subagent, a worktree lane, a handoff plan — name DevMap and GitPulse Insights in the prompt with the same precedence, rather than leaving that agent to grep its way in. When either tool cannot answer (truncated, `walk_incomplete`, empty on a built index, or a capability it does not have), record the gap and say so; do not silently fall back to grep and report the result as if the graph had confirmed it.
<!-- agent-navigation:end -->
