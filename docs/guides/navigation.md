# Navigate between entities

Jump from a note to its parent, children, dependencies and linked features using the right-click menu inside the editor.

## Open the menu

Right-click in the text of an entity note while editing it. The navigation items appear when the note has frontmatter with a `type` and an ID such as `S-001`.

The items are not in reading view, the file explorer or on canvas cards. There are no keyboard shortcuts for them.

## Menu items

A count in brackets shows how many notes the item opens. An item with nothing to open is greyed out.

| Item | Appears on | Opens |
| --- | --- | --- |
| **Go to Parent: _title_** | every entity | the note named in `parent` |
| **Go to Children** | every entity | notes whose `parent` is this one |
| **Go to Dependencies** | every entity | notes in `depends_on` |
| **Go to Documents** | every entity | notes in this note's `implements`. For milestones and stories these are features, not documents. |
| **Go to Decisions** | every entity | decisions in `depends_on`, and decisions that list this note in the older `enables` field. It does not read `affects` or `decided_by`. |
| **Go to Enabled Entities** | decisions | notes in the older `enables` field |
| **Go to Implementors** | documents | notes that list this document in `implements`, and notes in its `implemented_by` |
| **Implemented By** | features | notes in `implemented_by` |
| **Documented By** | features | notes in `documented_by` |
| **Decided By** | features | notes in `decided_by` |
| **Go to Features** | all but features, when not empty | everything in `implements`, `documents` and `affects`. On a decision, `affects` normally points to documents. |
| **Link to feature...** | all but features | a dialog, described below |
| **Open feature details panel** | every entity | a right sidebar panel for the feature note you are viewing |

To open the decisions that affect a document, or the documents linked to a feature, check which field holds the link. Field meanings are in [Entity types](../reference/entity-types.md).

Most of these items read only the current note's fields, so a link recorded on the other note may not show. If an item is greyed out unexpectedly, run **Project canvas: reconcile all relationships**. See [Relationships](relationships.md).

## How several notes open

All targets open at once. A single target always opens in a new tab. For several, the **Open behavior** setting chooses **New tabs**, **Horizontal split** or **Vertical split**. See [Configuration](../reference/configuration.md#plugin-settings).

## Link to a feature

**Link to feature...** asks for a feature and a relationship, writes the field into the current note, then reconciles relationships across the whole vault.

The list only includes features whose file name starts with an ID such as `F-001` and that are inside the **Features folder** setting. See [Feature coverage view](feature-coverage.md) for how to rename them.

## Feature details panel

The panel shows a feature when you switch to its note. It also only recognizes file names that start with `F-001` style IDs.

## Convert to structured item

The same menu always shows **Convert to structured item**, including on notes that are already entities.

!!! warning "Do not use it on an existing entity"
    It turns the note into a task and gives it a new ID. Links that pointed to the old ID break.
