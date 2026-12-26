# Customize the schema

Change statuses, fields, relationships or entity types to fit how you work. Each vault has its own `schema.json`.

The built-in values are listed in [entity types](../reference/entity-types.md).

## What is in schema.json

| Key | Holds |
|---|---|
| `schemaVersion` | A number the server raises when it saves a change |
| `settings` | ID padding, filename pattern and case, default canvas, overlap order |
| `entityTypes` | For each type: `type`, `label`, `idPrefix`, `folder`, `statuses`, `defaultStatus`, `fields`, `canvas` |
| `relationships` | For each: `name`, `pairs` (`from`, `to`, `forward`, `reverse`), `cardinality`, and optional `positioning`, `validation`, `graph`, `canvas` |
| `workstreams` | Known values, default, aliases, colors |

```json title="get_schema"
{"vault": "my-project"}
```

The result also has `source` and `errors`. If `schema.json` is invalid, the server uses the built-in schema and lists the problems in `errors`.

## Use the designer

The designer is a page for switching relationship pairs on and off and changing how they lay out.

```text
Get the schema designer for my-project and save it as schema-designer.html.
```

```json title="get_schema_designer"
{"vault": "my-project"}
```

1. Open the saved file in a browser.
2. Change the relationships, then select **Copy schema**.
3. Paste it to your assistant and ask for a `set_schema` dry run.
4. If the plan is what you want, ask it to apply.

A relationship with no pairs left switched on is removed from the schema.

## Change relationships with set_schema

`relationships` replaces the whole array. It is not merged. This preview passes only one relationship:

```json title="set_schema"
{
  "vault": "my-project",
  "dryRun": true,
  "relationships": [
    {
      "name": "hierarchy",
      "pairs": [
        {"from": "task", "to": "story", "forward": "parent", "reverse": "children"},
        {"from": "story", "to": "milestone", "forward": "parent", "reverse": "children"}
      ],
      "cardinality": {"forward": "one", "reverse": "many"}
    }
  ]
}
```

Part of the plan shows every other relationship being removed:

```json title="Response"
{
  "vault": "my-project",
  "dryRun": true,
  "structuralChanges": true,
  "plan": {
    "typesRemoved": [],
    "entitiesToArchive": [],
    "relsAdded": [],
    "relsRemoved": ["dependency", "implementation", "documentation", "decision-impact", "supersession", "versioning"]
  }
}
```

To keep a relationship, include it. Ask your assistant to start from `get_schema`, edit the array and send all of it. Run with `dryRun: true` first and read `relsRemoved`.

For changes to types, statuses or fields, pass a complete `schema` object, or edit the file as below.

## Add an entity type

This adds a `risk` type that tasks can mitigate.

Add this object to the `entityTypes` array:

```json
{
  "type": "risk",
  "label": "Risk",
  "idPrefix": "R",
  "folder": "risks",
  "statuses": ["Open", "Mitigated", "Accepted"],
  "defaultStatus": "Open",
  "fields": [
    {"name": "impact", "kind": "enum", "values": ["Low", "Medium", "High"], "required": true},
    {"name": "owner", "kind": "string", "required": false}
  ],
  "canvas": {"width": 350, "height": 250, "color": "1", "icon": "alert"}
}
```

Add this object to the `relationships` array:

```json
{
  "name": "mitigation",
  "label": "Mitigation",
  "pairs": [
    {"from": "task", "to": "risk", "forward": "mitigates", "reverse": "mitigated_by"}
  ],
  "cardinality": {"forward": "many", "reverse": "many"}
}
```

Fill in every key shown for the type, and use an `idPrefix` no other type has. The server does not check all of these for you.

Then preview and apply.

```json title="reconcile_vault"
{"vault": "my-project", "dryRun": true}
```

The plan should list `typesAdded: ["risk"]`, `foldersToCreate` with the `risks` folder, and `relsAdded: ["mitigation"]`.

```json title="reconcile_vault"
{"vault": "my-project"}
```

Now try it:

```text
In my-project, create a risk "Mail provider outage" with High impact,
link T-002 as mitigating it, then reconcile.
```

The risk is created as `R-001` with status `Open`, and reconcile adds `mitigated_by: [T-002]` to it.

## Edit the file by hand

Run `reconcile_vault` after any hand edit, with `dryRun: true` first. A running server keeps using the old schema until you do. It also applies the file changes your edit implies: new folders, moved files, archived types and new inverse links.

Some things to know:

- A new item gets the first entry in `statuses`, whatever `defaultStatus` says, and workstream `engineering`.
- A new required field is not filled into existing files. Updates to other fields still work and return a warning.
- Overview, blocker and cleanup tools look for the built-in status names. If you rename `Completed` or `Blocked`, they stop counting those items.

## Remove a type

Remove the type from `entityTypes`, and remove every relationship pair that names it. Preview with `reconcile_vault` and read `entitiesToArchive`. Applying [archives those items](archiving.md#remove-an-entity-type).

## What the Obsidian plugin uses

| Part of the plugin | Follows your schema.json |
|---|---|
| Node positioning from relationships, overlap order | Yes |
| Which types Populate puts on the canvas | No: the six built-in types only |
| Reconcile, Populate's link clean-up, entity navigator | No: built-in relationships |
| Status and workstream normalization | No: built-in values |

A custom type such as `risk` works through your assistant but does not appear on the canvas. Reload Obsidian after you change the schema.
