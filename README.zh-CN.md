# Vibe Coding Workflow Skill 中文说明

这是一个给 AI Coding Agent 用的工作流 skill，目标不是“直接让 AI 开写”，而是先把模糊想法整理成高质量上下文，再进入实现、验证和迭代。

对应的英文说明见 [README.md](README.md)。

## 这个 Skill 解决什么问题

- 把一个零散想法整理成可执行项目
- 在写代码前先明确用户、场景、边界和验收标准
- 为 AI Coding Agent 提供稳定上下文，而不是一次性丢一个大 prompt
- 把实现过程拆成小任务，并给每个任务配验证方法
- 把测试、安全检查、体验反馈和文档同步放进同一个闭环

## 适合在什么情况下触发

- 你要从 0 到 1 做一个 app、网站、工具、插件、自动化、AI agent 或小型 SaaS
- 你想用 Cursor、Codex、Claude Code、GitHub Copilot、Windsurf、Cline、Roo 等 AI Coding Agent 来协作开发
- 你不想一上来就写代码，而是想先产出 PRD、技术方案、UI 方案和任务计划
- 你已经在开发中，但需要把任务拆小、补测试、做安全检查、记录反馈并持续迭代
- 你想建立一套 plan first, code later 的 AI 开发流程

## 核心原则

把工作压缩成这个顺序：

1. 想法先变成文档。
2. 文档再变成任务。
3. 任务再变成可验证的执行单元。

一句话就是：Plan is everything.

## 仓库结构

```text
skills/
  vibe-coding-workflow/
    SKILL.md
    references/
      phase-1-discovery.md
      phase-2-planning.md
      phase-3-execution.md
      templates.md
      prompts.md
      checklists.md
```

## 安装方式

通过 Skills CLI：

```bash
npx skills add 12222a/vibe-coding-workflow-skill
```

手动安装：

1. 把 `skills/vibe-coding-workflow` 复制到你的 agent skills 目录。
2. 如果你在本地用 VS Code Copilot 风格目录，放到 `.agents/skills/` 下即可。

## 这个 Skill 通常会产出什么

默认会围绕这些文档和执行物工作：

- `MATERIALS.md`
- `IDEA.md`
- `RESEARCH.md`
- `PRD.md`
- `TECH-DESIGN.md`
- `UI-DESIGN.md`
- `PLAN.md`
- `AGENTS.md`
- `FEEDBACK.md`
- 实际代码改动和验证结果

## 使用示例

### 示例 1：先整理想法，不急着开写

```text
我有一个产品想法，先别写代码。
先帮我把资料整理成 MATERIALS.md，再输出 IDEA.md 和 RESEARCH.md。
我要知道这个方向值不值得做，MVP 应该收敛到哪里。
```

### 示例 2：直接进入规划阶段

```text
基于这个想法，帮我生成一套可执行上下文：
PRD.md、TECH-DESIGN.md、UI-DESIGN.md、PLAN.md。
要求明确 MVP、Non-goals、验收标准和验证命令。
```

### 示例 3：让 AI Coding Agent 按计划执行

```text
请只执行 PLAN.md 里的 T3。
先读相关文档和代码，再给出简短实现计划。
只改本任务相关文件，完成后运行验证，并说明剩余风险。
```

### 示例 4：把一个“直接写代码”的请求扳回规划轨道

```text
我要做一个 AI 知识库网站。
但先不要直接搭项目。
先帮我明确目标用户、核心场景、MVP、技术路线和页面结构。
```

### 示例 5：已有项目，想补齐工程化闭环

```text
这个项目已经写了一半。
帮我补一个 plan-first 工作流：
先梳理现状，再补 PRD / TECH-DESIGN / PLAN，之后按任务逐个实现并验证。
```

### 示例 6：基于反馈进入下一轮迭代

```text
根据 FEEDBACK.md 里的问题 P2 做修复。
先复现问题，找根因，只改最小范围代码。
修完后补回归验证，并更新相关文档。
```

## 高命中触发句

如果你想更稳定地让 agent 命中这个 skill，可以直接使用这些表达：

- “先别写代码，先帮我规划”
- “把这个想法整理成 PRD / 技术方案 / UI 方案 / 计划”
- “给我一套 AI coding workflow”
- “帮我从 0 到 1 做 MVP，但先做 scope 和 plan”
- “拆任务，写验收标准，再逐个实现”
- “先做 plan first, code later”
- “帮我补 AGENTS.md、PLAN.md 和验证闭环”

## 推荐使用节奏

1. 先判断项目值不值得做。
2. 再把产品、技术、UI 和任务计划写清楚。
3. 然后按任务逐个实现。
4. 每一步都验证。
5. 最后把体验反馈重新写回文档和计划。

## License

MIT
