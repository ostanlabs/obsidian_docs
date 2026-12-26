# Quick start

Build a small project by talking to your assistant, then see it on the canvas. [Install](install.md) first.

## 1. Create the project

Paste this into your assistant:

```text
In my vault, create a milestone "Launch the blog" with High priority.
Under it, create two stories with Medium priority: "Set up hosting" and
"Write the first post". Under "Set up hosting", create two tasks:
"Buy a domain" with the goal "Domain is registered", and
"Configure DNS" with the goal "Domain points to the host".
Then reconcile relationships and show me the project overview.
```

The assistant creates one Markdown file per item and reports IDs such as `M-001`, `S-001` and `T-001`.

The prompt includes priorities and goals because the server requires them: milestones and stories need a `priority`, and tasks need a `goal`. [Entity types](../reference/entity-types.md) lists the required fields.

## 2. Look at a file

Open `milestones/Launch_the_blog.md`. The file name comes from the title, and the ID is in the frontmatter:

```yaml
---
id: M-001
type: milestone
title: Launch the blog
status: Not Started
workstream: engineering
priority: High
children:
  - S-001
  - S-002
---
```

The real file also has timestamps. You can edit it by hand at any time.

## 3. Fill the canvas

1. Open `projects/Project.canvas` in Obsidian.
2. Open the command palette and run **Project canvas: populate from vault**.

Your milestone, stories and tasks appear, already arranged. Populate also tidies links and moves archived notes, so read [what Populate does](../guides/canvas.md) before you run it on a vault with a lot in it.

## 4. Make progress

```text
Mark "Buy a domain" as Completed and "Configure DNS" as In Progress.
What is left before we can launch the blog?
```

Switch to another tab and back if the card's border doesn't change. When you add new stories or tasks later, see [Keep the canvas current](../guides/canvas.md#keep-the-canvas-current).

## 5. Record a decision

```text
Record a decision: "Host on a static site platform". Context: we want no
servers to maintain. Status: Decided.
```

## 6. Check the project

```text
Validate the project and explain anything it reports.
```

[`validate_project`](../reference/tools/analysis.md#validate_project) lists broken rules, such as a task without a parent, and suggestions that you can take or leave.

You now have the whole loop: ask, review on the canvas, adjust. Continue with [Working with your assistant](../guides/working-with-ai.md), or read [How it works](concepts.md) for the model behind it.
