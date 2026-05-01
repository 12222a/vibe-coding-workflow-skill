# Phase 2: Planning

Use this phase when the project is worth doing and needs execution-ready specs.

The goal is to convert the idea into stable context for AI coding agents.

## Phase Outcomes

Produce some or all of these artifacts:

- `PRD.md`
- `TECH-DESIGN.md`
- `UI-DESIGN.md`
- `PLAN.md`
- `AGENTS.md`

## Planning Principle

The best coding results usually come from this sequence:

1. clarify scope
2. define acceptance criteria
3. define architecture and risks
4. define UI and interaction states
5. split work into tasks
6. execute tasks one by one with validation

## PRD Expectations

The PRD should answer:

- what the product is
- who it is for
- which user scenarios matter most
- which features are in MVP
- which features are explicitly out of scope
- what counts as done

Avoid vague lines like "make it modern" or "support login". Prefer exact behavior, states, and boundaries.

## Technical Design Expectations

The technical design should explain:

- architecture shape
- chosen stack and why
- data model
- API or interface boundaries
- state management
- error handling
- testing strategy
- security and dependency risks

If a major technical choice is uncertain, propose a spike instead of pretending the answer is known.

## UI Design Expectations

The UI design should cover:

- visual direction
- screens and goals
- core components
- normal, loading, empty, error, and success states
- responsive or platform rules
- interaction details
- references or screenshots when available

Do not rely on abstract adjectives alone. AI agents need component-level direction.

## Plan Expectations

The plan should be executable by agents.

Each task should have:

- a clear objective
- limited scope
- dependencies
- whether it is parallel-safe
- acceptance criteria
- verification method

Prefer milestone-driven plans over long wish lists.

## AGENTS Rules Expectations

The project-level agent instructions should include:

- project overview
- stack and commands
- directory layout
- coding constraints
- validation commands
- security rules
- documentation sync rules

Make them project-specific. Generic advice like "write clean code" adds little value.

## Default Planning Flow

1. Distill the idea into MVP scope.
2. Write or refine the PRD.
3. Generate the tech design.
4. Generate the UI design.
5. Build the task plan.
6. Write AGENTS instructions for future execution.

## What Good Planning Looks Like

Good planning produces tasks that are:

- small enough to verify
- explicit about non-goals
- local enough to roll back
- connected to acceptance criteria

## Common Failure Modes

- PRD turns into a feature dump
- plan ignores dependencies
- UI design omits empty and error states
- tech design assumes risky integrations will "just work"
- AGENTS instructions are generic and cannot guide real work
- the user asks for everything and the plan never narrows the MVP

## Exit Criteria

Move to execution when:

- core user flow is defined
- MVP scope is explicit
- risky areas are identified
- at least the first milestone has concrete tasks and validations