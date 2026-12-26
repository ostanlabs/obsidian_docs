# External docs (workspaces)

Let your assistant read and edit documentation that lives outside your vault, such as a repository's `docs/` folder. A workspace is a named pointer to one folder.

## Add a workspace

The folder must be under [`allowedRoots`](multiple-vaults.md#allow-a-folder), even if you use only `VAULT_PATH`.

```text
Add /Users/you/Obsidian/runbooks to my-project as a workspace called runbooks.
```

```json title="add_workspace"
{
  "vault": "my-project",
  "name": "runbooks",
  "path": "/Users/you/Obsidian/runbooks",
  "description": "Operations runbooks"
}
```

Workspaces belong to one vault and are saved in its `workspaces.json`. A name cannot contain `/` or `\`. To point a name somewhere else, remove it first.

```json title="list_workspaces"
{"vault": "my-project"}
```

## Read

```json title="list_files"
{"vault": "my-project", "workspace": "handbook", "recursive": true}
```

```json title="read_docs"
{"vault": "my-project", "workspace": "handbook", "path": "onboarding.md"}
```

## Search

```json title="search_docs"
{"vault": "my-project", "workspace": "handbook", "query": "staging"}
```

```json title="Response"
{
  "vault": "my-project",
  "workspace": "handbook",
  "mode": "keyword-scan",
  "total_results": 1,
  "results": [
    {
      "path": "onboarding.md",
      "excerpt": "# Onboarding\n\n## First day\n\nAsk for access to the staging environment.\n"
    }
  ]
}
```

The whole query must appear as written, ignoring case. Search for a short word or phrase, not a question. You get one excerpt per matching file.

## Write

```text
Add a first week checklist to the handbook workspace.
```

```json title="update_doc"
{
  "vault": "my-project",
  "workspace": "handbook",
  "path": "checklists/first-week.md",
  "content": "# First week\n\n- Get staging access\n- Read the on-call notes\n"
}
```

!!! warning
    `update_doc` replaces the whole file and has no append mode. To edit a file, ask the assistant to read it first and send back the complete text.

Missing parent folders are created.

## Remove

```json title="remove_workspace"
{"vault": "my-project", "name": "runbooks"}
```

This removes the pointer only. The folder and its files stay.

## Limits

- Reading, writing and searching work on `.md` and `.canvas` files only.
- Paths cannot leave the workspace folder, including through symlinks.
- `list_files` returns at most 100 files. `count` is the full number.
- Search scans at most 500 files and returns 10 results unless you set `top_k`.
- Workspace files are not indexed for meaning search, and items are not created from them.
