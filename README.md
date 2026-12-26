# Obsidian AI Project Management docs

Source of <https://pmi.ostanlabs.ai>, the documentation for the
[Canvas Project Manager plugin and its bundled MCP server](https://github.com/ostanlabs/obsidian_plugin).

## Structure

| Folder | Content |
|---|---|
| `docs/start/` | Install, quick start, how it works |
| `docs/guides/` | Tasks, with the assistant and in Obsidian |
| `docs/reference/` | MCP tools, entity types, configuration, plugin commands |
| `docs/help/` | Troubleshooting, known limitations, what's new |

Each fact has one home, and other pages link to it. Behaviour that is a bug goes in `docs/help/known-limitations.md`.

Every MCP call example is a `json` fence whose title is the tool name and whose body is exactly the tool's arguments.

## Preview

```bash
pip install -r requirements-docs.txt
mkdocs serve            # http://127.0.0.1:8000
mkdocs build --strict   # what Netlify runs; fails on broken links
```

Netlify deploys every push to `main`. Add `[skip netlify]` to a commit message to skip a build.

`netlify.toml` redirects the page addresses used before the 2.0 restructure.
