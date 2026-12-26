# Install

Connect the MCP server to your assistant. The server then sets up the vault and installs the Obsidian plugin for you.

## What you need

- [Node.js](https://nodejs.org/) 22 or later. Check with `node --version`.
- [Obsidian](https://obsidian.md/).
- An MCP client, such as Claude Code, Claude Desktop or Cursor.
- An empty folder for the project, or an existing project folder.

## 1. Register the server

`VAULT_PATH` is the absolute path of the project folder: the one that holds, or will hold, `milestones/`, `stories/` and `tasks/`.

=== "Claude Code"

    ```bash
    claude mcp add obsidian-mcp \
      -e VAULT_PATH="/Users/you/Obsidian/My Project" \
      -- npx -y @ostanlabs/canvas-project-manager
    ```

=== "Claude Desktop"

    Add this to `claude_desktop_config.json`:

    ```json
    {
      "mcpServers": {
        "obsidian-mcp": {
          "command": "npx",
          "args": ["-y", "@ostanlabs/canvas-project-manager"],
          "env": { "VAULT_PATH": "/Users/you/Obsidian/My Project" }
        }
      }
    }
    ```

    The file is in `~/Library/Application Support/Claude/` on macOS and `%APPDATA%\Claude\` on Windows. Quit and reopen Claude Desktop afterwards.

=== "Cursor and other clients"

    Add a stdio server with the same `command`, `args` and `env` as in the Claude Desktop tab.

=== "From source"

    ```bash
    git clone https://github.com/ostanlabs/obsidian_plugin.git
    cd obsidian_plugin
    npm install
    npm run build
    ```

    Then register `node /absolute/path/to/obsidian_plugin/bin/mcp-server.mjs` in place of the `npx` command.

`VAULT_PATH` suits a single project. For several, leave it out and [register vaults](../guides/multiple-vaults.md) instead.

## 2. Check the connection

Ask your assistant:

```text
List my registered vaults.
```

It calls [`list_vaults`](../reference/tools/vaults.md#list_vaults) and lists your project. Folders that your client shares with servers can appear too. The project's **id** is the folder name in lowercase with dashes, so `My Project` becomes `my-project`. Tools that change the vault need this id every time.

The first connection also creates these in the project folder:

| Path | What it is |
|---|---|
| `schema.json` | Entity types, statuses and relationships for this vault |
| `projects/Project.canvas` | An empty project canvas |
| `.obsidian/plugins/canvas-project-manager/` | The Obsidian plugin, already enabled |
| `.obsidian/plugins/dataview/` | The Dataview plugin, which this plugin's views depend on. Skipped when offline. |

## 3. Open the vault in Obsidian

1. In Obsidian, choose **Open folder as vault** and pick the project folder.
2. If Obsidian asks whether you trust the author, choose to trust the vault and enable plugins.
3. Open the command palette and type `Project Canvas`. You should see the plugin's commands.

??? note "The project folder sits inside a bigger vault"
    Obsidian only loads plugins from the root of the vault you open. If `VAULT_PATH` points to a subfolder, install the plugin in the outer vault too:

    1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/ostanlabs/obsidian_plugin/releases).
    2. Put them in `<outer vault>/.obsidian/plugins/canvas-project-manager/`.
    3. Enable **Canvas Project Manager** under **Settings → Community plugins**.

## Update

- **npx:** restart your MCP client. If it keeps running an old version, use `@ostanlabs/canvas-project-manager@latest` in the command.
- **From source:** run `git pull`, `npm install` and `npm run build`, then reconnect the client. In Claude Code, use `/mcp`.

When the server first opens a vault, it upgrades an older copy of the plugin there. It never downgrades one and never touches your plugin settings. Reload Obsidian to pick up the new version.

Next: the [quick start](quick-start.md).
