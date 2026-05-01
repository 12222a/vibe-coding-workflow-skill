# Phase 3: Execution, Testing, and Iteration

Use this phase when the plan exists and work is moving into implementation.

The goal is to execute a small task, validate it, capture feedback, and keep the project context accurate.

## Execution Loop

For each task:

1. trace the task back to the source artifact
2. inspect only the relevant code and docs
3. state a brief implementation plan
4. modify the minimum required files
5. run the narrowest meaningful validation
6. summarize what changed, how it was checked, and remaining risk
7. update docs if the implementation changed the truth

## Preferred Validation Order

Use the cheapest check that can falsify the work:

1. focused test for the changed behavior
2. narrow build, lint, or typecheck for the touched slice
3. screenshot or visual verification for UI changes
4. manual QA for the core path
5. broader regression checks only when needed

## MVP Build Order

Unless the repo requires another order, prefer:

1. project starts cleanly
2. core data model or state flow works
3. one or two critical screens work
4. core interaction path works end to end
5. empty and error states are handled
6. validation covers the critical path

Avoid early over-investment in polish, advanced settings, or wide feature coverage.

## Feedback Loop

Once the MVP works, do not immediately widen scope.

Run at least three passes:

1. developer pass for obvious defects
2. normal-user pass for confusion and friction
3. picky-user pass for trust and polish problems

Capture findings in `FEEDBACK.md`.

## Security Review Expectations

Always review risky areas before considering the work complete.

Minimum questions:

- is user input validated on the correct side of the boundary?
- are permissions checked server-side where relevant?
- are secrets or tokens hard-coded?
- do errors leak private or internal details?
- are destructive actions confirmed and traceable?
- are third-party dependencies introducing avoidable risk?

High-risk modules should be explicitly called out:

- authentication
- payments
- file uploads
- data deletion
- roles and permissions
- external webhooks

## Iteration Order

Fix work in this order:

1. blocking defects
2. high-frequency UX friction
3. trust and reliability issues
4. visual polish
5. new features

Any new feature should re-enter the planning flow instead of being silently appended to implementation.

## Documentation Sync Rules

Update docs when these things change:

- product direction changed -> `PRD.md`
- task order changed -> `PLAN.md`
- architecture changed -> `TECH-DESIGN.md`
- UI structure changed -> `UI-DESIGN.md`
- workflow rules changed -> `AGENTS.md`
- test findings changed priorities -> `FEEDBACK.md`

## Common Failure Modes

- implementing multiple milestones in one step
- merging user feedback into code without updating docs
- treating build success as proof of usability
- skipping empty and error states
- trusting AI-generated code in risky areas without review
- leaving PLAN and AGENTS stale after real implementation decisions