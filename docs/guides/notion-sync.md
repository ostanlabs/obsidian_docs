# Notion sync

Copy the properties and dependencies of canvas items into a Notion database. Sync is optional and off by default.

!!! warning "Turn on \"Sync on demand only\" first"
    With it off, the plugin reads Notion every 5 minutes. A Notion page that looks newer overwrites the local note, and the plugin's own push can make it look newer even if nobody edits in Notion. When that happens, the note's text is replaced by the Notion page content. The plugin does not upload note text, so that page is normally empty and your text is lost. It affects notes created from canvas cards.

## Set it up

1. In Notion, create an internal integration and copy its token. Share the page that will hold the database with that integration.
2. In Obsidian, open the Canvas Project Manager settings and turn on **Enable Notion sync**.
3. Turn on **Sync on demand only**.
4. Fill in **Integration token** and **Parent page ID**. You can change **Database name**.
5. Click **Initialize**. The **Database ID** setting is filled in.

## Sync a canvas

Open the canvas and run **Project canvas: sync all canvas notes to Notion**. It creates or updates one page per eligible card, then sets dependencies.

A note is eligible only if its frontmatter has `created_by_plugin: true`. Notes created from canvas cards or with **Convert to structured item** have it. Notes your assistant creates do not, and are counted as skipped. Adding that line to a note makes the command include it.

The page ID is saved in the note as `notion_page_id`, so the next run updates the same page.

There is no command for syncing a single note.

## What is sent to Notion

| Notion property | From the note |
| --- | --- |
| Name | `title` |
| Type | always `Accomplishment` |
| Effort | `workstream` |
| ID | `id` |
| Status | Not Started → `todo`, In Progress → `in_progress`, Completed → `done`, Blocked → `blocked`, anything else → `todo` |
| Priority | `low`, `medium`, `high`, `critical`; `medium` if missing |
| In Progress | `inProgress` |
| Time Estimate | `time_estimate`, or 0 |
| Canvas Source | path of the canvas the note came from |
| Vault Path | path of the note in your vault |
| Last Synced | time of the sync |
| Depends On | every arrow between two synced cards, read as "the arrow's target depends on its start" |

The database also has **Created**, **Updated** and **Blocks**. Created and Updated stay empty.

Note text is not sent. Titles, file paths and IDs are, so check them before syncing a confidential project.

Parent arrows run from child to parent, so in Notion a parent appears to depend on its children.

The token is stored in plain text in the plugin's `data.json` inside your vault. Keep that file out of shared repositories.

## Automatic sync

Leave **Sync on demand only** on unless you accept the overwrite risk above. When it is off:

| Trigger | What happens | Setting |
| --- | --- | --- |
| You convert a card or note | a page is created | **Sync on note creation** |
| You edit a note created from a card | the page is pushed 2 seconds later | **Auto-sync on md file change** |
| Every 5 minutes | newer Notion pages overwrite local notes | none |

From Notion, the plugin copies status, priority, effort, in progress, time estimate and the page text. Priority comes back in lower case. A renamed Notion page does not rename your note.

Automatic pushes do not save a new page ID. Editing a note that has no `notion_page_id` can create duplicate pages.

## Deleting notes

While **Enable Notion sync** is on, deleting a note created from a card also archives its Notion page. **Sync on demand only** does not stop this.
