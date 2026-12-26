# Relationships

Link work so you can see what contains what, what waits on what and why. This page shows how to add links, keep both sides in step and fix problems.

## The seven relationships

```mermaid
graph LR
  task -- parent --> story
  story -- parent --> milestone
  milestone -- depends_on --> milestone
  story -- depends_on --> story
  task -- depends_on --> task
  milestone -- implements --> feature
  story -- implements --> feature
  document -- documents --> feature
  decision -- affects --> document
  decision -- supersedes --> decision
  document -- previous_version --> document
```

Field names, inverses and cardinality are in the [relationship table](../reference/entity-types.md#relationships).

## Add a link

```text
Make T-002 depend on T-001, and link story S-001 to feature F-001.
```

```json title="update_entity"
{"vault": "my-project", "id": "T-002", "updates": {"depends_on": ["T-001"]}}
```

```json title="update_entity"
{"vault": "my-project", "id": "S-001", "updates": {"implements": ["F-001"]}}
```

An update replaces the whole list. To add one item, include the ones already there. To remove every item, send `[]`.

## How the two sides get written

The MCP server writes only the side you set. After the first call above, T-002 has `depends_on: [T-001]` and T-001 is unchanged until you reconcile. Reconciling adds `blocks: [T-002]` to T-001.

Set the forward field (`parent`, `depends_on`, `implements`, `documents`, `affects`, `supersedes`, `previous_version`) and let reconcile write the other side.

## Reconcile

### With your assistant

Preview first:

```json title="reconcile_relationships"
{"vault": "my-project", "dry_run": true}
```

A preview looks like this:

```json title="Response"
{
  "vault": "my-project",
  "dry_run": true,
  "changes_count": 2,
  "changes": [
    "M-001: Add S-001 to children",
    "T-002: Dependency T-999 not found - removing"
  ]
}
```

Then apply it:

```json title="reconcile_relationships"
{"vault": "my-project"}
```

`changes` shows at most 50 lines. `changes_count` is the full number.

!!! warning
    Reconcile deletes links to ids that do not exist. If a file is missing because of a sync delay or a move outside the scanned folders, restore it before you reconcile.

When the two sides disagree, the newer file wins if it is the one with the forward field. For example, if you move T-002 from S-001 to S-002, T-002 is newer than S-001, so reconcile removes T-002 from S-001's `children`.

### In Obsidian

Run **Project canvas: reconcile all relationships**. It differs from the MCP tool:

- It rebuilds `children`, `blocks`, `implemented_by`, `documented_by` and `decided_by` from the forward fields. A link typed only on `children` or another of these lists can be dropped.
- It removes `depends_on`, `implements`, `documents` and `affects` entries that point nowhere. A missing `parent` is only logged.
- It uses the built-in relationships, not your `schema.json`.

### What Populate changes

**Project canvas: populate from vault** reconciles too, and also edits links:

- Removes dependencies that are already implied through another dependency. It does the same to redundant `implemented_by` entries.
- Breaks dependency cycles between milestones and between stories by removing a link.
- Detaches a child that a sibling depends on. If T-002 depends on T-001 and both belong to S-001, T-001 is removed from S-001's `children` and loses its `parent`.

!!! warning
    The last change removes real structure, and validation then reports T-001 as an orphan. Back up or commit your vault before you run Populate. Afterwards, run `validate_project` and set any lost `parent` again. Running Populate again can remove it again.

## Check for problems

```json title="validate_project"
{"vault": "my-project"}
```

Violations are things to fix:

| Rule | Meaning |
|---|---|
| `ORPHANED_ENTITY` | A story or task has no `parent` |
| `INVALID_RELATIONSHIP` | This type should not have that field |
| `INVALID_RELATIONSHIP_TARGET` | The field points to the wrong type |

Advisories do not block anything. They flag links that make the canvas hard to read:

| Advisory | Limit |
|---|---|
| `DOCUMENT_FANOUT` | A document documents more than 2 features |
| `DECISION_FANOUT` | A decision affects more than 2 documents |
| `FEATURE_IMPLEMENTER_FANOUT` | A feature has more than 3 implementers |
| `FEATURE_DOC_FANOUT` | A feature has more than 2 documents |

The MCP server does not check for cycles. It also accepts ids that do not exist, so validation can pass while a link is broken. The reconcile preview shows those.

## Fix common problems

### A link shows on one side only

Reconcile.

### A removed link comes back

The other side still lists it and is at least as new. Remove it from the forward field through your assistant, which updates the file's timestamp, then reconcile. If you edit the file by hand, remove the entry from both files.

### A story or task is an orphan

```text
Give T-002 the parent S-001, then reconcile.
```

```json title="update_entity"
{"vault": "my-project", "id": "T-002", "updates": {"parent": "S-001"}}
```

### An update is rejected

The server checks the target type and whether the field takes one value or a list:

```text title="Error"
Validation failed:
- parent: Field "parent" points to M-001 (type: milestone), but expected one of: story
```

```text title="Error"
Validation failed:
- supersedes: Field "supersedes" expects a single value, got array
```

## Related

- [Project canvas](canvas.md)
- [Known limitations](../help/known-limitations.md)
