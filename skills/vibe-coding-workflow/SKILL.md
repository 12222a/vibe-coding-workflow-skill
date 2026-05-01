---
name: vibe-coding-workflow
description: >-
  Planning-first workflow for AI coding projects. Trigger whenever the user is
  starting a new app, website, tool, plugin, automation, AI agent, workflow,
  or small SaaS; wants to go from idea to MVP or from 0 to 1 with Cursor,
  Claude Code, Codex, GitHub Copilot, Windsurf, Cline, Roo, or similar AI
  coding agents; asks for PRD, MVP scope, technical design, UI design,
  AGENTS.md, task breakdown, acceptance criteria, repo structure, build/test
  workflow, documentation system, feedback loop, or safer Vibe Coding; or says
  things like "先别写代码", "先帮我规划", "把想法整理成文档", "拆任务",
  "做个完整工作流", "写 PRD", "给我一个 AI coding workflow", "从 0 到 1",
  "做 MVP", or "一步一步实现". Prefer triggering even when the user does
  not explicitly mention "workflow" but the real need is scope clarification,
  planning, validation, or disciplined iterative building before or during
  coding.
license: MIT
metadata:
  author: 12222a
  version: "1.0.1"
---

# Vibe Coding Workflow

Use this skill to move a project from fuzzy idea to maintainable implementation.

The core rule is simple: prepare high-quality context before asking an AI coding agent to implement code.

## Core Principle

Compress the work in this order:

1. Ideas into documents.
2. Documents into tasks.
3. Tasks into verifiable execution units.

Do not treat AI coding as "write everything from one giant prompt". Treat it as an engineering loop with scope control, validation, and documentation.

## Default Workflow

1. Discover the current project stage.
2. Create only the next missing artifact set.
3. Narrow the MVP before coding.
4. Execute one task at a time.
5. Validate every task.
6. Feed findings back into docs before the next iteration.

## Stage Router

Pick the nearest stage and load only the relevant reference files.

### Stage 1: Discovery

Use when the user has only an idea, rough notes, screenshots, links, or unclear goals.

Read:

- `references/phase-1-discovery.md`
- `references/templates.md` if you need document skeletons
- `references/checklists.md` for go / no-go decisions

Primary outputs:

- `MATERIALS.md`
- `IDEA.md`
- `RESEARCH.md`

### Stage 2: Planning

Use when the project direction is accepted and the user needs executable specs.

Read:

- `references/phase-2-planning.md`
- `references/templates.md`
- `references/prompts.md` if you need reusable prompt scaffolds

Primary outputs:

- `PRD.md`
- `TECH-DESIGN.md`
- `UI-DESIGN.md`
- `PLAN.md`
- `AGENTS.md`

### Stage 3: Execution and Iteration

Use when the user is already building, testing, fixing, or polishing.

Read:

- `references/phase-3-execution.md`
- `references/checklists.md`
- `references/prompts.md`

Primary outputs:

- code changes
- validation results
- `FEEDBACK.md`
- updated planning and design docs when implementation diverges

## Required Operating Rules

Follow these rules whenever this skill is active.

1. Do not jump to full implementation if scope, boundaries, or acceptance criteria are still ambiguous.
2. If the user wants code immediately, still identify the minimum missing context needed to avoid guessing.
3. Prefer an MVP with explicit non-goals over a large vague plan.
4. Tie execution work back to the nearest source artifact: PRD, TECH-DESIGN, UI-DESIGN, or PLAN.
5. Work on one clear task at a time unless the plan explicitly marks work as parallel-safe.
6. After each task, run the narrowest validation available: test, build, lint, typecheck, screenshot, or manual QA.
7. Treat feedback, bug reports, and UI friction as inputs to planning, not just code edits.
8. Keep docs synchronized with the implemented truth.
9. Flag risky areas early: auth, payments, permissions, file uploads, destructive actions, secrets, and privacy-sensitive data.
10. Prefer small reversible changes over wide speculative rewrites.

## What To Produce In Each Meaningful Response

When the task is substantial, provide these items in the work, even if briefly:

- current stage
- current objective
- next artifact or task
- explicit non-goals for this step
- validation or review method

## Scope Control Rules

- If the idea is still fuzzy, do not write the full PRD first.
- If the plan is still fuzzy, do not ask the coding agent to build the full app.
- If implementation diverges from design, update the design docs.
- If testing is missing, do not call the task complete based only on reading code.
- If the user proposes too much at once, shrink to one core path.

## Standard Artifact Order

Default order unless the repo already has a better structure:

1. `MATERIALS.md`
2. `IDEA.md`
3. `RESEARCH.md`
4. `PRD.md`
5. `TECH-DESIGN.md`
6. `UI-DESIGN.md`
7. `PLAN.md`
8. `AGENTS.md`
9. implementation
10. `FEEDBACK.md`

## Default Project Tree

If the project has no existing convention, prefer this layout:

```text
project-root/
  AGENTS.md
  README.md
  docs/
    MATERIALS.md
    IDEA.md
    RESEARCH.md
    PRD.md
    TECH-DESIGN.md
    UI-DESIGN.md
    PLAN.md
    FEEDBACK.md
  src/
  tests/
```

## Reference Files

- `references/phase-1-discovery.md` - idea shaping, research, and go / no-go
- `references/phase-2-planning.md` - PRD, tech design, UI design, plan, and agent rules
- `references/phase-3-execution.md` - execution loop, testing, security, and iteration
- `references/templates.md` - copy-ready document skeletons
- `references/prompts.md` - reusable prompt patterns
- `references/checklists.md` - readiness, security, and doc-sync checklists

## Final Reminder

Plan is everything.

The job is not merely to generate code. The job is to help the user build the right thing, in the right order, with enough context and verification that the result survives the next iteration.
