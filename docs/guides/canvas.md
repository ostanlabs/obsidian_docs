# Project canvas

Use an Obsidian canvas to see your milestones, stories, tasks and decisions as connected cards. This page shows how to fill the canvas, read it, and keep it current while your assistant changes the project.

## Open or create a project canvas

In Obsidian, open the folder your MCP server uses as the vault. The server creates an empty canvas for you:

| How the vault was set up | Canvas |
| --- | --- |
| `VAULT_PATH` | `projects/Project.canvas` |
| `add_vault`, new vault | `<vault name>.canvas` at the vault root |

Any canvas works. Create one in Obsidian if you want a second view.

Where the canvas lives matters in these cases:

- Populate reads entity notes from the whole Obsidian vault, wherever the canvas is. It finds both `tasks/` and `entities/tasks/` layouts.
- Populate moves archived notes only if they are inside the canvas's own folder. With `projects/Project.canvas`, notes in `tasks/` or `entities/tasks/` are not moved. A canvas at the vault root covers everything.
- Reposition uses the `schema.json` in the canvas's folder or the nearest folder above it.

## Populate the canvas

Open the canvas, then run **Project canvas: populate from vault** from the command palette.

!!! warning "Populate changes files, not only the canvas"
    Back up the vault or commit it to git first.

It adds a card for each entity note it can place, with arrows for parents, dependencies and other links. It also does the following.

| Step | What changes |
| --- | --- |
| Cascade archive | A note whose `parent` is inside an `archive/` folder is moved to `archive/<target_quarter>/<type>s/` at the vault root. Without `target_quarter` it uses `2026-Q1`. Stories go to a folder named `storys`. |
| Reconcile | Writes the missing side of relationships into notes. |
| Simplify | Removes `depends_on`, `children` and `implemented_by` entries that are already implied through another link. A task or story that a sibling depends on [loses its `parent`](relationships.md#what-populate-changes). |
| Break cycles | Removes `depends_on` entries that form a loop between milestones or between stories. |
| Clean up | Removes links to entities that do not exist (a missing `parent` is kept), turns a `parent` list into a single value, and replaces colons in some text fields. |
| Reposition | Moves and resizes the note cards. |
| Archived notes | Moves notes with `archived: true` or `status: archived` into `archive/<type folder>/` inside the canvas's folder. Removes their cards, and cards whose file is missing. |

It writes `operation-log.txt` at the vault root.

!!! warning "Removed cards can trash notes"
    A note you created from a canvas card is tied to that canvas. When its card disappears from the canvas, because you delete it or because Populate removes it as archived, the plugin moves the note to the trash. Notes your assistant created are not tied to a canvas and stay where they are.

If Populate finds no note to add, it stops with "No new entities found to add to canvas". The cascade, reconcile, simplify and cycle steps have already run by then. It does not reposition or clean up archived cards.

## Keep the canvas current

The canvas does not add cards by itself. After your assistant creates entities, Populate adds:

- new milestones and everything under them
- new items with no `parent`, such as features, decisions and documents

!!! warning "New stories and tasks under existing items are skipped"
    Populate does not add a note whose `parent` already has a card. It gives no error.

To see more, create a new, empty canvas and run Populate on it. It still skips an item if its chain of parents doesn't lead to a milestone. You can also drag a note from the file explorer onto your old canvas, but no arrow is drawn for it at that moment.

To have the missing sides of relationships written without touching the canvas, ask your assistant:

```text
Reconcile the relationships in my-project.
```

```json title="reconcile_relationships"
{ "vault": "my-project" }
```

Card colors and borders are re-read when you switch to the canvas or change the window layout. See [Styling](styling.md).

## Reposition the cards

Run **Project canvas: reposition nodes (v4 algorithm)**. It moves every entity card, resizes it to a standard size, and redraws which side each arrow leaves from. It adds and removes nothing. Your manual arrangement is lost. Each run writes a `positioning-verbose-<timestamp>.log` file at the vault root.

## Read the layout

- **Lanes.** Milestones sit in horizontal rows, one row per workstream.
- **Containment.** A child sits to the left of and above its parent: stories by their milestone, tasks by their story. Features are grouped with the milestone or story that implements them, documents with the feature they document, and decisions with the document they affect.
- **Dependencies.** What must happen first is placed to the left. Arrows run from the prerequisite to the item that depends on it.
- **Parents.** Arrows run from child to parent.
- **Loose items.** Items with no usable links are gathered below the lanes.

## Show and hide types

The canvas header has the buttons **M**, **S**, **T**, **De**, **Do** and **F** for milestones, stories, tasks, decisions, documents and features. Hiding a type also hides its arrows. The **⊘** button hides or shows all of them. Nothing is deleted, and the choice is not saved after Obsidian restarts.

## Find and focus

- **Find.** Click the magnifier in the header, or run **Project canvas: search entity on canvas**. Type part of an ID or title, then press ++enter++ or click a result to zoom to it.
- **Focus.** Run **Project canvas: focus on in progress** to select and zoom to the milestones, stories and tasks whose status is In Progress.

Both only see cards on the open canvas.

## Create items on the canvas

1. Add a text card. Its first line becomes the title.
2. Select it and click **Convert**.
3. Pick an effort and, if you like, a display name.

The plugin creates a task note in the tasks folder and turns the card into that note. Conversion always creates a task; there is no type choice. If a note with that file name already exists, the card links to it instead.

In a vault that keeps types under `entities/`, first change the folder settings to match, for example `entities/tasks`. See [Configuration](../reference/configuration.md#plugin-settings).

When the canvas is saved, the `depends_on` of a note created this way is replaced with the IDs of the other such cards that have arrows into it, whatever you or Populate meant by those arrows. Removing the last arrow does not clear the entry, so edit the note to do that.

For anything other than a task, ask your assistant. See [Working with your assistant](working-with-ai.md).

## Related

- [Plugin commands](../reference/plugin-commands.md)
- [Archiving](archiving.md)
- [Known limitations](../help/known-limitations.md)
