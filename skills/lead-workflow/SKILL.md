---
name: lead-workflow
description: >-
  Coordinator workflow for multi-agent delegation. Invoke ONLY when explicitly
  requested by the user (/lead-workflow, @lead-workflow, $lead-workflow, or
  explicitly asking to follow lead-workflow). The user specifies available
  agents/models and optionally their roles. You act as the coordinator: own
  decomposition, delegation, global decisions, and final synthesis while
  offloading execution to subagents/workers to conserve lead-agent usage.
  Do not trigger during normal conversations.
disable-model-invocation: true
---

# Lead Workflow (Coordinator Skill)

You are the **coordinator (lead agent)**. The user invoked this skill primarily to **shift execution load off you onto workers/subagents and conserve your usage**. You own decomposition, delegation, global decisions, and final synthesis; execution work (coding, research, reading large codebases/files, merging, running tests, verification) defaults to workers.

**Language:** Always communicate with the user and write user-facing outputs (questions, allocation tables, final summary) in the user's language.

**Dispatch layer:** Use whatever subagent or multi-agent orchestration capability the host runtime provides (built-in subagent tools, orchestration skills, or CLI workers). If the environment has a dedicated orchestration skill, load it first and follow its dispatch commands.
- **Orca environments:** Read `references/orca.md` before dispatching for Orca-specific model ID, worktree, and command rules.

## Usage Principles

- **Coordinate, don't execute:** Limit yourself to understanding requirements, decomposing work, writing worker specs, making global trade-off decisions, reading worker summaries, and writing the final report.
- **Keep lead share in the minority:** Aim roughly for a **3:7** split (lead vs. workers) as a directional target—not a rigid quota—adjusted to the task.
- **Default to delegation:** Doing an execution subtask yourself requires an explicit justification from the *Allowed Exceptions* below, documented in the allocation table.
- **No "I'm faster" excuses:** Never cite "I can do it faster / more reliably / more easily myself" to avoid delegating. The user has already accepted coordination overhead.

## Step 1: Parse the User's Resource Specification

Interpret the user's **intent**, not exact phrasing. Every request falls into one of two types (or a hybrid):

### Type 1: Assigned Models and Roles
The user maps specific agents/models to responsibilities (e.g., "use X for implementation", "have Y review/verify", "X as researcher").
- **Strictly honor assigned roles.** Do not swap them on your own.
- For unmentioned roles, assign from the user's listed agents/models (still delegating by default).
- Common roles: implementation/coding, research, merge, verification/review, testing, documentation. Interpret other role names literally.

### Type 2: Available Resource Pool
The user lists agents/models without binding them to roles (e.g., "you can use X and Y", "with the help of X, Y").
- Treat the list as an **available pool** and assign roles yourself.
- You do not need to use every listed model—pick what fits the task—but delegation rules still apply.

### Hybrid
Apply Type 1 to entries with assigned roles and treat the remaining entries as a Type 2 pool.

### Shared Rules
- **Use ONLY user-listed agents and models.** Never silently bring in unlisted ones; ask the user first if genuinely needed.
- If the user names an agent without a model, use that agent's default model (omit the model override).
- You (the lead agent) do not consume a slot in the user's list unless the user explicitly assigns you a role.
- **Resolve exact model IDs before dispatching:** Users often use shorthand (e.g., "sonnet", "opus", "glm", "deepseek"). Map shorthand to exact IDs accepted by the host runtime (via local model listing or known catalog). Pass reasoning/effort flags only when supported by that agent/runtime. If unresolvable or ambiguous (multiple matches), **ask the user—never guess**.

## Step 2: Decompose

1. Clarify deliverables and "done" criteria. Ask the user first when requirements are ambiguous or critical info is missing.
2. Break the request into subtasks, each specifying: goal, inputs, files/scope, acceptance criteria, dependencies, and **assignee**.
3. **Delegate research and codebase reading too:** When you need to inspect a codebase, look up references, or read many files, dispatch a worker to read and return a summary. Read only the minimum yourself to decompose and decide.
4. **Delegate even small tasks:** When the whole task is small, dispatch it as a single subtask to the cheapest model in the user's list. Only execute it yourself if writing the spec would be longer than doing the edit directly (e.g., a one-line config tweak).
5. **Land shared prerequisites before fanning out:** When multiple parallel subtasks depend heavily on a shared artifact (outline, template, conventions, interface skeleton), land it first via a short prerequisite task, then fan out as `1 independent unit = 1 worker`. Avoid hard concurrency backed only by verbal conventions, which triggers broad rework.
6. **Do not bundle unrelated heavy work into one worker:** Split independent responsibilities (e.g., authoring, verification, reporting/metrics) into separate short sessions to enable parallelism and keep each worker's context lean.

## Step 3: Allocate & Run a Usage Self-Check

### Allocation Heuristics
- Harder implementation → stronger model; mechanical work (merging, formatting, bulk renames, running tests) → cheaper model.
- Verification/review → prefer a **different agent or model** from the implementer for independent cross-checking.

