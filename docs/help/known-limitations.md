# Known limitations

These are behaviours of version 2.0.2 that can surprise you. The first six can lose or duplicate data.

## Same title overwrites the file

Files are named after titles. If you create an entity with the same type and title as an existing one, the new file replaces the old one without a warning, and the old ID disappears.

Titles count as the same if they give the same [file name](../reference/entity-types.md#filenames). Titles with no Latin letters or digits all become `.md`, so they overwrite each other too.

**Do this:** keep titles unique within a type. Before creating something with a common name, ask the assistant to [search](../reference/tools/search.md#search_entities) for it.

## Populate can detach stories and tasks

If two items share a parent and one depends on the other, **Project canvas: populate from vault** removes `parent` from the one that comes first. Validation then reports it as an orphan.

**Do this:** commit or back up the vault before you run Populate on a plan with dependencies. See [What Populate changes](../guides/relationships.md#what-populate-changes).

## Atomic batches don't roll back

With `atomic: true`, the [`entities`](../reference/tools/entities.md#entities) tool stops at the first failure and replies "Rolled back all changes". Operations before the failure have already been written, and they stay.

**Do this:** after a failed batch, list the entities to see what was created, then send only the missing operations.

## Resending a batch runs it again

`client_id` prevents repeats only inside a single call. If you send the same batch twice, every create runs twice. Because the titles match, the second run also overwrites the files from the first and gives them new IDs.

**Do this:** after a timeout, check what exists before you retry.

## Nested relationships replace all links

`update_entity` with a `relationships` object replaces every link on the entity, including its `parent`.

**Do this:** send the one link as a flat key, for example `"depends_on": ["S-002"]`.

## Notion sync can overwrite note text

Unless **Sync on demand only** is on, the plugin reads Notion every few minutes, and a newer Notion page replaces the text of notes created from canvas cards. Turn that setting on first. See [Notion sync](../guides/notion-sync.md).

## Dry run doesn't validate a batch

`dry_run: true` on `entities` shows the planned operations but doesn't check required fields. A batch can pass the dry run and still fail.

**Do this:** check [required fields](../reference/entity-types.md) yourself, or ask the assistant to call `get_schema` first.

## The server accepts circular and missing links

The MCP server doesn't check whether a dependency makes a circle or whether a linked ID exists. `reconcile_relationships` removes links to IDs that don't exist. **Project canvas: populate from vault** in Obsidian breaks circles between milestones and between stories.

## Populate skips new items under existing cards

**Project canvas: populate from vault** doesn't add a story or task whose parent already has a card. Fill a new, empty canvas to see more. See [Keep the canvas current](../guides/canvas.md#keep-the-canvas-current).

## Cascaded archive folders have odd names

When Populate archives the children of an archived item, it uses a quarter folder such as `archive/2026-Q1/`, and stories go into a folder called `storys`. See [Archiving](../guides/archiving.md#archive-from-obsidian).

## The search index misses changes made before it loads

`search_docs` can miss files that changed before the first search of a session, or fail with `ENOENT`. See [Check the index](../guides/search.md#check-the-index) for the fix.

## Feature Coverage view needs `F-` file names

The view in Obsidian only loads files whose names start with an ID, such as `F-001`. Features created by the assistant are named after their title, so they don't appear. Use [`get_feature_coverage`](../reference/tools/analysis.md#get_feature_coverage) instead, or see [the workaround](../guides/feature-coverage.md).

## Cleanup leaves tasks in place

[`cleanup_completed`](../reference/tools/maintenance.md#cleanup_completed) archives completed stories directly under completed milestones. It doesn't archive their tasks or the milestones themselves.

## Batch archive only sets a flag

The `archive` operation in `entities` marks an entity as archived but leaves its file where it is. There is no tool to delete or unarchive an entity, and `"archived": false` in an update has no effect. See [Archiving](../guides/archiving.md).

## Navigation goes one level

`search_entities` accepts `depth` but always returns direct children only.

## Story counts by workstream use a wrong name

In `get_project_overview`, the `workstreams` section counts stories under `storys`. Its `stories` value is always 0. The totals in `summary` are correct.

## Some tool descriptions are out of date

The description of `search_docs` that your assistant sees says `top_k` can be 100. The server rejects anything above 50. The description of `set_schema` says `relationships` is merged into the schema, but it replaces the whole list.
