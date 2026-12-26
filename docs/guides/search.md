# Search

Find items by their fields or links, or find passages by meaning. This page tells you which search to ask for and how to fix a stale index.

## Which search to use

| You want | Tool |
|---|---|
| An item by title or id | `search_entities` |
| Everything with a status, type or workstream | `search_entities` |
| Children, parent or dependencies of an item | `search_entities` |
| Where something is explained in your notes | `search_docs` |
| A phrase in an external folder | `search_docs` with `workspace` |

## Find items

```json title="search_entities"
{"vault": "my-project", "query": "sign"}
```

`query` is a case-insensitive substring match on title, id and text fields such as `goal`. It does not search the body or lists.

```json title="search_entities"
{"vault": "my-project", "filters": {"type": ["task"], "status": ["Blocked"]}}
```

```json title="search_entities"
{"vault": "my-project", "from_id": "S-001", "direction": "down"}
```

`direction` is `down`, `up`, `siblings` or `dependencies`, and goes one level only. `depth` has no effect. When you pass `from_id` and `direction`, `query` is ignored.

You get up to 20 results unless you set `limit`. `total` counts the results returned, not all matches.

## Search your notes

```text
Search my-project for how email verification works.
```

```json title="search_docs"
{"vault": "my-project", "query": "how does email verification work", "top_k": 3}
```

```json title="Response"
{
  "vault": "my-project",
  "results": [
    {
      "doc_uri": "docs/api-spec.md",
      "heading_path": "API spec",
      "excerpt": "# API spec\n\n## Sign up\n\nPOST /signup creates an account and sends a verification email.\n",
      "excerpt_truncated": false,
      "content_length": 88,
      "allocated_budget": 88
    }
  ],
  "total_results": 1,
  "took_ms": 9,
  "budget_info": {
    "total_chars_returned": 88,
    "total_chars_available": 88,
    "budget_exhausted": false,
    "results_dropped_by_score": 2,
    "results_dropped_by_limit": 0
  }
}
```

It searches Markdown files across the vault, including plain notes and archived items. Excerpts can include frontmatter. You get 8 results by default and at most 50.

The first search downloads an embedding model, so it takes longer.

### Control how much text comes back

```json title="search_docs"
{
  "vault": "my-project",
  "query": "verification email",
  "excerpt_budget": {"total_chars": 4000, "max_per_result": 800}
}
```

| Setting | Allowed values |
|---|---|
| `total_chars` | 1000 or more |
| `min_per_result` | 100 or more |
| `max_per_result` | 200 to 20000 |

If `excerpt_truncated` is `true`, ask the assistant to open the file with `read_docs`.

### See scores

```json title="search_docs"
{"vault": "my-project", "query": "verification email", "include_scores": true}
```

Each result then has `score`, `vector_score` (meaning) and `bm25_score` (keywords). Use them to compare results within one search.

## Search a workspace

```json title="search_docs"
{"vault": "my-project", "workspace": "handbook", "query": "staging"}
```

This is a keyword scan, not a meaning search. See [workspaces](workspaces.md#search).

## Check the index

```json title="msrl_status"
{"vault": "my-project"}
```

Look at `state`, `snapshot_timestamp` and `stats.docs`.

The search index is loaded on the first `search_docs` or `msrl_status` call of a server session. From then on it follows file changes. It is saved in `.msrl/` inside the vault.

!!! warning
    Changes made before the index is loaded are not picked up. This includes edits while your client was closed and files your assistant moved before its first search. New files are missing from results, and a moved or deleted file makes search fail with `ENOENT: no such file or directory`.

To fix it, delete the `.msrl` folder in the vault, restart your client and search again. The index is rebuilt from your files. `rebuild_index` does not help here: it rescans items, not the search index.
