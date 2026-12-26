# Working with your assistant

Use this page to plan, track and tidy a project by talking to your assistant. Each task gives you a prompt, the calls to expect and what to check.

The examples use a vault with id `my-project`. Tool parameters are listed in the [tool reference](../reference/tools/index.md).

## Set up your assistant's instructions

Paste this into `CLAUDE.md`, your Claude Desktop project instructions or your Cursor rules.

```markdown
## Project management (Canvas Project Manager MCP)

- Call list_vaults first. Pass `vault` on every call that accepts it.
- Before creating anything, search for it. Titles must be unique within a type:
  creating the same type and title again overwrites the existing file.
- Required on create: milestone and story need `priority`; task needs `goal`;
  document needs `doc_type`; feature needs `user_story`, `tier`, `phase`.
- Give every story a milestone `parent` and every task a story `parent`.
- Statuses, exact spelling:
  milestone, story, task: Not Started, In Progress, Completed, Blocked
  decision: Pending, Decided, Superseded
  document: Draft, Review, Approved, Superseded
  feature: Planned, In Progress, Complete, Deferred
- Put prose in `body`, not in other fields. A `body` update replaces the whole body.
- After adding or changing links, run reconcile_relationships.
- Do not use `atomic: true` in batches, and do not resend a batch.
  If one partly fails, check what exists and send only the missing items.
- `entities` batch `dry_run` does not validate. A clean preview can still fail.
- Run cleanup_completed, set_schema and reconcile_vault as a dry run first,
  show me the result, and wait for my confirmation.
```

The reasons for the title and batch rules are in [known limitations](../help/known-limitations.md).

## Plan a project

```text
In the my-project vault, plan a mobile app beta: one milestone, two stories
and a task for each. Show me the plan before you create anything.
```

Your assistant should call `search_entities` to look for overlapping work, then `entities` with `action: batch`. Inside one batch, `{{client_id}}` refers to an item created earlier in that batch.

```json title="entities"
{
  "vault": "my-project",
  "action": "batch",
  "ops": [
    {"client_id": "ms", "op": "create", "type": "milestone",
     "payload": {"title": "Mobile app beta", "priority": "High"}},
    {"client_id": "login", "op": "create", "type": "story",
     "payload": {"title": "Mobile sign in", "priority": "High", "parent": "{{ms}}"}},
    {"client_id": "push", "op": "create", "type": "story",
     "payload": {"title": "Push notifications", "priority": "Medium", "parent": "{{ms}}", "depends_on": ["{{login}}"]}},
    {"client_id": "t1", "op": "create", "type": "task",
     "payload": {"title": "Build mobile sign in screen", "goal": "Users can sign in on a phone", "parent": "{{login}}"}},
    {"client_id": "t2", "op": "create", "type": "task",
     "payload": {"title": "Register device tokens", "goal": "The server can reach a device", "parent": "{{push}}"}}
  ]
}
```

Then it links both sides:

```json title="reconcile_relationships"
{"vault": "my-project"}
```

Check that `summary.failed` is `0` in the batch result. In Obsidian, run **Project canvas: populate from vault** to see the items.

!!! warning
    Populate can remove `parent` from a task or story when a sibling depends on it. Read [what Populate changes](relationships.md#what-populate-changes) before you run it on a plan with dependencies.

## Record a decision

```text
Record that we chose a hosted auth provider for the auth spec (DOC-001).
Include the context, the reason and the option we rejected.
```

The assistant should check earlier decisions first:

```json title="manage_documents"
{"vault": "my-project", "action": "get_decision_history", "topic": "auth"}
```

Then create the record:

```json title="create_entity"
{
  "vault": "my-project",
  "type": "decision",
  "title": "Use a hosted auth provider",
  "properties": {
    "status": "Decided",
    "context": "Sign in is needed for the beta",
    "decision": "Use a hosted provider",
    "rationale": "Less security code to maintain",
    "alternatives": ["Build our own"],
    "decided_on": "2026-11-02",
    "affects": ["DOC-001"]
  }
}
```

Check the file in `decisions/`, then reconcile so that DOC-001 gets `decided_by`. When a decision replaces an older one, ask for `supersedes` on the new one and status `Superseded` on the old one. The link does not change the status by itself.

## Track progress

```text
Where does my-project stand? Include finished work, and list what is in progress.
```

```json title="get_project_overview"
{"vault": "my-project", "include_completed": true}
```

```json title="search_entities"
{"vault": "my-project", "filters": {"status": ["In Progress"]}, "limit": 50}
```

Check that the assistant passed `include_completed`. Without it, completed items are left out of every count, including `total`.

To update work, name the item and the new state:

```text
Mark T-001 as Completed.
```

```json title="update_entity"
{"vault": "my-project", "id": "T-001", "updates": {"status": "Completed"}}
```

Parent statuses do not roll up. Ask for the story or milestone to be updated too.

## Find blockers

```text
What is blocked in my-project, and what is each item waiting for?
```

```json title="analyze_project_state"
{"vault": "my-project", "focus": "blockers"}
```

This lists only items whose status is `Blocked`. `blocked_by` is the item's whole `depends_on` list, including dependencies that are already finished. Ask the assistant to read each one:

```json title="entities"
{"vault": "my-project", "action": "get", "ids": ["T-001", "S-001"], "fields": ["title", "status"]}
```

An item with unfinished dependencies but status `Not Started` does not appear. Ask for that separately if you want it.

## Review and clean up

```text
Check my-project for broken links and orphans, then show me what cleanup
would archive. Do not change anything yet.
```

```json title="validate_project"
{"vault": "my-project"}
```

```json title="reconcile_relationships"
{"vault": "my-project", "dry_run": true}
```

```json title="cleanup_completed"
{"vault": "my-project", "dry_run": true}
```

Read the reconcile preview before you approve it: lines ending in `removing` delete links. See [relationships](relationships.md) and [archiving](archiving.md).

To check whether a document is older than recent decisions:

```json title="manage_documents"
{"vault": "my-project", "action": "check_freshness", "document_id": "DOC-001"}
```

This compares dates only. It counts every `Decided` decision created after the document was last updated, whether or not it is linked to the document.

## Hand off to another assistant

The next assistant does not have your chat. It can read what is in the vault.

```text
Before we stop: update statuses, record open decisions, and write a handoff
document with what is done, what is next and what is uncertain.
```

```json title="create_entity"
{
  "vault": "my-project",
  "type": "document",
  "title": "Handoff sign up work",
  "properties": {"doc_type": "guide"},
  "body": "## Done\n\nSignup form.\n\n## Next\n\nVerification email.\n\n## Open questions\n\nWhich mail provider?"
}
```

In the next session:

```text
Read the "Handoff sign up work" document in my-project, then tell me the
current state and what you would do next.
```

Expect `list_vaults`, `search_entities`, `get_entity` for the handoff's properties, `read_docs` for its text, and `analyze_project_state`. Use a new title for each handoff, or ask the assistant to update the existing one.
