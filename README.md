# lead-workflow

通用的 **Orca 主代理协调工作流（Coordinator Skill）**，配合 Orca 的 `orchestration` 技能使用。

当你希望**节省主代理用量**、让主代理专注做拆解、派发、决策与汇总，并把实际执行工作（编码、调研、文档、数据整理、合并、验证等）下发给指定的子代理和模型时，显式调用本技能即可。

## 安装

### 方式一：使用 `skills` CLI 一键安装

```bash
npx skills add Yahnlin/lead-workflow
```

### 方式二：手动安装

将 [`skills/lead-workflow/SKILL.md`](skills/lead-workflow/SKILL.md) 复制到本机技能目录：

- 通用路径：`~/.agents/skills/lead-workflow/SKILL.md`

> 前提：本机已安装并启用 Orca 及 `orchestration` 技能。

## 触发方式

本技能配置了 `disable-model-invocation: true`，**仅在用户显式调用时生效**，日常普通对话不会误触发：

- `/lead-workflow ...`
- `@lead-workflow ...`
- `$lead-workflow ...`
- 或明确说明「按 lead-workflow 做」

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
2. **严格遵守资源范围**：只使用用户列出的代理与模型，派发前先换算为 Orca 可用的准确模型 ID，歧义时先问用户不乱猜。
3. **共享前置先落盘，再独立扇出**：强依赖同一份共享基础（大纲、模板、口径、接口骨架）时先落盘再按「1 个独立单元 = 1 个子代理」并行展开，不把无关重活打包进同一个长会话。
4. **用规格边界防发散、压轮数**：
   - 已有独立验证者时，对执行者下**明确禁令**，避免越界重复重型自检；
   - 保留模型默认思考深度，通过**软体量锚点**防止过度工程化或无上限膨胀，不设易诱发凑数返工的硬性机械指标；
   - 合并同目标修改、批量执行多对象检查，压低碎步往返。
5. **独立验证与闭环**：验证规格显式指定现成工具与批处理方式；发现问题发回原实现者修复，主代理不越俎代庖。

## 仓库结构

```text
.
├── README.md
└── skills/
    └── lead-workflow/
        └── SKILL.md
```
