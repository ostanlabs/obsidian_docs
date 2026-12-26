# Maintenance tools

Complete links, re-read the vault and archive finished work.

## `reconcile_relationships`

Writes the missing side of every link, such as `children` for each `parent`, and removes links to entities that don't exist.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `dry_run` | boolean | No | Report the changes without writing. Default `false`. |

```json title="reconcile_relationships"
{ "vault": "my-project", "dry_run": true }
```

```json title="Response"
{
  "vault": "my-project",
  "dry_run": true,
  "changes_count": 8,
  "changes": [
    "M-001: Add M-002 to blocks",
    "M-001: Add S-002 to children",
    "S-001: Add S-002 to blocks",
    "M-002: Add S-003 to children",
    "M-001: Add S-001 to children",
    "S-001: Add T-002 to children",
    "T-001: Add T-002 to blocks",
    "S-001: Add T-001 to children"
  ]
}
```

- The link pairs are listed in [Entity types](../entity-types.md).
- If you removed a link on the forward side (for example from a decision's `affects`) and that file is newer, the leftover reverse entry is removed rather than copied back.
- `changes` shows at most 50 lines; `changes_count` is the full number.
- File bodies are kept.

See [Relationships](../../guides/relationships.md).

## `rebuild_index`

Re-scans the vault files and reports the entity count before and after.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |

```json title="rebuild_index"
{ "vault": "my-project" }
```

```json title="Response"
{
  "vault": "my-project",
  "entities_before": 13,
  "entities_after": 13,
  "duration_ms": 4
}
```

You rarely need it: the entity tools re-scan before they read. It doesn't rebuild the [document search index](search.md#msrl_status).

## `cleanup_completed`

Moves completed stories under completed milestones into the archive folder.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `milestone_id` | string | No | Only this milestone. It must be `Completed`. |
| `dry_run` | boolean | No | Return counts without moving anything. Default `false`. |

```json title="cleanup_completed"
{ "vault": "my-project", "dry_run": true }
```

A real run with one story to archive returns:

```json title="Response"
{
  "vault": "my-project",
  "dry_run": false,
  "milestones_processed": 1,
  "stories_archived": 1,
  "tasks_archived": 0,
  "entities_to_archive": 1,
  "archived": [
    { "id": "S-003", "from": "entities/stories/Usage_reports.md", "to": "archive/stories/Usage_reports.md" }
  ]
}
```

- Only direct children of the milestone are moved. Tasks belong to stories, so they stay, and so does the milestone.
- The preview returns counts, not IDs.
- Each file is copied, checked, then removed from its old place. No tool moves it back.

See [Archiving](../../guides/archiving.md) and [Known limitations](../../help/known-limitations.md).