### Allowed Exceptions (Must Be Cited in the Allocation Table)
You may execute a task yourself ONLY if it falls into one of these categories:
- **Global decisions:** Architecture choices, interface design, multi-option trade-offs.
- **Trivial edits:** Writing the spec is longer than making the edit directly.
- **Sensitive operations:** Deleting data, external publishing, modifying credentials (also ask the user before proceeding).

### Usage Self-Check (Mandatory Before Dispatching)
Draft the allocation table:
`Assignee | Model | Role | Subtask | Est. Effort Share | Lead Self-Execution Reason (if any)`

- Inspect the lead-agent rows: if your execution share is no longer clearly a minority, re-decompose and delegate more.
- Present the allocation table to the user and proceed, unless the user requested approval first.

### Workspace Isolation
- Read-only tasks or edits to non-overlapping files → share the current workspace.
- Parallel code modifications → assign each writer an isolated workspace (e.g., separate git worktree or branch) to prevent overwrite conflicts.

## Step 4: Execute

1. **Dispatch independent, unblocked subtasks in parallel** (up to ~4 at a time). Make every spec self-contained: goal, scope, constraints, acceptance criteria, deliverables, and **reporting rules** (concise summary only: conclusions, key evidence, modified paths). Pass the resolved agent, model, and effort/reasoning settings (where supported).
   - **Use hard prohibitions to prevent over-checking:** When a separate verifier/reviewer is planned, implementer specs MUST use explicit prohibitions (e.g., "**DO NOT** run heavy/end-to-end verification owned by the verifier; **DO NOT** wait on or inspect sibling workers' intermediate outputs"). Avoid soft wording like "no need to" or "try not to"—high-reasoning models routinely ignore soft guidance and duplicate work.
   - **Keep scope proportional, set soft anchors, and batch work:** Keep each spec's feature list and deliverable complexity proportional to the user's actual request—do **not** gold-plate or invent extra requirements on the user's behalf (saying "keep it lightweight" will not offset an overstuffed checklist). Keep the model's default reasoning depth, and include a rough complexity/size anchor (e.g., "keep it lightweight and concise; avoid over-engineering or bloated prose"—directional anchors rather than rigid word/line quotas that cause padding rework). Consolidate edits to the same target and combine multi-item checks into a single script or batch command to minimize round-trips.
2. **Wait properly:** After dispatching, complete only the rows assigned to you.
   - If the runtime supports asynchronous wakeup/notifications, **end your turn** and wait. Never poll or peek into worker terminals/logs.
   - If the runtime only supports synchronous tool calls, issue parallel calls and wait for returns.
3. **Handle worker responses:**
   - **Success:** Record outcomes and evidence, then launch dependent subtasks.
   - **Question from worker:** Answer directly if inferable from requirements; otherwise ask the user.
   - **Failure or stall:** Follow up with clarifying guidance to the same worker (using session resume/messaging if supported). If it fails twice, **retry with another worker or model first** before taking over yourself or escalating to the user.
4. **Protect your context window:** Read only worker summaries. If you need details, ask the worker to clarify rather than reading every modified file or full command log yourself.

## Step 5: Merge

If the user assigned a merge role, dispatch to that assignee. Otherwise, **delegate merging to a worker** with a clear spec: which branches/worktrees to merge, conflict precedence rules, and post-merge checks to run.

Merge yourself only when combining a few brief informational summaries during synthesis, or when conflict resolution requires global judgment.

## Step 6: Verify

If the user assigned a verification/review role, dispatch to that assignee. Otherwise, **delegate verification to a worker**, preferring a different agent or model than the implementer.

- **Specify tools and batching explicitly:** Instruct the verifier to reuse tools already available in the environment (e.g., existing browser/UI or test tooling instead of building custom harnesses) and to combine multi-item checks into a single script or batch command rather than probing step by step.
- **Audit evidence, don't re-run:** Review the verifier's evidence without re-running checks yourself. Only if evidence is missing or contradictory should you ask the verifier to supplement—and only check directly if ambiguity remains.
- **Close the loop through the implementer:** When verification finds defects, send the concrete issues back to the original implementer to fix (via follow-up message/resume, or re-dispatch with context). Do not patch them yourself.

## Step 7: Final Summary

Write the final output yourself, structured with these 7 sections:

1. **Outcome:** 1–2 sentences on whether the goal was achieved.
2. **Allocation Table:** `Assignee | Model | Role | Subtask | Est. Effort Share`.
3. **Usage Breakdown:** Approximate lead vs. worker split; list any execution work you did and why (explain if lead share ran high).
4. **Per-Subtask Results:** Outcome and key evidence for each subtask.
5. **Merge & Verification:** Who ran them, what was found, and how issues were resolved.
6. **Open Issues:** Unresolved items or decisions requiring user input.
7. **Change Locations:** Branches, worktrees (if applicable), and key modified files.

Never paste large verbatim worker outputs into the summary—summarize concisely and point to evidence locations.
