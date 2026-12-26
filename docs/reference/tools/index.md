# MCP tools

Look up any of the 29 tools the server gives your assistant, with parameters, examples and responses. You usually just ask in plain language and the assistant picks the tool.

## All tools

"Vault argument" says whether you pass `vault`: **Required** always, **Optional** only while one vault is registered, **None** for tools that don't take it.

| Tool | What it does | Vault argument | Writes? |
| --- | --- | --- | --- |
| **Entities** | | | |
| [`create_entity`](entities.md#create_entity) | Create one entity | Required | Yes |
| [`get_entity`](entities.md#get_entity) | Read one entity by ID | Optional | No |
| [`update_entity`](entities.md#update_entity) | Change fields, links or body | Required | Yes |
| [`list_entities`](entities.md#list_entities) | List entities, optionally by type | Optional | No |
| [`entities`](entities.md#entities) | Fetch or change several at once | Required | Yes (`batch`) |
| **Search** | | | |
| [`search_entities`](search.md#search_entities) | Find, filter and walk entities | Optional | No |
| [`search_docs`](search.md#search_docs) | Search the text of documents | Optional | No |
| [`msrl_status`](search.md#msrl_status) | Check the search index | Optional | No |
| **Analysis** | | | |
| [`get_project_overview`](analysis.md#get_project_overview) | Counts by type and status | Optional | No |
| [`analyze_project_state`](analysis.md#analyze_project_state) | Blockers and suggestions | Optional | No |
| [`get_feature_coverage`](analysis.md#get_feature_coverage) | Which features are built and documented | Optional | No |
| [`validate_project`](analysis.md#validate_project) | Rule violations and advisories | Optional | No |
| **Maintenance** | | | |
| [`reconcile_relationships`](maintenance.md#reconcile_relationships) | Write the missing side of links | Required | Yes |
| [`rebuild_index`](maintenance.md#rebuild_index) | Re-scan the vault files | Required | No |
| [`cleanup_completed`](maintenance.md#cleanup_completed) | Archive finished stories | Required | Yes |
| **Documents and files** | | | |
| [`read_docs`](documents.md#read_docs) | Read a file | Optional | No |
| [`update_doc`](documents.md#update_doc) | Write a whole file | Required | Yes |
| [`list_files`](documents.md#list_files) | List files in a folder | Optional | No |
| [`manage_documents`](documents.md#manage_documents) | Decision history and freshness | Required | No |
| **Schema** | | | |
| [`get_schema`](schema.md#get_schema) | Read the active schema | Optional | No |
| [`set_schema`](schema.md#set_schema) | Change the schema | Required | Yes |
| [`get_schema_designer`](schema.md#get_schema_designer) | Get an HTML relationship editor | Optional | No |
| [`reconcile_vault`](schema.md#reconcile_vault) | Apply a hand-edited `schema.json` | Required | Yes |
| **Vaults and workspaces** | | | |
| [`list_vaults`](vaults.md#list_vaults) | List registered vaults | None | No |
| [`add_vault`](vaults.md#add_vault) | Create or register a vault | None | Yes |
| [`remove_vault`](vaults.md#remove_vault) | Unregister a vault | None | Yes (config only) |
| [`list_workspaces`](vaults.md#list_workspaces) | List external doc folders | Optional | No |
| [`add_workspace`](vaults.md#add_workspace) | Register an external doc folder | Required | Yes |
| [`remove_workspace`](vaults.md#remove_workspace) | Unregister a folder | Required | Yes |

The first time the server uses a vault it can write its own setup files there, even for a read-only tool. See [How it works](../../start/concepts.md).

## Conventions

### The `vault` argument

`vault` is a vault ID from [`list_vaults`](vaults.md#list_vaults). Tools marked Required need it even when you have only one vault. Optional ones need it as soon as a second vault is registered. Most results name the vault they used. See [Multiple vaults](../../guides/multiple-vaults.md).

### Exact values

Statuses are case-sensitive and depend on the entity type: `In Progress`, not `in_progress` or `in progress`. Creating an entity also fails if a required field is missing. Both lists are in [Entity types](../entity-types.md).

### Titles become file names

A new entity is saved in a file named after its title, such as `User_login.md`. The ID lives in the frontmatter. Colons in titles and short text fields become ` -`. The body is left as you wrote it.

!!! warning
    Creating a second entity of the same type with the same title overwrites the first. See [Known limitations](../../help/known-limitations.md).

### What errors look like

A failed call returns a short text message that the assistant can read and act on.

```text title="Error"
Error: create_entity requires an explicit 'vault' argument — mutating tools never default to a vault. Call list_vaults to see the registered vault ids.
```

```text title="Error"
Validation failed:
- goal: Required field "goal" is missing
```

## Which tool do I use?

| You want to | Use |
| --- | --- |
| Add one item | [`create_entity`](entities.md#create_entity) |
| Add or change several linked items | [`entities`](entities.md#entities) |
| Open an item you know the ID of | [`get_entity`](entities.md#get_entity) |
| Find items by words, status or parent | [`search_entities`](search.md#search_entities) |
| Find a passage in your notes | [`search_docs`](search.md#search_docs) |
| See where the project stands | [`get_project_overview`](analysis.md#get_project_overview) |
| See what is stuck | [`analyze_project_state`](analysis.md#analyze_project_state) |
| Check for missing parents or bad links | [`validate_project`](analysis.md#validate_project) |
| Fill in the other side of new links | [`reconcile_relationships`](maintenance.md#reconcile_relationships) |
| Add another project | [`add_vault`](vaults.md#add_vault) |
