# Feature coverage view

See which features have implementing work, documents and tests, and find the gaps.

## Open the view

Run **Project canvas: open feature coverage** from the command palette. It opens in a tab.

The view does not refresh by itself. Click **Refresh** after notes change.

## What it shows

| Column | Source in the feature note |
| --- | --- |
| ID, Title | `id`, `title`. Click the ID to open the note. |
| Tier, Phase, Status | `tier`, `phase`, `status` |
| Impl | number of entries in `implemented_by` |
| Docs | number of entries in `documented_by` |
| Tests | ✓ if `test_refs` has at least one entry |

Above the table are totals and percentages for implementation, documentation, tests and completed features. They follow the filters you choose.

## Filter

- **Tier:** all, OSS or Premium
- **Phase:** all, MVP or 0 to 5
- **Status:** all, Planned, In Progress, Complete or Deferred
- **Show only with gaps:** features missing implementation, documentation or tests

## Features are missing from the view

The view only loads files whose names start with `F-` and at least three digits. Notes are normally named after their title, so a feature your assistant creates, such as `Export.md`, does not appear.

To show it, rename the file in Obsidian so it starts with its ID, for example `F-001_Export.md`. Your assistant still finds the feature by its `id`, and later updates keep the new file name.

## Counts look too low

The view counts what is written in the feature note. If a link was added from the other side, for example `implements` on a story, run **Project canvas: reconcile all relationships**, or ask your assistant:

```text
Reconcile the relationships in my-project.
```

```json title="reconcile_relationships"
{ "vault": "my-project" }
```

## Ask your assistant instead

This needs no renaming and works without Obsidian:

```text
Show feature coverage for the MVP phase.
```

```json title="get_feature_coverage"
{ "vault": "my-project", "phase": "MVP" }
```

```json title="Response"
{
  "vault": "my-project",
  "total": 1,
  "with_implementation": 1,
  "with_documentation": 0,
  "features": [
    {
      "id": "F-001",
      "title": "Export",
      "phase": "MVP",
      "tier": "OSS",
      "has_implementation": true,
      "has_documentation": false,
      "implementation_count": 1,
      "documentation_count": 0
    }
  ]
}
```

It filters by phase and tier only. See [MCP tools](../reference/tools/index.md).
