# Vault and workspace tools

Register more than one project, and give a project access to document folders outside its vault. For setup steps see [Multiple vaults](../../guides/multiple-vaults.md) and [External docs](../../guides/workspaces.md).

Paths you give these tools must be inside `allowedRoots`, which only you can edit. See [Configuration](../configuration.md).

## `list_vaults`

Lists the registered vaults. It takes no parameters.

```json title="list_vaults"
{}
```

```json title="Response"
{
  "count": 2,
  "vaults": [
    { "id": "my-project", "name": "my-project", "path": "/Users/you/Obsidian/my-project", "exists": true },
    { "id": "my-blog", "name": "my-blog", "path": "/Users/you/Obsidian/my-blog", "exists": true }
  ]
}
```

A vault the server has already opened in this session also shows `entityCount` and `schemaSource`. A vault from `VAULT_PATH` or your client's roots is marked `transient: true`.

## `add_vault`

Creates a new vault or registers an existing one.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | Yes | Absolute folder path inside `allowedRoots`. |
| `name` | string | No | Display name. Default: the folder name. |
| `id` | string | No | Vault ID. Default: the name or folder name in kebab case. |
| `bootstrap` | string | No | `auto` (default), `always` or `never`. |
| `installPlugin` | boolean | No | Install the Obsidian plugin into a new vault. Default `true`. |

| `bootstrap` | Empty or missing folder | Existing vault | Other non-empty folder |
| --- | --- | --- | --- |
| `auto` | Creates a vault | Registers it, adding a missing `schema.json` and type folders | Refused |
| `always` | Creates a vault | Refused | Refused |
| `never` | Registers only | Registers only | Registers only |

With `never`, nothing is written at registration, but the first tool that uses the vault can write setup files.

```json title="add_vault"
{ "path": "/Users/you/Obsidian/side-project", "installPlugin": false }
```

```json title="Response"
{
  "vault": "side-project",
  "mode": "created",
  "path": "/Users/you/Obsidian/side-project",
  "entitiesFolder": "entities",
  "archiveFolder": "archive",
  "archiveLayout": "by-type",
  "canvasFolder": "projects",
  "folders": [
    "archive",
    "entities/decisions",
    "entities/documents",
    "entities/features",
    "entities/milestones",
    "entities/stories",
    "entities/tasks"
  ]
}
```

`mode` is `created`, `adopted` or `registered`.

```text title="Error"
Error: Path /Users/you/Obsidian/my-blog is already registered as vault 'my-blog'.
```

A path outside `allowedRoots` is refused, and the message shows the entry to add to `mcp.json`.

## `remove_vault`

Removes a vault from the config. Its files are not touched.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | Yes | Vault ID. |

```json title="remove_vault"
{ "id": "side-project" }
```

```json title="Response"
{ "vault": "side-project", "removed": true }
```

Adding the same path again picks the vault up as you left it. A vault from `VAULT_PATH` or client roots can't be removed this way: unset the variable or the root.

## `list_workspaces`

Lists the document folders registered for a vault.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |

```json title="list_workspaces"
{ "vault": "my-project" }
```

```json title="Response"
{
  "vault": "my-project",
  "count": 1,
  "workspaces": {
    "handbook": {
      "path": "/Users/you/Obsidian/handbook",
      "description": "Company handbook"
    }
  }
}
```

## `add_workspace`

Gives a vault a named folder of documents that lives outside it.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `name` | string | Yes | Label without `/` or `\`. |
| `path` | string | Yes | Absolute folder path inside `allowedRoots`. |
| `description` | string | No | What is in it. |

```json title="add_workspace"
{
  "vault": "my-project",
  "name": "design-notes",
  "path": "/Users/you/Obsidian/design-notes",
  "description": "Design notes shared with other projects"
}
```

```json title="Response"
{
  "vault": "my-project",
  "name": "design-notes",
  "path": "/Users/you/Obsidian/design-notes",
  "description": "Design notes shared with other projects"
}
```

Workspace access is limited to `.md` and `.canvas` files. Use the name as `workspace` in [`read_docs`](documents.md#read_docs), [`update_doc`](documents.md#update_doc), [`list_files`](documents.md#list_files) and [`search_docs`](search.md#search_docs).

```text title="Error"
Error: Workspace 'handbook' already exists (path: /Users/you/Obsidian/handbook). No silent overwrite — remove_workspace it first if you want to repoint it.
```

## `remove_workspace`

Unregisters a folder. Its files are not touched.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | Yes | Vault ID. |
| `name` | string | Yes | Workspace name. |

```json title="remove_workspace"
{ "vault": "my-project", "name": "design-notes" }
```

```json title="Response"
{ "vault": "my-project", "name": "design-notes", "removed": true }
```
