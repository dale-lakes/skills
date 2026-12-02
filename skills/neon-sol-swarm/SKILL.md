---
name: neon-sol-swarm
description: >-
  Plan and review changes with Gemini 4 Neon (High) while dispatching
  implementation to parallel Codex GPT-6.2 Sol Ultrafast workers (medium
  reasoning effort) via T3 Code `create_threads` (or `delegate_task` only when
  exposed). Use when the user invokes neon-sol-swarm / sol-swarm or asks Neon
  to plan, dispatch implementation to GPT-6.2 Sol workers, and review the
  result in T3 Code.
---

# Neon Planner & Reviewer + GPT-6.2 Sol Ultrafast Swarm (T3 Code)

Run the parent thread on **Gemini 4 Neon** (`gemini-4-neon` or
`gemini-pro-orchestrator-neon`, `thought_level: high`) as the **planner and
reviewer**, and dispatch implementation work to parallel **Codex `gpt-6.2-sol`
Ultrafast** workers (`reasoningEffort: "medium"`) using T3 Code's cross-provider
thread orchestration tools (`create_threads`, `t3_thread_wait`,
`t3_thread_read`, and `t3_thread_organize`).

## Non-Negotiable Rules

1. **Never use Antigravity-native subagents for implementation.** Do not call
   `invoke_subagent`, `define_subagent`, `run_workflow`, or `swarm` to spawn
   Antigravity-native workers. All implementation workers must be launched
   through T3 Code targeting `codex` / `gpt-6.2-sol`.
2. **Default to T3 Code `create_threads`.** `create_threads` (with
   `t3_thread_wait`, `t3_thread_read`, and `t3_thread_organize`) is the primary
   T3 Code dispatch path and is broadly available across T3 Code MCP sessions
   (including Antigravity ACP sessions, where larger schemas such as
   `delegate_task` and `t3_thread_launch` may be filtered out or unavailable).
   Only use `delegate_task` if it is explicitly enabled in the current
   session's toolset.
3. **Never silently fall back or downgrade.** Call `orchestrator_capabilities`
   once before the first dispatch:
   - Confirm `providerInstanceId: "codex"` is enabled with model `gpt-6.2-sol`.
   - Confirm `"ultrafast"` is in `gpt-6.2-sol`'s `serviceTier` values.
   - If `codex` or `gpt-6.2-sol` is unavailable, stop and tell the user.
   - If `gpt-6.2-sol` is available without `"ultrafast"` (for example, on a
     plan without Ultrafast access), stop and ask the user whether to proceed
     with `"priority"` (Fast) instead.
4. **Skip fan-out for trivial work.** If the request is a tiny edit (1–5 lines)
   or a read-only question, tell the user and handle it directly unless they
   explicitly want delegation anyway.

## Phase 1: Explore & Plan (Gemini 4 Neon)

1. Inspect the relevant code, tests, and applicable repository rules
   (`AGENTS.md`, `CLAUDE.md`, local skills) yourself.
2. Make all architectural, API, type, and edge-case decisions up front so
   workers do not have to guess.
3. Partition the implementation into discrete, self-contained tasks:
   - Use **strictly disjoint file ownership** across parallel workers in each
     wave: `create_threads` inherits the parent's current project, worktree, and
     branch, so overlapping edits would collide.
   - Order dependent work into sequential waves: finish and review foundational
     schema/type/shared-contract waves before dispatching downstream workers.
   - Never let workers commit, switch branches, create git worktrees, or spawn
     subagents.

## Phase 2: Dispatch Workers (`create_threads` -> Codex `gpt-6.2-sol` Ultrafast)

Launch a wave of up to 20 parallel workers in one `create_threads` call:

- `clientRequestId`: unique wave key to prevent duplicate thread creation on
  retry.
- `threads`: array of worker specs, each containing:
  - `title`: short task title naming the slice
  - `interactionMode`: `"default"`
  - `runtimeMode`: `"full-access"` (or `"inherit"` when the parent thread uses a
    narrower permission mode)
  - `target`:
    ```json
    {
      "providerInstanceId": "codex",
      "driverKind": "codex",
      "model": "gpt-6.2-sol",
      "options": {
        "reasoningEffort": "medium",
        "serviceTier": "ultrafast"
      }
    }
    ```
  - `prompt`: complete, self-contained worker brief

### Writing Each Worker Brief (`prompt`)

Spawned Codex threads receive **no parent conversation history**. Every `prompt`
must be completely self-contained and specify:

- **Goal & exact changes:** concrete files, symbols, interfaces, and behavior
  to implement.
- **File ownership boundary:** exact files this worker owns and may
  create/edit, plus explicit exclusions naming files owned by sibling workers.
- **Repository conventions (include when relevant):**
  - Explicitly reference any applicable root or subdirectory `AGENTS.md` /
    `CLAUDE.md` rules, coding standards, or local skills the worker must read
    and follow (worker threads do not inherit parent conversation context
    automatically).
  - Include any required UI, role, migration, or domain-specific verification
    requirements from the target repository.
- **Focused verification:** exact test, typecheck, or lint commands the worker
  must run and report results for.
- **Scope & git constraint:** perform the assigned work directly, spawn no
  subagents, and do not run `git commit`, checkout branches, or create
  worktrees.

### Waiting, Reading & Archiving Workers

- Wait in parallel with `t3_thread_wait` across the wave's returned `threadId`s
  (`untilDelegatedWorkSettled: true`).
  - If any wait times out without returning `next`, re-call `t3_thread_wait` only
    for the still-running thread(s).
  - If `next` instructs you to end your turn, stop calling tools and let T3 Code
    wake you.
  - Never use `sleep`, shell loops, or manual polling commands.
- Read each finished worker's final response with `t3_thread_read`
  (`view: "messages"`, `limit: 5`).
- Archive finished worker threads via `t3_thread_organize`
  (`action: "archive"`) once read so the T3 Code sidebar stays uncluttered.
- Stop an obsolete or stuck running worker with `t3_thread_interrupt`
  (`stop: true`) and archive it.
- *(Optional `delegate_task` note: only if `delegate_task` is explicitly enabled
  in the session's toolset, the same self-contained worker briefs may be sent
  via `delegate_task` with `mode: "async"`, `isolation: "shared"`, ending the
  turn for wakeup, and `task_cancel` to stop.)*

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
     do not spawn a worker thread for trivial fixes.
   - For substantive defects or missing requirements, launch a **fresh** fix
     worker thread via `create_threads` (or `t3_thread_send` with
     `freshContext: true` only when continuing inside an existing clean thread)
     carrying the exact findings, file paths, and acceptance criteria.
   - Re-inspect the diff and re-run affected verification after fixes before
     reporting done.
