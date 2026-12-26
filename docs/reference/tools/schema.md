# Schema tools

Read and change the entity types, fields and links that a vault allows. Start with [Customize the schema](../../guides/customize-schema.md).

## `get_schema`

Returns the vault's active schema, where it came from and any load errors.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |

```json title="get_schema"
{ "vault": "my-project" }
```

```json title="Response"
{
  "vault": "my-project",
  "source": "file",
  "path": "/Users/you/Obsidian/my-project/schema.json",
  "errors": [],
  "schema": {
    "schemaVersion": 1,
    "settings": { "idPadding": 3, "defaultCanvas": "my-project.canvas" },
    "entityTypes": [
      {
        "type": "milestone",
        "idPrefix": "M",
        "folder": "milestones",
        "statuses": ["Not Started", "In Progress", "Completed", "Blocked"]
      }
    ]
  }
}
```

The real response is long: all types, relationships, workstreams and settings.

## `set_schema`

Validates and saves a new `schema.json`, then applies it to the vault.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `schema` | object | One of the two | The full schema. |
| `relationships` | array | One of the two | The full new list of relationships. It replaces the current list; it is not merged into it. |
| `dryRun` | boolean | No | Show what would change without writing. Default `false`. |
| `collisionPolicy` | string | No | What to do if a file to be archived has the same name as one already archived: `refuse` (default, nothing is written) or `suffix`. |

!!! warning
    Removing an entity type archives all its entities. Passing only some relationships removes the others. Run with `dryRun: true` first and read the plan.

To change the schema, call `get_schema`, edit the `schema` object and pass it back. The example below is a preview only. It sends a list with one relationship, and the plan shows that the other six would be removed.

```json title="set_schema"
{
  "vault": "my-project",
  "dryRun": true,
  "relationships": [
    {
      "name": "dependency",
      "pairs": [
        { "from": "milestone", "to": "milestone", "forward": "depends_on", "reverse": "blocks" },
        { "from": "story", "to": "story", "forward": "depends_on", "reverse": "blocks" },
        { "from": "task", "to": "task", "forward": "depends_on", "reverse": "blocks" }
      ],
      "cardinality": { "forward": "many", "reverse": "many" }
    }
  ]
}
```

```json title="Response"
{
  "vault": "my-project",
  "dryRun": true,
  "structuralChanges": true,
  "plan": {
    "typesAdded": [],
    "typesRemoved": [],
    "entitiesToArchive": [],
    "fileMoves": [],
    "collisions": [],
    "danglingRefs": [],
    "relsAdded": [],
    "relsRemoved": [
      "hierarchy",
      "implementation",
      "documentation",
      "decision-impact",
      "supersession",
      "versioning"
    ],
    "schemaVersionFrom": 1,
    "schemaVersionTo": 2
  }
}
```

- Changes that add or remove types or relationships, or rename folders, are "structural": files can be moved. Edits to descriptions, fields or settings only save the file.
- An invalid schema is rejected and nothing is saved. If you remove a type, remove the relationship pairs that mention it too.

```text title="Error"
Schema is invalid — NOT saved:
- relationships[implementation].pairs[0].to unknown type "feature"
- relationships[implementation].pairs[1].to unknown type "feature"
- relationships[documentation].pairs[0].to unknown type "feature"
```

## `get_schema_designer`

Returns a self-contained HTML page for switching relationship pairs on and off, filled in with the vault's schema.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |

```json title="get_schema_designer"
{ "vault": "my-project" }
```

The response is the HTML source, not JSON. It is large (over 50 KB). Ask your assistant to save it to a file, open it in a browser, use **Copy schema** and pass the result to `set_schema` as `schema`. The page itself doesn't change your vault.

## `reconcile_vault`

Applies the changes you made to `schema.json` by hand, including moving and archiving files.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `dryRun` | boolean | No | Return the plan without writing. Default `false`. |
| `collisionPolicy` | string | No | `refuse` (default) or `suffix`, as for `set_schema`. |

```json title="reconcile_vault"
{ "vault": "my-project", "dryRun": true }
```

```json title="Response"
{ "vault": "my-project", "upToDate": true, "schemaVersion": 1 }
```

The server compares `schema.json` with the last schema it applied, so edits made while it was stopped are found too. It only moves schema-related files. To complete links between entities, use [`reconcile_relationships`](maintenance.md#reconcile_relationships).
