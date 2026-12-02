# Sync UI Tasks to Jira

This is the only phase in this skill that may write Jira issues. Read `01-context.md`, the reviewed
`02-ui-plan.md`, and `03-ui-tasks.md`. If any is missing, or the task quality gate has not passed,
stop.

## Resolve destination and fields

1. Find the dedicated UI implementation Epic under the parent Feature. It must be separate from the
   Bootstrap Epic that supplied the documents. If exactly one suitable UI Epic exists, use it. If
   there are multiple candidates, ask the user to select one. If none exists, propose a separate UI
   Epic and include its creation in the dry-run preview before the Tasks. Do not create the Epic or
   Tasks until the user explicitly approves the exact preview. Never put UI Tasks under the
   Bootstrap Epic.
2. Read the parent Feature's Jira Component. Every issue created by this sync, including a new UI
   Epic and its Tasks, must carry the applicable Component from that Feature. If there is no
   Component, or multiple Components make the mapping unclear, stop and ask. Never invent a
   Component.
3. Read `jira-task-management` for the OSAC Jira CLI rules and shared safe-create helper. Create
   issue type `Task`, not `Story`; use the `[UI]` summary prefix. Include the selected Epic parent,
   Component, stable local ID, acceptance criteria, `How to try`, unit-test intent, dependencies,
   and source URLs in the description.
4. Before creating anything, search Jira under the selected Epic for existing Tasks matching the
   stable ID or summary. Reuse a clear match; if a similar issue exists without the marker and its
   identity is uncertain, show it and ask rather than creating a duplicate.

## Preview and approval

Build a dry-run table with one row per proposed operation. If creating the UI Epic, show its exact
issue type, summary, parent Feature, Component, and description. For each Task, show
the local ID, create/update, Jira key if any, issue type, exact summary, destination UI Epic,
Component, and description/acceptance criteria. Do not make Jira mutations until the user explicitly
approves this exact preview.

Use the Jira CLI safe-create procedure from `jira-task-management`; do not hide stderr, wrap slow
creates in command substitution, or kill and retry a create that appears hung. If approved, create
the UI Epic first, read it back, then create the Tasks under it. After each create, read the issue
back and verify its type, parent, and Component. If the result is uncertain, query Jira before any
retry.

Store successful mappings and content hashes in
`.artifacts/osac-ui-delivery/{bootstrap-epic-key}/sync-manifest.json`, checkpointing each completed
operation. The manifest is a local record, not proof of Jira state; verify Jira before retrying an
uncertain operation.

On later runs, update only the summary and description of Tasks recorded in the manifest and only
after preview plus approval. Never change status, assignee, sprint, Component, or parent. Do not
automatically close Tasks removed from the breakdown; report them for a separate user decision.

Finish with the Jira keys and browse links created or updated, skipped duplicates, any unresolved
issues, and the next action: run `implement <ui-task-key>` separately for each UI Task. Do not start
implementation automatically.
