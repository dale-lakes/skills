---
name: neon-astra-swarm
description: >-
  Plan and review changes with Gemini 4 Neon (High) while delegating
  implementation to parallel Codex GPT-6.3 Astra Fast workers (medium
  reasoning effort) via T3 Code `delegate_task`. Use when the user invokes
  neon-astra-swarm / astra-swarm or asks Neon to plan, dispatch implementation
  to GPT-6.3 Astra subagents, and review the result in T3 Code.
---

# Neon Planner & Reviewer + GPT-6.3 Astra Fast Swarm (T3 Code)

Run the parent thread on **Gemini 4 Neon** (`gemini-4-neon` or
`gemini-pro-orchestrator-neon`, `thought_level: high`) as the **planner and
reviewer**, and delegate implementation work to parallel **Codex `gpt-6.3-astra`
Fast** workers (`reasoningEffort: "medium"`, `serviceTier: "priority"`) through
T3 Code's `delegate_task` tool.

## Non-Negotiable Rules

1. **Never use Antigravity-native subagents for implementation.** Do not call
   `invoke_subagent`, `define_subagent`, `run_workflow`, or `swarm` to spawn
   Antigravity-native workers. All implementation workers must be launched
   through T3 Code `delegate_task` targeting `codex` / `gpt-6.3-astra`.
2. **Never silently fall back or downgrade.** Call `orchestrator_capabilities`
   once before the first `delegate_task`:
   - Confirm `providerInstanceId: "codex"` is enabled with
     `canRunCrossProviderChildTask: true` and model `gpt-6.3-astra`.
   - Confirm `"priority"` is in `gpt-6.3-astra`'s `serviceTier` values.
   - If `codex` or `gpt-6.3-astra` is unavailable, stop and tell the user.
   - If `gpt-6.3-astra` is available without `"priority"` (for example, on a
     plan without Fast access), stop and ask the user whether to proceed with
     `"default"` instead.
3. **Skip fan-out for trivial work.** If the request is a tiny single-file edit
   (1–5 lines) or a read-only question, tell the user and handle it directly
   unless they explicitly want delegation anyway.

## Phase 1: Explore & Plan (Gemini 4 Neon)

1. Inspect the relevant code, tests, and applicable repository rules
   (`AGENTS.md`, `CLAUDE.md`, local skills) yourself.
2. Make all architectural, API, type, and edge-case decisions up front so
   workers do not have to guess.
3. Partition the implementation into discrete, self-contained tasks:
   - Prefer **strictly disjoint file ownership** across parallel workers so
     they can run in `isolation: "shared"` on the current checkout without edit
     collisions.
   - Use `isolation: "worktree"` only when tasks need separate branches/PRs or
     cannot share a checkout (uncommitted edits in the parent checkout are not
     copied into worktrees). Never create worktrees in shell commands or inside
     a worker's `task` prompt.
   - Order dependent work into sequential waves: finish and review foundational
     schema/type/shared-contract tasks before dispatching downstream workers.

## Phase 2: Dispatch Workers (`delegate_task` -> Codex `gpt-6.3-astra` Fast)

Launch parallel workers with `delegate_task`:

- `mode`: `"async"`
- `role`: `"implementation"` (or `"test"` for dedicated test tasks)
- `isolation`: `"shared"` (default for disjoint-file parallel work on one
  branch) or `"worktree"` (when isolated checkouts/branches are required)
- `title`: short task title naming the slice
- `target`:
  ```json
  {
    "providerInstanceId": "codex",
    "model": "gpt-6.3-astra",
    "options": {
      "reasoningEffort": "medium",
      "serviceTier": "priority"
    }
  }
  ```
- `task`: complete, self-contained worker brief

### Writing Each Worker Brief (`task`)

Delegated children receive **no parent conversation history**. Every `task`
brief must be completely self-contained and specify:

- **Goal & exact changes:** concrete files, symbols, interfaces, and behavior
  to implement.
- **File ownership boundary:** exact files this worker owns and may
  create/edit, plus explicit exclusions naming files owned by sibling workers.
- **Repository conventions (include when relevant):**
  - Explicitly reference any applicable root or subdirectory `AGENTS.md` /
    `CLAUDE.md` rules, coding standards, or local skills the worker must read
    and follow (delegated children do not inherit parent conversation context
    automatically).
  - Include any required UI, role, migration, or domain-specific verification
    requirements from the target repository.
- **Focused verification:** exact test, typecheck, or lint commands the worker
  must run and report results for.
- **Scope & git constraint:** perform the assigned work directly, spawn no
  subagents, and do not run `git commit`, checkout branches, or create
  worktrees unless explicitly assigned an isolated `worktree` slice.

### Waiting on Workers

- After firing the wave's `delegate_task` calls, end your turn so T3 Code wakes
  you as workers complete.
- Never poll with `task_status`, `sleep`, loops, or timers.
- If a running worker becomes obsolete or must be replaced, stop it with
  `task_cancel` (never `t3_thread_interrupt`).

## Phase 3: Review & Integrate (Gemini 4 Neon)

Once all workers in the wave finish, switch to **reviewer** mode:

1. **Inspect the actual diff** (`git status --short`, `git diff`) rather than
   relying on worker summaries alone.
2. **Review against the plan and repository standards:**
   - Correctness, edge cases, cross-file integration, and adherence to planned
     contracts.
   - Applicable `AGENTS.md` / `CLAUDE.md` code review rules (copy,
     permissions/security boundaries, type safety, no stray changes outside
     scope).
3. **Run integrated verification** (tests, typechecks, lint, and any required
   build checks) across the combined changes.
4. **Resolve findings cleanly:**
   - Fix tiny issues (typos, minor imports, 1–5 line tweaks) directly yourself;
     do not spawn a delegate for trivial fixes.
   - For substantive defects or missing requirements, launch a **new**
     `delegate_task` (`gpt-6.3-astra`, `reasoningEffort: "medium"`,
     `serviceTier: "priority"`) with the exact findings, file paths, and
     acceptance criteria. Never use `t3_thread_send` on a finished delegate for
     a new fix cycle.
   - Re-inspect the diff and re-run affected verification after fixes before
     reporting done.
