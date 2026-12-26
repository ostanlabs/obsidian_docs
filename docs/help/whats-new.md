# What's new

The changes that affect how you use the MCP server and the plugin. The [full changelog](https://github.com/ostanlabs/obsidian_plugin/blob/main/CHANGELOG.md) has the details.

## 2.0.2

September 2026

- Prose is saved in the Markdown body, not in frontmatter. `create_entity` has a `body` argument.
- `content` on documents and features goes to the body too. Older files are fixed the next time they are written.

## 2.0.1

September 2026

- When a path is refused, the error names the config file and shows the `allowedRoots` entry to add.

## 2.0

July 2026

- One server can manage [many vaults](../guides/multiple-vaults.md). New tools: `list_vaults`, `add_vault`, `remove_vault`, `list_workspaces`, `add_workspace`, `remove_workspace` and `reconcile_vault`.
- `set_schema` can preview a change with `dryRun`. When you remove an entity type, its entities are archived, not deleted.
- `cleanup_completed` moves files to the archive. Before, it left the originals behind.

!!! warning "If you are upgrading from 1.x"
    - Pass `vault` to every tool that changes something, including `entities` and `manage_documents`. This applies with a single vault too.
    - Update prompts and saved instructions that call these tools without `vault`.
    - `VAULT_PATH` still works. You don't need to change your client config.

## 1.9

July 2026

- Validation rules, including the suggested limits on links, come from the vault's `schema.json`.
- The server installs the Obsidian plugin and creates the first canvas. You no longer copy files by hand.
- Tool descriptions list your own entity types, and clients are told when the schema changes.

## 1.8.99

July 2026

This release has no entry in the changelog.

- The server runs with `npx`, without a clone or a build.
- The older packages `@ostanlabs/obsidian-mcp` and `obsidian-accomplishments-mcp` are no longer supported.
