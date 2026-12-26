# Search tools

Find entities by words, status or position in the hierarchy, and find passages in your notes. For task-based advice see [Search](../../guides/search.md).

## `search_entities`

Searches, filters or walks your entities.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `query` | string | No | Text to find in IDs, titles and text fields. It doesn't search bodies. |
| `from_id` | string | No | Start here. Use with `direction`. |
| `direction` | string | No | `down` (direct children), `up` (parent), `siblings` (same parent) or `dependencies` (what it depends on). |
| `filters.type` | string[] | No | Entity types. |
| `filters.status` | string[] | No | Exact statuses. |
| `filters.workstream` | string[] | No | Exact workstream names. |
| `filters.archived` | boolean | No | Include archived entities when searching or listing. Default `false`. |
| `limit` | number | No | Most results to return. Default 20. |
| `depth` | number | No | Accepted but ignored. You get one level. |

With `from_id` and `direction` it walks. Otherwise with `query` it searches. With neither it lists. Filters apply in all three.

```json title="search_entities"
{ "vault": "my-project", "query": "login" }
```

```json title="search_entities"
{
  "vault": "my-project",
  "filters": { "type": ["task"], "status": ["Blocked"] }
}
```

```json title="search_entities"
{ "vault": "my-project", "from_id": "M-001", "direction": "down" }
```

```json title="Response"
{
  "vault": "my-project",
  "total": 2,
  "results": [
    {
      "id": "S-002",
      "type": "story",
      "title": "Billing page",
      "status": "Not Started",
      "workstream": "engineering",
      "parent": "M-001"
    },
    {
      "id": "S-001",
      "type": "story",
      "title": "User login",
      "status": "In Progress",
      "workstream": "engineering",
      "parent": "M-001"
    }
  ]
}
```

`total` is the number of results returned, so it never exceeds `limit`. A misspelled status gives an empty result, not an error.

## `search_docs`

Searches the text of the notes in your vault by meaning and by keyword.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |
| `query` | string | Yes | What you are looking for. |
| `top_k` | number | No | Number of results, 1 to 50. Default 8. |
| `min_score` | number | No | Drop weaker matches. Default and lowest value 0.2. |
| `excerpt_budget` | object | No | `total_chars`, `min_per_result`, `max_per_result`: how much text comes back. |
| `max_excerpt_chars` | number | No | Deprecated. Use `excerpt_budget.max_per_result`. |
| `filters.doc_uri_prefix` | string | No | Only paths starting with this, such as `docs/`. |
| `filters.doc_uris` | string[] | No | Only these paths. |
| `filters.heading_path_contains` | string | No | Only sections whose heading path contains this. |
| `include_scores` | boolean | No | Add `score`, `vector_score` and `bm25_score`. |
| `workspace` | string | No | Search a [workspace](vaults.md#add_workspace) instead of the vault. |

The first use downloads the embedding model, so it needs a network connection and takes longer.

```json title="search_docs"
{
  "vault": "my-project",
  "query": "rate limits",
  "top_k": 3,
  "filters": { "doc_uri_prefix": "docs/" },
  "include_scores": true
}
```

```json title="Response"
{
  "vault": "my-project",
  "results": [
    {
      "doc_uri": "docs/api-spec.md",
      "heading_path": "API spec",
      "excerpt": "# API spec\n\n## Authentication\n\nSend a bearer token in the Authorization header.\n\n## Rate limits\n\n100 requests per minute.\n",
      "excerpt_truncated": false,
      "content_length": 122,
      "allocated_budget": 122,
      "score": 0.5577,
      "vector_score": 0.4437,
      "bm25_score": 0.8238
    }
  ],
  "total_results": 1,
  "took_ms": 6,
  "budget_info": {
    "total_chars_returned": 122,
    "total_chars_available": 122,
    "budget_exhausted": false,
    "results_dropped_by_score": 0,
    "results_dropped_by_limit": 0
  }
}
```

Entity files are searched too, so an excerpt can contain frontmatter.

### Search a workspace

With `workspace`, the search is a plain, case-insensitive match of the whole `query` string. It returns the first match in each `.md` or `.canvas` file. The other search options don't apply, apart from `top_k`.

```json title="search_docs"
{ "vault": "my-project", "workspace": "handbook", "query": "laptop" }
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
      "excerpt": "# Onboarding\n\nNew hires get a laptop on day one. Read the API guide first.\n"
    }
  ]
}
```

```text title="Error"
Error: Invalid argument 'topK': Must be between 1 and 50
```

## `msrl_status`

Reports whether the document search index is ready and how big it is.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `vault` | string | With several vaults | Vault ID. |

```json title="msrl_status"
{ "vault": "my-project" }
```

```json title="Response"
{
  "vault": "my-project",
  "state": "ready",
  "snapshot_id": "my4zobw0-d9524c83",
  "snapshot_timestamp": "2026-12-26T22:26:35.952Z",
  "stats": { "docs": 22, "nodes": 33, "leaves": 33, "shards": 0 },
  "watcher": { "enabled": true, "debounce_ms": 2000 }
}
```

`state` can also be `building` (with `build_progress`) or `error`. The watcher picks up file changes after a short delay.
