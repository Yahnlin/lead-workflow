# lead-workflow

[English](README.md) | [简体中文](README.zh-CN.md)

A platform-agnostic **Multi-Agent Coordinator Skill** for conserving lead-agent usage.

Invoke this skill explicitly whenever you want the lead agent to stay focused on **decomposition, delegation, global decisions, and final synthesis**, while offloading execution work (coding, research, docs, merging, testing, and verification) to the subagents and models you specify.

Works across multi-agent runtimes (Claude Code, Codex, Antigravity, OpenCode, Orca, etc.), with an optional progressive-disclosure adapter for **Orca** (`references/orca.md`).

## Installation

### Option 1: Install with `skills` CLI

```bash
npx skills add Yahnlin/lead-workflow
```

### Option 2: Manual Installation

Copy the [`skills/lead-workflow/`](skills/lead-workflow/) directory into your local skills directory:

- Common path: `~/.agents/skills/lead-workflow/`

> Prerequisite: Your host agent runtime should support spawning subagents/workers (e.g., built-in subagent tools, CLI workers, or Orca's `orchestration` skill).

## Triggering

This skill sets `disable-model-invocation: true`, so it **only activates when explicitly invoked** and will not interfere with normal conversations:

- `/lead-workflow ...`
- `@lead-workflow ...`
- `$lead-workflow ...`
- Or explicitly asking the agent to "follow lead-workflow"

## Examples

### 1. Provide an Available Model Pool (Lead Decides Roles)

```text
/lead-workflow Use deepseek via opencode to complete: ...
```

```text
/lead-workflow You can use claude sonnet and glm via opencode to help me finish ...
```

### 2. Assign Specific Models to Roles (Strict Role Binding)

```text
/lead-workflow Use deepseek for implementation and claude sonnet for verification/review to complete ...
```

## Core Design Principles

1. **Offload Execution to Conserve Lead Usage:** The lead agent handles requirements, decomposition, specs, global decisions, and final synthesis—defaulting execution work to workers (directional target ~3:7, keeping the lead in the clear minority).
2. **Strict Resource Boundaries:** Only use agents and models explicitly listed by the user; resolve exact runtime model IDs before dispatching and ask on ambiguity instead of guessing.
3. **Land Shared Prerequisites Before Fanning Out:** When parallel tasks depend on a shared artifact (outline, template, conventions, interface skeleton), land it first, then fan out as `1 independent unit = 1 worker` without bundling unrelated heavy tasks into one long session.
4. **Prevent Scope Creep and Minimize Round-Trips:**
   - Use **hard prohibitions** in implementer specs when an independent verifier exists, stopping high-reasoning models from duplicating heavy checks.
   - Preserve default reasoning depth while setting **soft scope anchors** to prevent over-engineering—without rigid mechanical quotas that trigger padding rework.
   - Batch edits and multi-item checks into single scripts or commands.
5. **Independent Verification Loop:** Explicitly specify existing tools and batched checks for verification; send discovered defects back to the original implementer instead of having the lead patch them.
6. **Platform-Agnostic Core + Runtime References:** Keep `SKILL.md` portable across agent runtimes, while loading runtime-specific details (such as [`references/orca.md`](skills/lead-workflow/references/orca.md)) only when applicable.

## Repository Structure

```text
.
├── README.md
├── README.zh-CN.md
└── skills/
    └── lead-workflow/
        ├── SKILL.md
        └── references/
            └── orca.md
```
