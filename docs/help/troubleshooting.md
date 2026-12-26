# Troubleshooting

Find the message or symptom you see.

## Connecting

### The assistant doesn't list the tools

- Run `node --version`. You need 22 or later.
- Check that the config file is valid JSON and all paths are absolute.
- Restart the client completely. In Claude Code, run `/mcp`.
- Run the server by hand. It should print `Obsidian Unified MCP Server started`:

    ```bash
    npx -y @ostanlabs/canvas-project-manager
    ```

### "Path not within allowedRoots"

Apart from `VAULT_PATH` and folders your client shares, the server only opens folders that you have allowed by hand. The error names the config file and shows the entry to add. No restart is needed. See [Multiple vaults](../guides/multiple-vaults.md).

### "Global MCP config is corrupt"

`mcp.json` is missing `"version": 1`, or isn't valid. The message gives the file path and the cause. See [Configuration](../reference/configuration.md).

## Creating and updating

### "requires an explicit 'vault' argument"

Tools that change the vault always need its id, even if you have only one. Ask the assistant to call `list_vaults` and pass the id. To stop this recurring, add the [instructions block](../guides/working-with-ai.md) to your project.

### "Required field … is missing"

The server doesn't fill in defaults for required fields. Milestones and stories need `priority`, tasks need `goal`, documents need `doc_type`, and features need `user_story`, `tier` and `phase`.

### "Invalid status" or "does not match the schema"

Statuses must match exactly, including spaces: `In Progress`, not `InProgress`. Finished work is `Completed` for milestones, stories and tasks but `Complete` for features. See [Entity types](../reference/entity-types.md).

### An entity disappeared

Another entity of the same type and title was probably created after it. See [Same title overwrites the file](known-limitations.md#same-title-overwrites-the-file). If the vault is in Git or synced, restore the file from its history and give one of them a new title.

### My colons turned into dashes

The server replaces `:` with ` -` in titles and text fields to keep the YAML valid. Put longer text in the `body`, which is saved as written.

## Links

### A dependency shows on one side only

The server writes one side of each link. Ask the assistant to run `reconcile_relationships`. See [Relationships](../guides/relationships.md).

### A story or task lost its parent

**Project canvas: populate from vault** removes `parent` from an item that a sibling depends on. Set the parent again, and see [What Populate changes](../guides/relationships.md#what-populate-changes).

### A link I added is gone

There are two common causes:

- `reconcile_relationships` removed it because the target ID doesn't exist. Create the target first, then link to it.
- An update sent a nested `relationships` object, which [replaces all links](known-limitations.md#nested-relationships-replace-all-links).

## Searching

### Search fails with "ENOENT", or misses new notes

The search index is out of date. [Rebuild it](../guides/search.md#check-the-index).

## In Obsidian

### No "Project canvas" commands in the palette

- Open **Settings → Community plugins**. Turn off Restricted mode if it is on, and enable **Canvas Project Manager**.
- Check that the folder you opened as a vault contains `.obsidian/plugins/canvas-project-manager/`. If your project is a subfolder of a bigger vault, see the note in [Install](../start/install.md#3-open-the-vault-in-obsidian).

### The canvas is empty or out of date

Open the canvas file, then run **Project canvas: populate from vault**. If new stories or tasks don't appear, their parent probably already has a card, and Populate skips those. Fill a new, empty canvas to see more. See [Keep the canvas current](../guides/canvas.md#keep-the-canvas-current).

### Features are missing from the coverage view

See [Feature Coverage view needs `F-` file names](known-limitations.md#feature-coverage-view-needs-f-file-names).

## Still stuck?

[Open an issue](https://github.com/ostanlabs/obsidian_plugin/issues) with the tool call, the full error message and your version. `npm view @ostanlabs/canvas-project-manager version` shows the latest one.
