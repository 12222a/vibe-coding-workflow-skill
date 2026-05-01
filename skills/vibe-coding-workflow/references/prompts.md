# Reusable Prompts

Use these patterns to bootstrap work. Adapt them to the repo and user context.

## 1. Expand an Idea

```text
I have a product idea: {idea}

Do not write code yet.
Help me expand it into IDEA.md.
Focus on: problem, target user, core scenario, MVP scope, non-goals, and whether it is worth continuing.
Ask clarifying questions only where they materially affect scope.
```

## 2. Organize Materials

```text
I will give you links, screenshots, notes, and technical references.

Do not write code yet.
Organize them into MATERIALS.md.
For each item, capture what is reusable, what should not be copied, and how it affects product direction, scope, or implementation risk.
```

## 3. Deep Research

```text
Research this product direction: {idea}

Create RESEARCH.md.
Focus on similar products, open source projects, user complaints, technical feasibility, differentiation, and a final continue / shrink / prototype / stop recommendation.
```

## 4. Generate a PRD

```text
Using MATERIALS.md, IDEA.md, and RESEARCH.md, generate PRD.md.

Requirements:
- explicit target users and scenarios
- clear MVP scope
- explicit non-goals
- acceptance criteria for each core feature
- concrete behavior instead of abstract adjectives
```

## 5. Generate Technical Design

```text
Using PRD.md, generate TECH-DESIGN.md.

Requirements:
- architecture overview
- stack choices with rationale
- data model and interfaces
- state management
- testing strategy
- security and dependency risks

Do not write implementation code.
```

## 6. Generate UI Design

```text
Using PRD.md and any UI references, generate UI-DESIGN.md.

Requirements:
- visual direction
- key screens
- component inventory
- loading, empty, error, and success states
- responsive or platform rules
- implementation-ready UI acceptance criteria
```

## 7. Generate an Execution Plan

```text
Using PRD.md, TECH-DESIGN.md, and UI-DESIGN.md, create PLAN.md.

Split the work into small tasks with dependencies, parallelization notes, acceptance criteria, and validation commands.
```

## 8. Execute One Task

```text
Execute PLAN.md task {task_id}.

Context:
- PRD section: {section}
- TECH-DESIGN section: {section}
- UI-DESIGN section: {section}

Rules:
1. Read the relevant docs and files first.
2. Briefly state the implementation plan.
3. Change only the files required for this task.
4. Add or update validation for changed behavior.
5. Run the narrowest meaningful verification.
6. Summarize changes, validation, and remaining risk.
```

## 9. Review a Change

```text
Review this change strictly.

Check:
- PRD acceptance criteria coverage
- alignment with TECH-DESIGN
- regressions in existing logic
- missing tests or validation
- security issues
- over-engineering

Return must-fix items first, then lower-priority suggestions.
```

## 10. Fix from Feedback

```text
Fix problem {problem_id} from FEEDBACK.md.

Rules:
1. Reproduce the issue.
2. Identify the root cause.
3. Apply the smallest correct fix.
4. Add a regression check when practical.
5. Update FEEDBACK.md or the plan if priorities changed.
```