---
title: Home
hide:
  - navigation
  - toc
---

# Manage projects by talking to your AI assistant

Plan milestones, stories, tasks and decisions in conversation. They are stored as Markdown files in your Obsidian vault, where a canvas shows how they fit together.

[Install](start/install.md){ .md-button .md-button--primary }
[Quick start](start/quick-start.md){ .md-button }

```mermaid
graph LR
    A[You] -->|ask| B[AI assistant]
    B -->|MCP server| C[(Markdown files in your vault)]
    C -->|Obsidian plugin| D[Project canvas]
    D -->|review| A
```

One npm package contains both parts:

- **The MCP server** gives Claude Code, Claude Desktop, Cursor and other MCP clients 29 tools to create, link, search and check project entities.
- **The Obsidian plugin**, Canvas Project Manager, lays those entities out on a canvas and keeps their links consistent.

## Find what you need

<div class="grid cards" markdown>

- :material-robot-outline: **Use it with your assistant**

    Prompts for planning, tracking and review, and an instructions block to paste into your project.

    [Working with your assistant](guides/working-with-ai.md)

- :material-view-dashboard-outline: **See it in Obsidian**

    Fill the canvas, read the layout, and move between related notes.

    [Project canvas](guides/canvas.md)

- :material-tools: **Look up a tool**

    Parameters, tested examples and real responses for every MCP tool.

    [MCP tools](reference/tools/index.md)

- :material-shape-outline: **Look up a field or status**

    What each entity type requires, and which types can link to which.

    [Entity types](reference/entity-types.md)

- :material-folder-multiple-outline: **Run several projects**

    Serve any number of vaults from one server.

    [Multiple vaults](guides/multiple-vaults.md)

- :material-lifebuoy: **Fix a problem**

    Error messages and what to do about them.

    [Troubleshooting](help/troubleshooting.md)

</div>

!!! info "These docs describe version 2.0.2"
    Read [Known limitations](help/known-limitations.md) before you rely on batch rollback or reuse titles. Coming from 1.x? See [What's new](help/whats-new.md).

The project is MIT licensed. Report problems on [GitHub Issues](https://github.com/ostanlabs/obsidian_plugin/issues).
