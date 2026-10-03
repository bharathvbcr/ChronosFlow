<!-- agent-navigation:start -->
## Navigate with DevMap and GitPulse Insights

Ask these two before reading files. They answer different questions, neither substitutes for the other, and neither is `rg`.

**DevMap — where the code is and what it touches.** `devmap_search` to locate, `devmap_explore` for structure, `devmap_neighbors` and `devmap_impact` for callers and blast radius, `devmap_trace` for how two symbols connect, `devmap_affected_tests` for what to run, `devmap_dead_symbols` before deleting, `devmap_clones` before adding a near-copy, `devmap_preview` to ask what an unsaved edit would break. The `devmap` CLI answers the same questions when the MCP tools are not loaded. Pass `repo_path` (the absolute repository path) on every `devmap_*` call and check `repository.root` in the envelope. Read `truncated` and `walk_incomplete` before treating an empty list as "nothing exists" — on an unbuilt or degraded index every question answers "nothing", and `devmap_status` is what distinguishes the two. Generated state is per-worktree and is not copied by Git; if the store is missing, run `devmap build --manifest` from this worktree's root rather than copying a sibling's database.

**GitPulse Insights — who else is in this repository right now.** `gitpulse_insights` first: it names the other worktrees, the running agent sessions, uncommitted work, contended files and index health in one call. Then `gitpulse_collision_risk` before touching a file another worktree may hold, `gitpulse_active_changes` for what is in flight, `gitpulse_change_context` / `gitpulse_provenance` for what changed and why, and `gitpulse_ledger_events` for the recorded history. It is served over MCP only — there is no `gitpulse` CLI. Its facets fail independently: check each `ok`, because a facet that could not scan is not a facet that came back clean.

Navigating the graph perfectly and then editing a file a sibling lane is holding is still a collision, which is why both are named here.

This binds every agent working in this repository, not only the one reading this file. When you delegate — a subagent, a worktree lane, a handoff plan — name DevMap and GitPulse Insights in the prompt with the same precedence, rather than leaving that agent to grep its way in. When either tool cannot answer (truncated, `walk_incomplete`, empty on a built index, or a capability it does not have), record the gap and say so; do not silently fall back to grep and report the result as if the graph had confirmed it.
<!-- agent-navigation:end -->

## DevCouncil Repo Map

Use `.devcouncil/repo_map.json` as the **primary file index** before grepping or guessing paths. Symbol impact goes through DevMap above (`devmap_impact`, `devmap_explore`, `devmap_affected_tests`).

- Repo map: `.devcouncil/repo_map.json`
- Code graph: `.devcouncil/graph/code_graph.json` (query with `dev graph`; SQLite at `.devcouncil/codeintel/index.sqlite` is canonical if the JSON is missing/stubbed)
- Regenerate after large refactors: `dev map` (or `dev map --if-stale` / `dev map --watch`)

### Always Do (navigation)

1. Open `.devcouncil/repo_map.json` before hunting for files.
2. Use `files` for module ownership and nearby siblings.
3. Use `subsystems` for area-level navigation (`entry_points`, `critical_files`, `role_files`, `neighbors`, `handoff_paths`).
4. Prefer `dev graph query <name>` / `dev graph trace <a> <b>` / `dev graph dead` for callers, paths, and dead-code tiers; `dev graph html` for the visualizer.
5. Prefer `dev graph dead --confidence extracted` + file greps for dead code. Treat `inferred` as unconfirmed. Prefer `unwired_candidates` / `dead_symbol_candidates` over `unreachable_files`. If `entry_roots` are empty or `liveness_unreachable_unreliable` is true, ignore `unreachable_files` and mass inferred dead.
6. Check `unwired_candidates` / `dead_symbol_candidates` before creating new modules — wire what you create into a real caller.
7. If the map and source disagree, trust the source and regenerate the map.

### Important surfaces

1. `app/` — MainActivityTest, AppLockViewModel
2. `benchmark/` — BaselineProfileGenerator, ChronosMacrobenchmark
3. `core/` — AssistNarrative, CaptureIntentClassifier
4. `feature/` — AiReviewSheetTest, CalendarAutoSync
5. `scripts/` — android-studio-mcp, generate_play_store_graphics
6. `wear/` — ChronosComplications, ChronosHabitsComplicationService

Local Claude skills (gitignored): `.claude/skills/devcouncil/SKILL.md` and related DevCouncil skills via `dev skills scaffold`.

## Karpathy Coding Guardrails

Adapted from https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md and merged with the ChronosFlow-specific rules above.

- Think before coding: state assumptions, call out uncertainty, and clarify ambiguous requests before implementation.
- Prefer the simplest working change: avoid speculative features, unused abstractions, and configurability that was not requested.
- Keep changes surgical: touch only files required by the task, match local style, and clean up only unused code introduced by the change.
- Work from verifiable goals: define the expected outcome, pair code changes with focused checks, and keep looping until current evidence proves the result.
- For code edits, run DevMap impact analysis (`devmap_impact`, then `devmap_affected_tests` for what to run) before modifying any function, class, method, or symbol.

## Android Runtime Safety

- Prefer `.\scripts\install-debug-preserve.ps1 [-Device <serial>]` for ChronosFlow phone-app deploy/run checks. It builds the debug APK, installs with `adb install -r`, and launches `.MainActivity` without uninstalling the existing package.
- Use `android run` only when explicitly testing Android CLI behavior itself; verify `pm path com.ChronosFlow.VBCR` before and after so a failed deploy does not masquerade as an app deletion.

## Canonical Documentation References

- Current status and behavior are sourced from:
  - `README.md`
  - `README_MINIMAL.md`
  - `docs/product-contract.md`
- Treat roadmap and planning docs as implementation targets or historical context, not as current completion state.
