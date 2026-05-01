# Document Templates

Use these as starting points. Trim sections that do not help the current project.

## MATERIALS.md

```markdown
# MATERIALS.md

## Product References
| Name | Source | Type | Borrowable Ideas | Do Not Copy |
|---|---|---|---|---|

## UI References
| Source | Style Keywords | Useful Components | Notes |
|---|---|---|---|

## Technical References
| Source | Topic | Key Takeaway | Risk |
|---|---|---|---|

## User Feedback Sources
| Source | Complaint | Repeated Demand | Product Opportunity |
|---|---|---|---|

## Raw Ideas
-

## Extracted Conclusions
-
```

## IDEA.md

```markdown
# IDEA.md

## One-line Idea

## Background

## Problem

## Target User

## Core Scenario

## Initial Feature List
-

## Personal Motivation

## Initial Concerns
-
```

## RESEARCH.md

```markdown
# RESEARCH.md

## Research Goal

## Similar Products or Projects
| Name | Type | Core Features | Strengths | Weaknesses | Reusable Ideas |
|---|---|---|---|---|---|

## User Feedback Summary

## Technical References
| Source | Technology | Key Conclusion | Link |
|---|---|---|---|

## Differentiation

## Risk Assessment
- Technical risk:
- UX risk:
- Security risk:
- Time risk:

## Final Research Conclusion
Continue / shrink / prototype / stop
```

## PRD.md

```markdown
# PRD.md

## Document Information
- Project Name:
- Version:
- Owner:
- Last Updated:
- Status:

## Product Overview

## Background and Problem

## Target Users
- User type A:
- User type B:

## Usage Scenarios
- Scenario 1:
- Scenario 2:

## Core Features
| Feature | User Value | Priority | Acceptance Criteria |
|---|---|---|---|

## MVP Scope

## Non-goals
-

## User Flow

## UI Requirements

## Technology Recommendations

## Reference Repositories
-

## Non-functional Requirements
- Performance:
- Security:
- Privacy:
- Accessibility:
- Maintainability:

## Acceptance Criteria
-
```

## TECH-DESIGN.md

```markdown
# TECH-DESIGN.md

## Architecture Overview

## Tech Stack
| Layer | Technology | Why | Alternative |
|---|---|---|---|

## Project Structure

## Data Model

## API or Interface Design

## State Management

## Security Design

## Error Handling

## Testing Strategy

## Migration or Compatibility Notes

## Known Risks
-
```

## UI-DESIGN.md

```markdown
# UI-DESIGN.md

## Visual Direction

## Design Principles
-

## Screens
| Screen | Goal | Core Components | Required States |
|---|---|---|---|

## Components
- Buttons:
- Inputs:
- Lists:
- Dialogs:
- Empty states:
- Error states:

## Interaction Details

## Responsive or Platform Rules

## Reference Images or Links
-

## Acceptance Criteria
-
```

## PLAN.md

```markdown
# PLAN.md

## Milestones
| Milestone | Goal | Done Means |
|---|---|---|

## Task Breakdown
| ID | Task | Type | Depends On | Parallel-safe | Acceptance Criteria |
|---|---|---|---|---|---|

## Parallelization Notes

## Verification Commands
- build:
- test:
- lint:
- typecheck:
- e2e or screenshot:

## Rollback Plan
```

## FEEDBACK.md

```markdown
# FEEDBACK.md

## Test Session
- Date:
- Version:
- Tester:
- Device or Browser:

## What Worked
-

## Problems
| Problem | Severity | Repro Steps | Suspected Cause | Suggested Fix |
|---|---|---|---|---|

## UX Friction
-

## New Ideas
-

## Next Iteration Priority
-
```

## AGENTS.md

```markdown
# AGENTS.md

## Project Overview

## Tech Stack
- Language:
- Framework:
- Database or Storage:
- Package Manager:
- Runtime:

## Project Structure
- src/:
- components/:
- docs/:
- tests/:

## Development Commands
- Install:
- Run:
- Build:
- Test:
- Lint:
- Typecheck:

## Coding Rules
- Keep the existing architecture unless the task explicitly changes it.
- Prefer the smallest viable edit.
- Add tests or validation steps for new behavior.
- Never hard-code secrets.
- Do not swallow errors silently.

## Workflow Rules
- Read relevant docs before editing.
- For large tasks, plan before coding.
- Validate each task after implementation.
- Fix root causes rather than masking failures.
- Record assumptions instead of inventing missing details.

## Security Rules
- Validate user input.
- Enforce permissions on the correct side.
- Keep secrets out of source code.
- Call out auth, payment, deletion, or permission changes explicitly.

## Documentation Rules
- Keep PRD, technical design, UI design, plan, and code synchronized.
```