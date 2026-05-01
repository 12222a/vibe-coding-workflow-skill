# Checklists

Use these checklists to decide readiness, constrain scope, and reduce avoidable mistakes.

## Go / No-Go Checklist

Mark each item yes or no.

- Can the product be described in one sentence?
- Is the target user clear?
- Is the core scenario clear?
- Can the MVP be shipped without the full feature set?
- Is there either differentiation or clear learning value?
- Are the major risks known?
- Is there a concrete definition of done?

Decision rule:

- Mostly yes -> continue
- Valuable but too large -> shrink
- Risk dominated by one unknown -> prototype first
- Mostly no -> pause or stop

## Before Coding Checklist

- `IDEA.md` exists or equivalent context is captured
- `RESEARCH.md` exists or equivalent evidence is captured
- `PRD.md` defines MVP and non-goals
- `TECH-DESIGN.md` covers architecture and risk
- `UI-DESIGN.md` covers key states
- `PLAN.md` breaks work into verifiable tasks
- `AGENTS.md` or equivalent rules define commands and constraints

## Before Each Task Checklist

- the task is small enough to finish and validate
- the relevant source artifact is known
- non-goals are explicit
- protected areas are identified
- validation method is known

## After Each Task Checklist

- diff looks scoped to the task
- relevant validation ran
- no obvious unrelated changes were introduced
- risky behavior was reviewed
- affected docs were updated if reality changed

## MVP Validation Checklist

- project builds successfully
- core path works manually
- changed logic has tests or explicit verification notes
- there are no obvious console or runtime errors
- loading, empty, and error states are handled on the critical path

## Security Checklist

- user input is validated
- permissions are checked in the correct place
- no secrets are hard-coded
- logs and errors do not leak private data
- destructive actions have confirmation or clear intent
- risky dependencies are reviewed
- production systems are not modified casually by the agent

## Documentation Sync Checklist

Update these when implementation changes the truth:

- product direction -> `PRD.md`
- architecture or interfaces -> `TECH-DESIGN.md`
- screens, states, or flows -> `UI-DESIGN.md`
- task order or acceptance criteria -> `PLAN.md`
- execution rules -> `AGENTS.md`
- observed issues and priorities -> `FEEDBACK.md`