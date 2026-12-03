# lead-workflow

[English](README.md) | [简体中文](README.zh-CN.md)

通用的**多代理主协调工作流（Coordinator Skill）**，适用于支持子代理/多代理派发的各类 Agent 运行环境（Claude Code、Codex、Antigravity、OpenCode、Orca 等），并内置面向 **Orca** 的按需参考配置（`references/orca.md`）。

当你希望**节省主代理用量**、让主代理专注做拆解、派发、全局决策与最终汇总，并把实际执行工作（编码、调研、文档、数据整理、合并、测试、验证等）下发给指定的子代理和模型时，显式调用本技能即可。

## 安装

### 方式一：使用 `skills` CLI 一键安装

```bash
npx skills add Yahnlin/lead-workflow
```

### 方式二：手动安装

将整个 [`skills/lead-workflow/`](skills/lead-workflow/) 目录复制到本机技能目录：

- 通用路径：`~/.agents/skills/lead-workflow/`

> 前提：宿主 Agent 环境支持子代理或外部 worker 派发（如内置 Subagent 工具、CLI worker，或在 Orca 中启用了 `orchestration` 技能）。

## 触发方式

本技能配置了 `disable-model-invocation: true`，**仅在用户显式调用时生效**，日常普通对话不会误触发：

- `/lead-workflow ...`
- `@lead-workflow ...`
- `$lead-workflow ...`
- 或明确说明「按 lead-workflow 做」

> 注：`SKILL.md` 采用精简英文编写以兼顾跨模型约束稳定性与 Token 效率，但内置了**按用户语言回复**规则——用中文提问时，分工表、澄清问题与最终汇总都会自动使用中文。

## 使用示例

### 1. 提供可用模型池（由主代理自主分工）

```text
/lead-workflow 用 opencode 里的 deepseek-v4.1-flash 完成：……
```

```text
/lead-workflow 可以用 claude sonnet 和 opencode 的 glm，帮我完成……
```

### 2. 指定模型与角色（严格按指定角色分配）

```text
/lead-workflow 用 opencode 的 deepseek 负责实现，用 claude sonnet 负责验证评审，完成……
```

## 核心设计原则

1. **用量优先下发**：主代理只做需求理解、拆分、规格编写、全局决策与最终汇总，执行性工作默认下发（目标大致 3:7，主代理保持少数）。
2. **严格遵守资源范围**：只使用用户列出的代理与模型，派发前先换算为当前运行时可用的准确模型 ID，歧义时先问用户不乱猜。
3. **共享前置先落盘，再独立扇出**：强依赖同一份共享基础（大纲、模板、口径、接口骨架）时先落盘再按「1 个独立单元 = 1 个子代理」并行展开，不把无关重活打包进同一个长会话。
4. **用规格边界防发散、压轮数**：
   - 已有独立验证者时，对执行者下**明确禁令**，避免越界重复重型自检；
   - 保留模型默认思考深度，通过**软体量锚点**防止过度工程化或无上限膨胀，不设易诱发凑数返工的硬性机械指标；
   - 合并同目标修改、批量执行多对象检查，压低碎步往返。
5. **独立验证与闭环**：验证规格显式指定现成工具与批处理方式；发现问题发回原实现者修复，主代理不越俎代庖。
6. **平台无关主规则 + 按需平台适配**：核心流程在 [`SKILL.md`](skills/lead-workflow/SKILL.md) 中保持 100% 运行时无关；仅在对应平台下按需读取适配文档（如 [`references/orca.md`](skills/lead-workflow/references/orca.md)）。

## 仓库结构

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
