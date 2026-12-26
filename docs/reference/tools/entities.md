# Entity tools

Create, read, change and list milestones, stories, tasks, decisions, documents and features. Field names, statuses and allowed links are in [Entity types](../entity-types.md).

## `create_entity`

Creates one entity, gives it the next free ID and writes its file.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `type` | string | Yes | `milestone`, `story`, `task`, `decision`, `document` or `feature`, or a type added to your schema. |
| `title` | string | Yes | Also becomes the file name. |
| `properties` | object | No | Status, workstream, type fields and links. Links can be flat (`"parent": "M-001"`) or nested under `relationships`. |
| `body` | string | No | Markdown written below the frontmatter. |

```json title="create_entity"
{
  "vault": "my-project",
  "type": "story",
  "title": "Export data",
  "properties": {
    "priority": "Medium",
    "parent": "M-001",
    "implements": ["F-002"],
    "acceptance_criteria": ["CSV download"]
  },
  "body": "## Notes\n\nStart with CSV."
}
```

```text title="Response"
Created story S-004: Export data
Path: entities/stories/Export_data.md
Vault: my-project
```

- Status defaults to the type's first status and workstream to `engineering`. Required fields have no default.
- Prose goes in `body`. A `content` property on a document or feature is moved to the body.
- The server checks status, required fields and the type of each linked ID. It doesn't check that the linked ID exists, and it doesn't look for dependency circles.
- Only the side you set is written. Run [`reconcile_relationships`](maintenance.md#reconcile_relationships) to write the other side.

!!! warning
    The same type and title as an existing entity replaces that file. See [Known limitations](../../help/known-limitations.md).

## `get_entity`

Returns one entity's fields and links.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `id` | string | Yes | For example `M-001`, `S-002` or `DEC-001`. |

```json title="get_entity"
{ "vault": "my-project", "id": "S-002" }
```

```json title="Response"
{
  "vault": "my-project",
  "id": "S-002",
  "type": "story",
  "title": "Billing page",
  "status": "Not Started",
  "workstream": "engineering",
  "created_at": "2026-12-26T22:25:39.008Z",
  "updated_at": "2026-12-26T22:25:39.008Z",
  "archived": false,
  "vault_path": "entities/stories/Billing_page.md",
  "fields": { "priority": "Medium" },
  "relationships": { "parent": "M-001", "depends_on": ["S-001"] }
}
```

The response has no body text. To read the body, pass `vault_path` to [`read_docs`](documents.md#read_docs).

```text title="Error"
Entity S-099 not found in vault 'my-project'
```

## `update_entity`

Changes some fields of an entity and leaves the rest as they are.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `id` | string | Yes | Entity to change. |
| `updates` | object | Yes | Fields and links to set. `body` replaces the Markdown body; `""` clears it. |

```json title="update_entity"
{
  "vault": "my-project",
  "id": "S-002",
  "updates": {
    "status": "In Progress",
    "priority": "High",
    "body": "## Plan\n\nCard payments first."
  }
}
```

```text title="Response"
Updated S-002: Billing page
Vault: my-project
```

- A list such as `depends_on` or `implements` is replaced by the list you send, so include the entries you want to keep. Single values such as `parent` take a string.
- `body` replaces the whole body. There is no append.
- Changing `title` doesn't rename the file.
- Setting `"archived": false` reports success but doesn't unarchive the entity.

!!! warning
    A nested `relationships` object replaces all of the entity's links. `{"relationships": {"implements": ["F-001"]}}` also removes `parent` and `depends_on`. Use flat keys to change one link.

```text title="Error"
Validation failed:
- depends_on: Field "depends_on" expects an array, got single value
```

## `list_entities`

Lists every entity with its ID, title and status.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `type` | string | No | Only this entity type. |

```json title="list_entities"
{ "vault": "my-project", "type": "story" }
```

```text title="Response"
Found 3 entities of type story:

- [S-002] Billing page (Not Started)
- [S-003] Usage reports (Not Started)
- [S-001] User login (In Progress)

Vault: my-project
```

The list is not sorted by ID and includes archived entities that are still in their type folders. For filters, use [`search_entities`](search.md#search_entities).

## `entities`

Fetches several entities, or runs several creates, updates and archives in one call.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID, for `get` too. |
| `action` | string | Yes | `get` or `batch`. |
| `ids` | string[] | For `get` | IDs to fetch. |
| `fields` | string[] | No | For `get`: top-level keys to return, such as `title`, `status`, `fields`, `relationships`. `id` and `type` always come back. |
| `ops` | object[] | For `batch` | Operations, run in order. |
| `options.dry_run` | boolean | No | Preview without writing. Default `false`. |
| `options.atomic` | boolean | No | Stop at the first failure. It doesn't undo earlier writes. Default `false`. |
| `options.include_entities` | boolean | No | Return full entities in the results. Default `false`. |

Each item in `ops`:

| Key | Used by | Description |
| --- | --- | --- |
| `client_id` | all | Your label for the operation. |
| `op` | all | `create`, `update` or `archive`. |
| `type` | `create` | Entity type. |
| `id` | `update`, `archive` | Entity to change. |
| `payload` | `create`, `update` | For `create`: `title`, fields, links and `body`. For `update`: the changes. Leave it out for `archive`. |

### Fetch several

```json title="entities"
{
  "vault": "my-project",
  "action": "get",
  "ids": ["S-001", "T-001", "T-099"],
  "fields": ["title", "status"]
}
```

```json title="Response"
{
  "vault": "my-project",
  "entities": [
    { "id": "S-001", "type": "story", "title": "User login", "status": "In Progress" },
    { "id": "T-001", "type": "task", "title": "Build login form", "status": "Completed" }
  ],
  "count": 2,
  "not_found": ["T-099"]
}
```

### Create linked items

Write `{{client_id}}` to link to something created earlier in the same batch.

```json title="entities"
{
  "vault": "my-project",
  "action": "batch",
  "ops": [
    {
      "client_id": "story",
      "op": "create",
      "type": "story",
      "payload": { "title": "Search box", "priority": "Medium", "parent": "M-002" }
    },
    {
      "client_id": "task",
      "op": "create",
      "type": "task",
      "payload": { "title": "Index content", "goal": "Make content searchable", "parent": "{{story}}" }
    }
  ]
}
```

```json title="Response"
{
  "vault": "my-project",
  "results": [
    { "client_id": "story", "success": true, "id": "S-005" },
    { "client_id": "task", "success": true, "id": "T-003" }
  ],
  "summary": { "total": 2, "succeeded": 2, "failed": 0, "dry_run": false }
}
```

### Preview a change

```json title="entities"
{
  "vault": "my-project",
  "action": "batch",
  "options": { "dry_run": true },
  "ops": [
    { "client_id": "a", "op": "update", "id": "T-002", "payload": { "status": "In Progress" } },
    { "client_id": "b", "op": "archive", "id": "DEC-002" }
  ]
}
```

```json title="Response"
{
  "vault": "my-project",
  "results": [
    {
      "client_id": "a",
      "success": true,
      "id": "T-002",
      "changes": [{ "field": "status", "before": "Blocked", "after": "In Progress" }]
    },
    {
      "client_id": "b",
      "success": true,
      "id": "DEC-002",
      "changes": [{ "field": "archived", "before": false, "after": true }]
    }
  ],
  "summary": { "total": 2, "succeeded": 2, "failed": 0, "dry_run": true }
}
```

- Without `atomic`, a failed operation is reported in `results` and the others still run.
- A dry run doesn't check required fields, so a batch can pass it and still fail.
- `archive` sets `archived: true` and leaves the file where it is.

!!! warning
    `client_id` prevents repeats only within one call. Sending a batch again runs every create again. Atomic mode replies "Rolled back all changes" but keeps the earlier writes. See [Known limitations](../../help/known-limitations.md).
