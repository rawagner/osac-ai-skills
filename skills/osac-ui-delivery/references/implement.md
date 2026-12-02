# Implement One UI Task

Use this action for one Jira key at a time. The issue must be a Jira `Task` with a `[UI]` summary
and must have a reviewed description with behavioral acceptance criteria and a `How to try` path. If
the type, prefix, parent, or task contract is unclear, ask before coding.

Read the installed `ui-implement` workflow instructions for its normal ingest, plan, revise, code,
validate, publish, and respond steps. Follow them except where this reference gives an OSAC-specific
rule; this reference is authoritative for Jira Task inputs, e2e ownership, and screenshots. In
particular, ignore any generic instruction to plan or write e2e stubs. Read the issue and the source
URLs in its description; do not read this skill's private `.artifacts/osac-ui-delivery/` files from
the UI implement workflow. Jira task descriptions and published documents are the handoff. Follow
the OSAC UI guidance in `osac-ui/AGENTS.md` and any relevant architecture guide. When selecting or
configuring a PatternFly component beyond an established local pattern, consult the PatternFly MCP
with `searchPatternFlyDocs` and `usePatternFlyDocs`; if it is unavailable, disclose the
official-docs fallback.

## OSAC implementation rules

- Implement one Jira Task per branch and PR. Keep the change inside that Task's accepted UI scope.
- Unit tests are required for each changed behavioral contract, using the existing Vitest/React
  Testing Library patterns. Add integration tests only where the changed component interaction or
  API boundary needs them and the repository has an appropriate existing pattern.
- QE owns end-to-end tests. Do not write e2e tests, e2e stubs, or e2e specs as part of UI
  implementation. Preserve existing e2e coverage; do not expand it.
- Capture at least one screenshot of the resulting user-visible UI state for the PR; add more when
  the Task changes distinct surfaces that one image cannot show. A new/empty state is acceptable
  when it accurately represents the implemented behavior. Use safe synthetic/test data and exclude
  credentials or customer data.
- Prefer a local preview, component preview, or existing screenshot mechanism. Do not start or
  mutate a shared cluster to obtain an image. Ask before using a shared environment. Store working
  images under `.artifacts/ui-implement/{task-key}/screenshots/`, not in product source by default.
- The PR must contain a rendered screenshot attachment with useful alt text, plus the Jira Task link
  and the `How to try` steps. Use the repository's supported GitHub image-upload path. If the
  runtime cannot upload or host the image, keep the screenshot file, explain the limitation, and
  pause before claiming the PR includes it; ask the user to attach it or provide an approved upload
  method.
- If code changes after a screenshot is captured, refresh the screenshot before publishing or
  updating the PR.

When the UI implementation workflow reports completion, summarize the Jira key, PR link,
unit/integration checks, screenshot attachment, and that e2e coverage remains with QE.
