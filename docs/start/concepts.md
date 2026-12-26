# How it works

Everything lives in Markdown files. The MCP server and the Obsidian plugin both read and write those files, and neither needs the other to be running.

## Entities

An entity is one Markdown file with an ID, a type and a status in its frontmatter. The default schema has six types:

```mermaid
graph TD
    M[Milestone] -->|contains| S[Story]
    S -->|contains| T[Task]
    M -->|implements| F[Feature]
    S -->|implements| F
    D[Document] -->|documents| F
    C[Decision] -->|affects| D
```

You can change the types, statuses and links for each vault. See [Entity types](../reference/entity-types.md) and [Customize the schema](../guides/customize-schema.md).

## Files

- **The title becomes the file name.** "Buy a domain" is saved as `Buy_a_domain.md`. Two entities of the same type with the same title would share one file, and the second [overwrites the first](../help/known-limitations.md#same-title-overwrites-the-file).
- **The ID identifies the entity.** It stays the same when you rename the file, and changing the title doesn't rename the file.
- **The folder layout depends on how the vault was created.** With `VAULT_PATH`, type folders such as `milestones/` sit at the top level. Vaults created with `add_vault` keep them under `entities/`.

## Links have two sides

If a task depends on another, the first has `depends_on` and the second has the inverse, `blocks`. The MCP server writes only the side you give it. The other side is filled in when you either:

- ask the assistant to run [`reconcile_relationships`](../reference/tools/maintenance.md#reconcile_relationships), or
- run **Project canvas: reconcile all relationships** in Obsidian.

Reconcile after a round of changes, especially before you look for blockers. See [Relationships](../guides/relationships.md).

## Which part does what

| Job | MCP server | Obsidian plugin |
|---|---|---|
| Create and update entities | Yes | Yes |
| Check required fields and statuses on write | Yes, rejects bad values | Corrects common variants |
| Fill in inverse links | When asked | On Populate or Reconcile |
| Break circular dependencies | No | On Populate or Reconcile, for milestones and stories |
| Remove redundant dependencies | No | On Populate |
| Turn workstream aliases into one name (`dev` → `engineering`) | No, stores what you pass | When it reads and displays them |
| Follow your vault's `schema.json` | Yes | For canvas layout; link repair uses the default schema |
| Search by meaning | Yes | No |
| Lay out the canvas | No | Yes |
| Sync to Notion | No | Yes |

## Vaults

One server can serve many vaults. Tools that change something always need the `vault` id, even if you have only one, so an assistant can't write to the wrong project by default. Tools that only read can leave it out while a single vault is registered. See [Multiple vaults](../guides/multiple-vaults.md).
