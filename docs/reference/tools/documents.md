# Document and file tools

Read, write and list files in a vault or in an external [workspace](vaults.md#add_workspace), and review decisions. To create a document entity, use [`create_entity`](entities.md#create_entity).

Use paths relative to the vault, such as `docs/api-spec.md`. For folders outside the vault, register a workspace. As with any tool that writes files, check the path before you approve an `update_doc` call.

## `read_docs`

Returns the raw text of one file, including its frontmatter.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `path` | string | Yes | Path relative to the vault, or to the workspace. |
| `workspace` | string | No | Workspace name. Only `.md` and `.canvas` files, inside that folder. |

```json title="read_docs"
{ "vault": "my-project", "path": "docs/api-spec.md" }
```

The response is the file itself:

```text title="Response"
# API spec

## Authentication

Send a bearer token in the Authorization header.

## Rate limits

100 requests per minute.
```

```json title="read_docs"
{ "vault": "my-project", "workspace": "handbook", "path": "onboarding.md" }
```

```text title="Error"
File not found: nope.md
```

## `update_doc`

Writes a file, creating it and its folders if needed.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `path` | string | Yes | Path relative to the vault, or to the workspace. |
| `content` | string | Yes | The complete new file. |
| `workspace` | string | No | Workspace name. Only `.md` and `.canvas` files. |

!!! warning
    The whole file is replaced. There is no append mode. For an entity, use [`update_entity`](entities.md#update_entity), which keeps the frontmatter.

```json title="update_doc"
{
  "vault": "my-project",
  "path": "docs/release-checklist.md",
  "content": "# Release checklist\n\n- Run tests\n- Tag the release\n"
}
```

```text title="Response"
Updated docs/release-checklist.md
Vault: my-project
```

```text title="Error"
Error: Workspace paths are restricted to .md/.canvas documents — got '/Users/you/Obsidian/handbook/notes.txt'
```

## `list_files`

Lists files in a folder.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `directory` | string | No | Folder to list. Default: the root. |
| `pattern` | string | No | Match on the file name, such as `*.md`. |
| `recursive` | boolean | No | Include subfolders. Default `false`. |
| `workspace` | string | No | List a workspace instead. |

```json title="list_files"
{ "vault": "my-project", "directory": "entities/stories" }
```

```json title="Response"
{
  "vault": "my-project",
  "directory": "entities/stories",
  "count": 3,
  "files": [
    "entities/stories/Billing_page.md",
    "entities/stories/Usage_reports.md",
    "entities/stories/User_login.md"
  ]
}
```

- Only files are listed, not folder names. Use `recursive: true` to see what is in subfolders.
- At most 100 paths are returned. `count` is the full number.

## `manage_documents`

Lists past decisions, or checks whether newer decisions were recorded after a document was last changed.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `action` | string | Yes | `get_decision_history` or `check_freshness`. |
| `topic` | string | No | History only: text to find in the title or `context`. |
| `workstream` | string | No | History only. |
| `document_id` | string | For `check_freshness` | Document to check. |

```json title="manage_documents"
{ "vault": "my-project", "action": "get_decision_history", "topic": "login" }
```

```json title="Response"
{
  "vault": "my-project",
  "total": 1,
  "decisions": [
    {
      "id": "DEC-001",
      "title": "Use OAuth",
      "status": "Decided",
      "workstream": "engineering",
      "created": "2026-12-26T22:25:39.031Z",
      "affects": []
    }
  ]
}
```

```json title="manage_documents"
{ "vault": "my-project", "action": "check_freshness", "document_id": "DOC-001" }
```

```json title="Response"
{
  "vault": "my-project",
  "document_id": "DOC-001",
  "last_updated": "2026-12-26T22:25:39.039Z",
  "is_stale": false,
  "newer_decisions_count": 0,
  "newer_decisions": []
}
```

`is_stale` is a rough signal. It counts every `Decided` decision created after the document's last update, whether or not it affects that document.
