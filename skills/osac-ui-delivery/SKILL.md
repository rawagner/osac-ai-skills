---
name: osac-ui-delivery
description: >-
  Plan and sync OSAC UI Jira Tasks from a completed Bootstrap Epic and its PRD, design, UX
  handoff, and codebase; guide per-task implementation with unit tests and PR screenshots. Use
  when OSAC backend work is ready and UI work needs to be decomposed.
metadata:
  version: "0.2.0"
---

# OSAC UI Delivery

Use this skill from the OSAC checkout when the upstream Bootstrap Epic already has its PRD, design,
and UX decision and the goal is to create implementable UI Tasks under a dedicated UI Epic separate
from the Bootstrap Epic. Use the existing `ui-design`
workflow when a separate UI design document still needs to be authored and published. The user's
action selects one phase:

- `ingest <bootstrap-epic-key>` — gather source documents and readiness; follow
  [ingest](references/ingest.md).
- `plan <bootstrap-epic-key>` — map sources and current UI into user-visible behavior; follow
  [plan](references/plan.md).
- `decompose <bootstrap-epic-key>` — turn the approved plan into vertical Jira Tasks; follow
  [decompose](references/decompose.md).
- `sync <bootstrap-epic-key>` — preview and, after explicit approval, sync Tasks; follow
  [sync](references/sync.md).
- `implement <ui-task-key>` — implement one synced Task through the installed UI implementation
  workflow, with OSAC's test and screenshot rules; follow [implement](references/implement.md).

If a Jira key is provided without an action, default to `ingest` for a Bootstrap Epic and
`implement` for a `[UI]` Task. Keep artifacts under
`.artifacts/osac-ui-delivery/{bootstrap-epic-key}/`. Stop after each phase and let the user choose
the next one. Jira is read-only except during `sync`, which always requires a dry-run preview and
the user's explicit approval.
