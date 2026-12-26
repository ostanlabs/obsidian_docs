# Configuration

Look up how to configure the MCP server, the files it keeps, and the settings of the Obsidian plugin.

## Client configuration

The server runs over stdio and needs Node 22 or later.

=== "Claude Code"

    ```bash
    claude mcp add obsidian-mcp \
      -e VAULT_PATH="/Users/you/Obsidian/my-project" \
      -- npx -y @ostanlabs/canvas-project-manager
    ```

=== "Claude Desktop, Cursor"

    Add this to the client's MCP configuration file:

    ```json
    {
      "mcpServers": {
        "obsidian-mcp": {
          "command": "npx",
          "args": ["-y", "@ostanlabs/canvas-project-manager"],
          "env": { "VAULT_PATH": "/Users/you/Obsidian/my-project" }
        }
      }
    }
    ```

See [Install](../start/install.md) for the full steps.

## Environment variables

| Variable | Default | Effect |
| --- | --- | --- |
| `VAULT_PATH` | unset | Adds one vault without registering it. Its ID is the folder name in kebab case, such as `my-project`. Type folders are at the top level. |
| `MCP_SKIP_DATAVIEW` | unset | Set to `1` to stop the server downloading and enabling the Dataview plugin. |
| `OBSIDIAN_CONFIG_DIR` | `.obsidian` | Set it if your vault uses a renamed config folder. |
| `XDG_CONFIG_HOME` | `~/.config` | Base folder for `ostanlabs/mcp.json`. |
| `APPDATA` | set by Windows | Base folder for `ostanlabs\mcp.json` on Windows when `XDG_CONFIG_HOME` is unset. |
| `DEBUG` | unset | Any value logs notes that could not be parsed to stderr. |

If your MCP client shares workspace folders with servers (MCP roots), each of those folders is also added as a vault for that session. With more than one vault, most calls need `vault`. See [Multiple vaults](../guides/multiple-vaults.md).

## mcp.json

Registered vaults are stored in `~/.config/ostanlabs/mcp.json`. The server re-reads it on each call, so you do not need to restart it.

