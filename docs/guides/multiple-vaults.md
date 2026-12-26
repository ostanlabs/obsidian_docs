# Multiple vaults

Manage several projects from one server, each in its own Obsidian vault. You allow a folder once, then add vaults by asking your assistant.

## Allow a folder

The server can add vaults and workspaces only under folders you list in `allowedRoots`. By default the list is empty. Edit `~/.config/ostanlabs/mcp.json` yourself:

```json
{
  "version": 1,
  "allowedRoots": ["/Users/you/Obsidian"],
  "vaults": []
}
```

No tool can change this list. The file is read on every call, so you do not need to restart. See [configuration](../reference/configuration.md) for other locations and the full format.

## Add a vault

```text
Create a vault at /Users/you/Obsidian/side-project and add it.
```

```json title="add_vault"
{"path": "/Users/you/Obsidian/side-project", "name": "side-project"}
```

What happens depends on what is in the folder:

| Folder | `mode` in the result | What is written |
|---|---|---|
| Missing or empty (hidden files ignored) | `created` | `schema.json`, type folders under `entities/`, `archive/`, `workspaces.json`, `<name>.canvas`, the plugin and Dataview |
| Already a project vault | `adopted` | `schema.json` and type folders, only if missing |
| Other non-empty folder | refused | Nothing |

A project vault is a folder with a valid `schema.json`, type folders such as `tasks/`, or notes with `id` and `type` frontmatter.

Set `installPlugin` to `false` to skip the plugin. An adopted vault does not get the plugin or a canvas from `add_vault`; see [install](../start/install.md).

```text title="Error"
Error: /Users/you/Obsidian/notes does not look like a vault (no schema.json, no recognizable type folders, no entity frontmatter) and is not empty. Refusing to adopt — pass bootstrap:"never" to force-register it as-is.
```

## Register without writing files

```json title="add_vault"
{"path": "/Users/you/Obsidian/reference-notes", "bootstrap": "never"}
```

Nothing is written when you register. The first vault tool you run against it creates `schema.json`.

`bootstrap: "always"` scaffolds a new vault and refuses a folder that has content.

## Vault ids

```json title="list_vaults"
{}
```

The id is the kebab-case form of `id`, `name` or the folder name, in that order: `My Cool Vault` becomes `my-cool-vault`. A repeated name gets `-2`, `-3` and so on. Tools accept the id or the vault name.

If you pass an `id` that is already taken, the call fails. An empty folder may already have been scaffolded by then. Run `add_vault` again with another id.

With more than one vault registered, every vault tool needs `vault`. Name the project in your prompt:

```text
In my-blog, list the tasks in progress.
```

```json title="search_entities"
{"vault": "my-blog", "filters": {"type": ["task"], "status": ["In Progress"]}}
```

## Folder layouts

| How the vault was added | Type folders | Default canvas |
|---|---|---|
| `add_vault` on an empty folder | `entities/<type folder>/` | `<name>.canvas` at the root |
| `VAULT_PATH` or client roots | top level | `projects/Project.canvas` |
| `add_vault` on an existing vault | where they were found | unchanged |

## VAULT_PATH and client roots

A folder in `VAULT_PATH` is added as a vault for that session. So are folders your client shares as MCP roots. Neither is saved to `mcp.json`, and `list_vaults` marks them `"transient": true`.

If your client shares your code repository as a root, it appears in the list too. Do not run vault tools against it, or the server writes `schema.json` there.

## Remove a vault

```json title="remove_vault"
{"id": "side-project"}
```

This only removes the entry from `mcp.json`. Your files stay. You cannot remove a transient vault this way: unset `VAULT_PATH` or stop sharing the root.
