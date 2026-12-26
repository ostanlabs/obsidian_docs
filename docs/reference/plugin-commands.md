# Plugin commands

Look up the Obsidian commands and menu entries of Canvas Project Manager.

## Command palette

There are eight commands and no default hotkeys. Obsidian lists them after the plugin name, and you can assign hotkeys under **Settings → Hotkeys**. IDs are prefixed with `canvas-project-manager:`.

| Command | ID | What it does | Side effects |
| --- | --- | --- | --- |
| Project canvas: populate from vault | `populate-canvas-from-vault` | Adds cards and arrows for entity notes. Needs an open canvas. | Edits and can move notes, removes cards, writes `operation-log.txt`. Read [Project canvas](../guides/canvas.md#populate-the-canvas) first. |
| Project canvas: reposition nodes (v4 algorithm) | `reposition-canvas-nodes` | Lays out the cards on the open canvas. | Moves and resizes cards, writes `positioning-verbose-<timestamp>.log`. |
| Project canvas: reconcile all relationships | `reconcile-relationships` | Writes the missing side of relationships across the vault. | Edits notes: removes links to missing entities, breaks dependency loops between milestones or stories, replaces colons in some text fields. Writes `operation-log.txt`. |
| Project canvas: search entity on canvas | `search-entity-on-canvas` | Finds a card by ID or title and zooms to it. | None. |
| Project canvas: focus on in progress | `focus-in-progress` | Selects and zooms to in-progress milestones, stories and tasks. | None. |
| Project canvas: open feature coverage | `open-feature-coverage` | Opens the [feature coverage view](../guides/feature-coverage.md). | None. |
| Project canvas: sync all canvas notes to Notion | `sync-canvas-notes-to-notion` | Pushes eligible cards on the open canvas. See [Notion sync](../guides/notion-sync.md). | Creates or updates Notion pages, writes `notion_page_id` into notes. |
| Project canvas: regenerate templates | `regenerate-templates` | Rewrites `canvas-entity-template.md` in the template folder. | Overwrites your changes to that file. |

The plugin clears `operation-log.txt` when it loads, so copy it if you need it.

## Editor menu

Right-click while editing a Markdown note.

- **Convert to structured item** turns the note into a task with a new ID. Do not use it on a note that is already an entity.
- Entity notes also get the items listed in [Navigate between entities](../guides/navigation.md).

## Canvas cards

| Card | Entry | What it does |
| --- | --- | --- |
| Text card | **Convert** button, also in the card's toolbar and menu | Creates a task note from the card. |
| Entity note card | **Open** in the card's toolbar | Opens the note. |

## Canvas header

| Button | What it does |
| --- | --- |
| **M**, **S**, **T**, **De**, **Do**, **F** | Show or hide a type. |
| **⊘** / **⊕** | Hide or show all types. |
| Magnifier | Find a card. |

The file explorer menu for `.canvas` files has no plugin entries.