```json
{
  "version": 1,
  "allowedRoots": ["/Users/you/Obsidian"],
  "vaults": [
    {
      "id": "my-project",
      "name": "my-project",
      "path": "/Users/you/Obsidian/my-project",
      "entitiesFolder": "",
      "archiveFolder": "archive",
      "archiveLayout": "by-type",
      "canvasFolder": "projects"
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `version` | yes | Must be `1`. |
| `allowedRoots` | yes | Folders under which vaults and workspaces may be added. Empty allows nothing. |
| `vaults` | yes | List of registered vaults; may be empty. |
| `vaults[].id` | yes | Unique ID used as `vault` in tool calls. |
| `vaults[].path` | yes | Vault folder. |
| `vaults[].name` | no | Display name; defaults to the ID. |
| `vaults[].entitiesFolder` | no | Parent of the type folders. Default `""` (top level). |
| `vaults[].archiveFolder` | no | Default `archive`. |
| `vaults[].archiveLayout` | no | `by-type` (default) or `quarterly`. Recorded from the detected layout; it does not change where this version archives. |
| `vaults[].canvasFolder` | no | Default `projects`. |

`allowedRoots` can only be changed by editing the file. No tool can widen it. The `ostanlabs` config folder itself, and any folder containing it, cannot be added.

Before writing the file, the server saves the previous version as `mcp.json.bak`. It uses `mcp.json.lock` while writing. A file that is not valid stops tool calls with an error instead of being treated as empty.

## Files in a vault

| Path | Written when | Purpose |
| --- | --- | --- |
| `schema.json` | first use | Entity types, relationships and settings. |
| `.mcp-applied-schema.json` | new vault from `add_vault`, or a schema change is applied | Baseline for `reconcile_vault`. |
| `projects/Project.canvas` or `<name>.canvas` | first use, if missing | Default canvas. |
| `workspaces.json` | new vault from `add_vault`, or workspace changes | External document folders. |
| `.obsidian/plugins/canvas-project-manager/` | `VAULT_PATH` startup or new vault | The plugin, also added to `community-plugins.json`. An older copy is upgraded. |
| `.obsidian/plugins/dataview/` | same, if online | Dataview. An installed copy is left as is. |
| `.msrl/` | first semantic search | Search index. |

Pass `installPlugin: false` to `add_vault` to skip the plugins for a new vault. The embedding model for search is stored outside the vault, in `~/.msrl/models/`.

The plugin adds its own files when it loads: `snippets/canvas-project-manager.css` in the config folder and `canvas-entity-template.md` in the template folder.

## schema.json settings

| Setting | Default | Effect |
| --- | --- | --- |
| `idPadding` | `3` | Minimum digits in new IDs. |
| `filenamePattern` | `{title}` | File names for new entities. |
| `filenameCase` | `preserve` | `preserve` or `snake`. |
| `defaultCanvas` | `projects/Project.canvas` | Canvas the server creates if missing. Must end in `.canvas`. New `add_vault` vaults use `<name>.canvas`. |
| `overlapPriorityOrder` | milestone, story, task, decision, document, feature | Which cards stay put when Reposition finds overlaps. |
| `archiveLayout` | `by-type` | Recorded only. |

To change the schema, see [Customize the schema](../guides/customize-schema.md). The plugin uses `schema.json` for positioning, but its reconcile, navigation and status handling follow the default schema.

## workspaces.json

A map from workspace name to folder, at the vault root:

```json
{
  "handbook": {
    "path": "/Users/you/Obsidian/handbook",
    "description": "Team handbook"
  }
}
```

`path` is required and `description` is optional. Manage it with the tools described in [External docs](../guides/workspaces.md).

## Plugin settings

Open **Settings → Community plugins → Canvas Project Manager**. Settings are stored per vault in the plugin's `data.json`.

### Basics

| Setting | Default | Effect |
| --- | --- | --- |
| Notes base folder | `Projects` | No effect on card conversion, which uses the type folders below. |
| Infer base folder from canvas location | on | Same: no effect on card conversion. |

### Templates

| Setting | Default | Effect |
| --- | --- | --- |
| Use template folder | off | Shows the next setting. The conversion dialog offers no template choice. |
| Template folder | `Templates` | Where `canvas-entity-template.md` lives. |
| Regenerate default templates | button | Overwrites the default template. |

### ID generation, effort and display

| Setting | Default | Effect |
| --- | --- | --- |
| ID zero-padding length | `3` | Used only by the fallback ID generator. New IDs normally follow the default schema. |
| Effort options | Business, Infra, Engineering, Research | Choices in the conversion dialog and in a new Notion database. |
| Default effort | `Engineering` | Preselected effort. |
| Show ID on cards | on | Saved on converted cards; no visible effect in 2.0.2. |
| Effort color map | Business:6, Infra:4, Engineering:3, Research:2 | Color of converted cards. Also used by Populate for notes with an `effort` field. |
| In progress color | `1` (red) | Card color for plugin-created notes with `inProgress: true`. |

Color numbers: 1 red, 2 orange, 3 yellow, 4 green, 5 cyan, 6 purple.

### Notion integration

Only **Enable Notion sync** shows until you turn it on. Read [Notion sync](../guides/notion-sync.md) before you do.

| Setting | Default | Effect |
| --- | --- | --- |
| Enable Notion sync | off | Turns the integration on. |
| Integration token | empty | Notion internal integration token, stored in plain text. |
| Parent page ID | empty | Page that will contain the database. |
| Database name | `Obsidian Canvas Items` | Name of the database to create. |
| Database ID | empty | Filled by initialization. |
| Initialize Notion database | button | Creates the database. |
| Sync on note creation | on | Pushes converted items. |
| Sync on demand only | off | Stops automatic pushes and reading from Notion. |
| Auto-sync on md file change | on | Pushes edits to plugin-created notes. |

### Entity navigator

| Setting | Default | Effect |
| --- | --- | --- |
| Show dataview warning | on | Notice at startup if Dataview is missing. |
| Open behavior | New tabs | New tabs, Horizontal split or Vertical split. |
| Milestones folder | `milestones` | Where converted notes of this type would go. |
| Stories folder | `stories` | Same. |
| Tasks folder | `tasks` | Where converted cards are saved. |
| Decisions folder | `decisions` | Same as Milestones folder. |
| Documents folder | `documents` | Same as Milestones folder. |
| Features folder | `features` | Also limits the list in **Link to feature...**. |

Folder paths are relative to the Obsidian vault root. In a vault with types under `entities/`, add that prefix.

### Developer

| Setting | Default | Effect |
| --- | --- | --- |
| Debug mode | off | Prints debug logs to the developer console. |
