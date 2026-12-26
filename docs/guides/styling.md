# Styling

Change how project cards look on the canvas with your own CSS snippet.

## What is styled automatically

The plugin writes `snippets/canvas-project-manager.css` in your Obsidian config folder and turns it on.

### Card color

Populate gives each card a color by type:

| Type | Color |
| --- | --- |
| Milestone | purple |
| Story | yellow |
| Task | orange |
| Decision | green |
| Document | cyan |
| Feature | red |

A card created with **Convert** takes its color from the effort you picked. The **Effort color map** and **In progress color** settings apply to notes created that way. See [Configuration](../reference/configuration.md#plugin-settings).

### Border by type

| Type | Border |
| --- | --- |
| Milestone | solid, 3px |
| Story | solid, 2px |
| Task | 1px |
| Decision | dashed, 2px |
| Document | dotted, 1px |
| Feature | no special border |

### Border by status

| Status | Look |
| --- | --- |
| Not Started | rounded corners |
| In Progress | thick yellow border |
| Completed, Complete, Decided, Approved | thick green border |
| Blocked | thick red border with a glow |
| Any other status | no status styling |

### Stripe by priority

| Priority | Look |
| --- | --- |
| Critical | pulsing red glow |
| High | red left edge |
| Medium | yellow left edge |
| Low | green left edge |

The thick status borders take precedence over the left edge.

## Data attributes

Each note card carries these attributes. Values come from the note's frontmatter.

| Attribute on `.canvas-node` | Values |
| --- | --- |
| `data-canvas-pm-type` | `milestone`, `story`, `task`, `decision`, `document`, `feature` |
| `data-canvas-pm-status` | `not_started`, `in_progress`, `completed`, `blocked`, `pending`, `decided`, `superseded`, `draft`, `review`, `approved`, `planned`, `complete`, `deferred` |
| `data-canvas-pm-priority` | `low`, `medium`, `high`, `critical` |
| `data-canvas-pm-workstream` | `engineering`, `business`, `infra`, `research`, `design`, `marketing`, or your own value in lower case |
| `data-canvas-pm-entity-id` | the ID, such as `S-001` |

Common aliases are mapped first, so `ops` and `devops` become `infra`, and `eng` and `dev` become `engineering`.

Arrows carry `data-canvas-pm-from-type` and `data-canvas-pm-to-type`, set to a type or `unknown`.

## Add your own styles

!!! warning
    Do not edit `canvas-project-manager.css`. The plugin overwrites it and turns it back on each time it loads.

1. Create a second file in the same `snippets` folder, for example `my-canvas.css`.
2. In Obsidian, open **Settings → Appearance → CSS snippets**, reload the list and turn it on.

```css
/* Highlight documents waiting for review */
.canvas .canvas-node[data-canvas-pm-type][data-canvas-pm-status="review"] {
    border-color: var(--color-purple) !important;
    border-width: 8px !important;
    border-style: solid !important;
}

/* Fade finished work */
.canvas .canvas-node[data-canvas-pm-type][data-canvas-pm-status="completed"] {
    opacity: 0.5;
}

/* Mark the infra workstream */
.canvas .canvas-node[data-canvas-pm-workstream="infra"] {
    outline: 3px dashed var(--color-cyan);
}
```

The extra `.canvas` in each selector lets your rule win over the generated one.

If a changed note still looks the old way, switch to another tab and back.
