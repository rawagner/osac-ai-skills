# Decompose the UI Plan into Jira Tasks

Read `01-context.md` and the user-reviewed `02-ui-plan.md` under
`.artifacts/osac-ui-delivery/{bootstrap-epic-key}/`. If either is missing, readiness is blocked, or
the plan has unresolved decisions that change scope, stop and request resolution first.

Create a right-sized, ordered set of Jira Task proposals in
`.artifacts/osac-ui-delivery/{bootstrap-epic-key}/03-ui-tasks.md`. Do not write to Jira in this
phase.

## Task contract

Each proposed Jira issue is a Task with a `[UI]` summary prefix. Give it a stable local ID (`ui-01`,
`ui-02`, …) and include:

- **User outcome:** who can do what and why it helps.
- **Visible UI surface:** route/page/component the user can reach or interact with.
- **Description:** enough scope and implementation context to make the task executable, with links
  to the source PRD, design, UX/Golden Patterns, and relevant API contract.
- **Acceptance criteria:** observable behaviors, including success and relevant
  empty/loading/error/permission states. Avoid criteria that assert only internal functions, hooks,
  files, or state shape.
- **How to try:** manual steps to reach the change and the visible result expected. Name safe test
  data or prerequisites when needed.
- **Unit-test intent:** the user-visible behavior and contract the implementer must cover with unit
  tests. QE owns end-to-end coverage; do not create e2e requirements or e2e Tasks here.
- **Dependencies and order:** only real prerequisites, with Jira keys where known.

A Task must deliver a meaningful, testable UI slice. Include supporting hooks, API clients, types,
state, and unit tests in the same Task as their UI consumer. Do not create standalone Tasks for
hooks, helpers, functions, state slices, or API wiring that leave no usable UI surface. Do not
create backend Tasks in this UI workflow; report backend gaps as blockers for the owning team.

Prefer independently reviewable Tasks that can each produce a working UI state. Do not split solely
by technical layer, and do not bundle unrelated screens just to reduce the issue count. Preserve the
source requirements; identify any requirement not covered by a Task rather than silently dropping
it.

## Quality gate and handoff

Before presenting the file, verify:

- Every Task has a user-visible outcome, behavioral acceptance criteria, a `How to try` path, and
  unit-test intent.
- No Task consists only of a hook/function/API client without a UI consumer.
- Every applicable source requirement maps to one or more Tasks, and no Task introduces unsupported
  scope.
- Tasks use current backend contracts and PatternFly/OSAC code patterns.
- Dependencies and sequencing are consistent.

Present the proposed Tasks and coverage gaps to the user. Stop for review; only `sync` may create or
update Jira issues.
