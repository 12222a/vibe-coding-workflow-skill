# Vibe Coding Workflow Skill

An agent skill that turns vague product ideas into a documented, testable, AI-assisted delivery workflow.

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

## Example Triggers

- "帮我把这个想法拆成 PRD、技术方案和计划"
- "我想用 Cursor / Copilot / Codex 从 0 到 1 做个 MVP"
- "先别写代码，先把需求、边界和验收标准定下来"
- "帮我建立一套 plan first, code later 的 AI coding workflow"
- "请按任务逐个实现，并把测试和文档同步好"

## License

MIT