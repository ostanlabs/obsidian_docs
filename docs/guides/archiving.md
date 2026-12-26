# Archiving

Get finished or retired work out of your active view without deleting it. This page covers each way an item gets archived and how to bring it back.

## What "archived" means

An item is archived for the MCP server when its frontmatter has `archived: true`. The folder it sits in does not matter, and `status: archived` does not count.

| Call | Archived items |
|---|---|
| `get_entity`, `list_entities`, `search_docs` | Included |
| `search_entities` | Only with `filters.archived: true` |
| `get_project_overview` | Only with `include_archived: true` |
| `validate_project`, `analyze_project_state`, `get_feature_coverage` | Left out |

## Clean up completed milestones

```text
Show me what cleanup would archive in my-project.
```

```json title="cleanup_completed"
{"vault": "my-project", "dry_run": true}
```

The preview gives counts, not names. To apply it to one milestone:

```json title="cleanup_completed"
{"vault": "my-project", "milestone_id": "M-001"}
```

| Item | Result |
|---|---|
| Completed story under a completed milestone | Moved to `archive/stories/`, marked `archived: true` |
| Unfinished story | Stays |
| Tasks under an archived story | Stay, not marked |
| The milestone itself | Stays |

The result lists each file's old and new path. Links are kept. If a file with the same name is already in the archive, that story is reported in `errors` and left where it is.

## Mark one item without moving it

```json title="entities"
{
  "vault": "my-project",
  "action": "batch",
  "ops": [{"client_id": "a1", "op": "archive", "id": "S-002", "payload": {}}]
}
```

This sets `archived: true`. The file stays in its folder.

## Archive from Obsidian

1. Set `archived: true` in the note's properties. The plugin also accepts `status: archived`, but the MCP server does not.
2. Run **Project canvas: populate from vault**.

Populate removes archived cards from the canvas, but only when it also finds a new note to add. Otherwise it stops with "No new entities found" and leaves archived notes and cards in place. It moves a file only if the file is inside the canvas's folder, into `archive/<type folder>/` under that folder. It does not move features.

A canvas in `projects/` therefore leaves files in top-level `tasks/` or `entities/tasks/` where they are. A canvas at the vault root covers the whole vault.

!!! warning
    A note that you created from a canvas card goes to the trash when Populate removes its card. Notes your assistant created are not affected.

!!! warning
    Populate also moves every item whose `parent` is in an archive folder, such as tasks left behind by `cleanup_completed`. They go to a quarter folder under `archive/` and are not marked `archived: true`, so the MCP server still treats them as active. The folder names have a [known bug](../help/known-limitations.md#cascaded-archive-folders-have-odd-names).

## Remove an entity type

Removing a type from the schema archives all of its items. The files move to `archive/<old folder>/`, are marked `archived: true` and are recorded in `.mcp-tombstones.json`. Preview it as described in [customize the schema](customize-schema.md#remove-a-type).

## Restore by hand

No tool restores an archived item, and `update_entity` cannot set `archived` back to `false`.

1. If the whole type was removed, put the type and its relationships back in `schema.json`, then run `reconcile_vault`.
2. Move the file from `archive/` back to its type folder.
3. Delete the `archived: true` line from its frontmatter.
4. Ask your assistant to check the result:

```json title="validate_project"
{"vault": "my-project"}
```

```json title="reconcile_relationships"
{"vault": "my-project", "dry_run": true}
```

If `search_docs` then fails or misses the file, [rebuild the search index](search.md#check-the-index).
