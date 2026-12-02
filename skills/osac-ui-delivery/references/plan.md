# Plan the OSAC UI Work

Read `.artifacts/osac-ui-delivery/{bootstrap-epic-key}/01-context.md`. If it is missing or readiness
is not `READY`, stop and return to `ingest`.

Use the linked PRD, design, UX handoff or user-provided Golden Patterns, relevant OSAC UI code,
backend contracts, and PatternFly findings captured in the context. Reopen cited sources when needed
to verify an important behavior. Trace each proposed surface to a source; label assumptions and
unresolved decisions. Use PatternFly MCP for component or pattern details not already captured when
available.

Plan the user journey and the visible screens, routes, interactions, and states the UI needs.
Include loading, empty, error, success, permission, and validation states when required by the
sources. Map each applicable PRD requirement and design constraint to at least one visible UI
outcome. Map data needs to the completed backend API. If a required endpoint or behavior is missing
or contradicts the design, flag it as a blocker; do not invent an endpoint or hide the dependency
inside a UI Task.

Follow current OSAC UI patterns from the source tree and `osac-ui/AGENTS.md`: PatternFly 6, existing
route and API hook conventions, and existing unit-test patterns. Prefer extending established
components over adding abstractions without consumers.

Write `.artifacts/osac-ui-delivery/{bootstrap-epic-key}/02-ui-plan.md` with:

- User journey and personas.
- A requirement-to-screen/interaction map with source links.
- Routes and visible UI states, including how users reach and try them.
- Existing components/patterns to reuse, proposed additions, and relevant API contracts.
- PatternFly decisions with MCP/documentation links.
- Risks, assumptions, backend dependencies, and unresolved questions.

Do not create Jira issues or finalize Jira task descriptions in this phase. Present the plan and
stop for user review before `decompose`.
