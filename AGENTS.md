# Client Audit Tracker

## Token-efficient codebase work

- Use project-local `.tools/bin/rtk` for supported commands such as `rtk ls` and `rtk git status`. Batch related reads and keep output focused. Use `rtk proxy <command>` when filtered output is incomplete or unusable.
- When `graphify-out/graph.json` exists, start codebase questions with `.tools/bin/graphify query "<question>"`. Use `explain` for a symbol and `path` for a relationship, then read the relevant source lines.
- Refresh the graph after source changes with `.tools/bin/graphify update .`. The nested Designs checkout is a separate project and is excluded.

## Client and process deletion rules

- Deletion controls are visible only to the Owner, and every destructive handler must check the Owner role again when saving.
- Require a reason and confirmation before deleting a client or process entry. Record the actor, timestamp, client name, entry ID when relevant, and reason in Admin Actions.
- Deleting a client also removes its process entries; preserve its name on existing admin events before removing it. Deleting a process entry removes its edit history and clears a client closure only when that closure points to the deleted entry.
- Keep source exploration focused with RTK, query Graphify before reading code, and refresh Graphify after code changes.

## Workflow and approval rules

- A client may have only one process entry per stage. Active accounts with write access can work in their granted stages.
- New stages must be entered in order. The prior stage must be marked Completed and approved once by either Owner or Editor before the next stage can be added.
- Owners can grant or revoke In progress and Completed per account under Users & Roles. The defaults are both statuses for Owner and Editor, In progress for Approver and Contributor, and read only for Viewer. A newly set or moved status must be permitted. A date or comment edit that leaves stage and status unchanged keeps its existing approval.
- Marking Completed and approving it are separate permissions. Accounts with Completed access can mark a stage complete. Only an Owner or Editor with Completed access can approve it, and a single approval is enough. Only Owner may set Closed at stage 5. Reopen and move requires In progress access.
- Only Owner and Editor may move an existing action to any stage without approval, including a stage that already has an entry. The prior entry at that stage is archived with its full history, so each client still has only one active entry per stage. Other active roles can only add the next stage after its predecessor is Completed and approved by either Owner or Editor. A client stays fixed during edits.
- The Users & Roles admin view is Owner-only. The Owner can assign Owner, Editor, Approver, Contributor, or Viewer access and revoke or restore account access; changes must leave at least one active Owner.
- Viewer can browse Clients and Process Log, including action details, and can see Summary when granted. Demo Viewer has Summary access by default. Hide CSV export and mutation controls, and reject Viewer saves in the shared change handler after reloading the current account data.
- Owners can grant or restrict client creation per Editor, Approver, or Contributor account in Manage access. Default to the prior behavior for existing accounts. Viewer stays read only and active Owners always retain client creation. Check the permission when opening and saving the Add client form.
- The Owner can grant or restrict stage access for Editor, Approver, and Contributor in Users & Roles. Active accounts with write access must retain at least one allowed stage; inactive accounts have no effective stage access. Owner accounts always have access to every stage. Enforce stage access when adding, editing, moving, completing, approving, and reporting on process entries. Migrate older browser records with the existing role defaults (Editor all stages, Approver stages 1–3, Contributor stages 1–2).
- Admin Actions are Owner-only. The Owner can permanently delete an Admin Actions row after entering a reason; validate the Owner role again in the deletion handler.

## Process Log and history

- Show one Process Log row per client, representing that client's latest recorded activity. Keep older stages and activity in the client-level history timeline.
- Only Owner and Editor can open Process History. Include stage entries, stage changes, before/after edits, comments, approvals, timestamps, and administrative events. Keep Owner-only process-entry deletion available from history.
- Keep Process Log filters and CSV export aligned with the latest-per-client rows.

## Annual cycles and work plans

- Keep clients, work plans, process entries, closure, and administrative events scoped to the selected work year. Account permissions and client ID allocation span years. Deleting or editing a client within one year must leave other years intact.
- The Owner starts a work year. Copy only client identity and ownership from the closest earlier year. Start without work notes, start dates, deadlines, stage durations, actions, approvals, locks, or closure.
- Only an active Owner can delete the selected year from Admin Actions. Require the year and a reason, keep the deletion record outside the cycles, and switch to the latest remaining year or leave the year picker empty.
- Stage timeframes are sequential calendar days starting on the planned work start date. Show a deadline reminder in the tracker for open clients starting two calendar days before their deadline.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.

@RTK.md
