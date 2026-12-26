# Analysis tools

See where the project stands, what is blocked and what is missing. None of these tools changes an entity.

## `get_project_overview`

Counts entities by type, status and workstream.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `include_completed` | boolean | No | Include entities with status `Completed`. Default `false`. |
| `include_archived` | boolean | No | Include archived entities. Default `false`. |
| `workstream` | string | No | Only this workstream. |

```json title="get_project_overview"
{ "vault": "my-project", "include_completed": true }
```

```json title="Response"
{
  "vault": "my-project",
  "summary": {
    "milestones": { "total": 2, "completed": 0, "in_progress": 1, "blocked": 0, "not_started": 1 },
    "stories": { "total": 3, "completed": 0, "in_progress": 1, "blocked": 0, "not_started": 2 },
    "tasks": { "total": 2, "completed": 1, "in_progress": 0, "blocked": 1, "not_started": 0 },
    "decisions": { "total": 2, "pending": 1, "decided": 1, "superseded": 0 },
    "documents": { "total": 2, "draft": 2, "approved": 0 },
    "features": { "total": 2 }
  },
  "workstreams": {
    "engineering": {
      "milestones": 2,
      "stories": 0,
      "tasks": 2,
      "decisions": 2,
      "documents": 2,
      "features": 2,
      "storys": 3
    }
  }
}
```

- By default, completed work is left out, so percentages of work done need `include_completed: true`.
- Under `workstreams`, story counts appear as `storys`. The `stories` key there stays 0.
- Documents in `Review` or `Superseded` count in `total` only.

## `analyze_project_state`

Lists entities with status `Blocked` and suggests where to act.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `workstream` | string | No | Only this workstream. |
| `focus` | string | No | `blockers`, `actions` or `both` (default). `blockers` leaves `suggested_actions` empty; the blocker list is always returned. |

```json title="analyze_project_state"
{ "vault": "my-project" }
```

```json title="Response"
{
  "vault": "my-project",
  "health": "fair",
  "blockers_count": 1,
  "blockers": [
    { "id": "T-002", "title": "Add password reset", "type": "task", "blocked_by": ["T-001"] }
  ],
  "suggested_actions": [
    "3 entities are not started - consider prioritizing",
    "1 entities are blocked - resolve dependencies"
  ]
}
```

`health` is `good` with no blockers, `fair` with one to four and `poor` with five or more. `blocked_by` is the entity's `depends_on` list, finished or not. At most 20 blockers are listed.

## `get_feature_coverage`

Shows which features have implementers and documents.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `phase` | string | No | `MVP` or `0` to `5`. |
| `tier` | string | No | `OSS` or `Premium`. |

```json title="get_feature_coverage"
{ "vault": "my-project", "tier": "Premium" }
```

```json title="Response"
{
  "vault": "my-project",
  "total": 1,
  "with_implementation": 1,
  "with_documentation": 0,
  "features": [
    {
      "id": "F-002",
      "title": "Invoicing",
      "phase": "1",
      "tier": "Premium",
      "has_implementation": true,
      "has_documentation": false,
      "implementation_count": 1,
      "documentation_count": 0
    }
  ]
}
```

Coverage reads the feature's `implemented_by` and `documented_by` fields. If you linked from the story or document side, run [`reconcile_relationships`](maintenance.md#reconcile_relationships) first, or the feature shows as not covered.

## `validate_project`

Checks entities against the schema's relationship rules.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `workstream` | string | No | Only this workstream. |
| `entity_types` | string[] | No | Only these types. |

```json title="validate_project"
{ "vault": "my-project" }
```

```json title="Response"
{
  "vault": "my-project",
  "entities_checked": 19,
  "violations_count": 1,
  "violations": [
    { "entity": "T-005 (Orphan task)", "rule": "ORPHANED_ENTITY", "message": "task missing parent" }
  ],
  "advisories_count": 1,
  "advisories": [
    {
      "entity": "DOC-004 (Wide doc)",
      "rule": "DOCUMENT_FANOUT",
      "message": "document documents 3 features (limit 2): F-001, F-002, F-003",
      "suggestion": "Split into focused documents so each documents at most 2 features: ..."
    }
  ]
}
```

Violations:

| Rule | Meaning |
| --- | --- |
| `ORPHANED_ENTITY` | A story or task has no `parent`. |
| `INVALID_RELATIONSHIP` | The type shouldn't have that link field. |
| `INVALID_RELATIONSHIP_TARGET` | The link points to the wrong type. |

Advisories are suggestions about links that fan out too widely. Writes are never blocked by them.

| Rule | Limit |
| --- | --- |
| `DOCUMENT_FANOUT` | A document documents more than 2 features. |
| `DECISION_FANOUT` | A decision affects more than 2 documents. |
| `FEATURE_IMPLEMENTER_FANOUT` | A feature has more than 3 implementers. |
| `FEATURE_DOC_FANOUT` | A feature has more than 2 documents. |

It doesn't report dependency circles or links to IDs that don't exist.
