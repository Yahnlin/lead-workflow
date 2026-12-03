# Orca Runtime Reference

Load this reference when running `lead-workflow` inside **Orca**.

## 1. Orchestration Skill
- Load Orca's `orchestration` skill first and follow its exact commands for spawning workers, sending follow-up messages, and collecting results.

## 2. Resolving Model IDs for Orca
Map user shorthand to exact IDs supported by Orca before dispatching:
- **claude**: Use the full model ID available in the environment (e.g., `claude-sonnet-*`, `claude-opus-*`, `claude-haiku-*`). Supports `--effort`.
- **opencode**: Uses `provider/model` format. Run `opencode models` to inspect locally available models and match the user's request. Does **not** support `--effort`. Specifying a model for `opencode` in Orca also requires an existing worktree and an available model.
- **antigravity (`agy`)**: Use its exact model ID. Supports `--effort`.
- If a name matches zero or multiple candidates, ask the user—do not guess.

## 3. Dispatch Flags & Worktrees
- Pass `--agent`, `--model` (omit if the user only named the agent), and `--effort` (only for agents that support it).
- Workspace isolation:
  - Read-only or non-overlapping edits → `--worktree current`
  - Parallel code edits → `--worktree new-child --name <short-name>` per writer

## 4. Async Waiting & Follow-Ups
- After dispatching workers and finishing any lead-owned work, **end your turn** and wait for Orca to wake you up. Do not poll or inspect worker terminals.
- Use `orchestration`'s `send` command to unblock stalled workers or route verification defects back to the original implementer.

## 5. Verification Tooling
- For web/UI verification, explicitly instruct the verifier to reuse **Orca's embedded browser** (via `orca-cli`) rather than building a standalone browser driver or harness.
