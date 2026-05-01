# Vibe Coding Workflow Skill

An agent skill that turns vague product ideas into a documented, testable, AI-assisted delivery workflow.

中文说明见 [README.zh-CN.md](README.zh-CN.md).

This repository packages one skill:

- `vibe-coding-workflow`: a planning-first workflow for building apps, sites, tools, plugins, and small SaaS products with AI coding agents.

## What This Skill Covers

- Turning raw ideas into structured project context
- Running discovery before coding
- Writing PRD, technical design, UI design, and task plans
- Executing one task at a time with validation
- Adding testing, security review, and feedback loops
- Keeping project docs synchronized with implementation

## Repository Structure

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

## Install

With the Skills CLI:

```bash
npx skills add 12222a/vibe-coding-workflow-skill
```

Manual install for local agents:

1. Copy `skills/vibe-coding-workflow` into your agent skills directory.
2. For VS Code Copilot-style local skills, place it under `.agents/skills/`.

## Usage Examples

- "Do not write code yet. Turn this idea into MATERIALS.md, IDEA.md, and RESEARCH.md first."
- "Help me define the MVP, non-goals, and acceptance criteria before we build anything."
- "Based on this idea, generate PRD.md, TECH-DESIGN.md, UI-DESIGN.md, and PLAN.md."
- "I want a plan-first workflow for building this app with Codex or Copilot."
- "Execute only task T3 from PLAN.md, validate it, and update docs if implementation diverges."
- "Review this change against the PRD and technical design, and call out missing tests or risks."

## Example Triggers

- "帮我把这个想法拆成 PRD、技术方案和计划"
- "我想用 Cursor / Copilot / Codex 从 0 到 1 做个 MVP"
- "先别写代码，先把需求、边界和验收标准定下来"
- "帮我建立一套 plan first, code later 的 AI coding workflow"
- "请按任务逐个实现，并把测试和文档同步好"
- "把这个项目整理成 MATERIALS、IDEA、RESEARCH、PRD 和 PLAN"
- "别直接开写，先把 MVP 范围、技术路线和 UI 方案定下来"

## License

MIT
