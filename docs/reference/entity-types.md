# Entity types

Look up the fields, statuses and links of each type in the built-in schema. A vault can [change them](../guides/customize-schema.md).

| Type | ID | Folder | Statuses (first is the default) |
|---|---|---|---|
| milestone | `M-001` | `milestones` | Not Started, In Progress, Completed, Blocked |
| story | `S-001` | `stories` | Not Started, In Progress, Completed, Blocked |
| task | `T-001` | `tasks` | Not Started, In Progress, Completed, Blocked |
| decision | `DEC-001` | `decisions` | Pending, Decided, Superseded |
| document | `DOC-001` | `documents` | Draft, Review, Approved, Superseded |
| feature | `F-001` | `features` | Planned, In Progress, Complete, Deferred |

Status spelling must match exactly. Folders sit under `entities/` in vaults that `add_vault` scaffolded, and at the top level in `VAULT_PATH` vaults.

In the tables below, **Required** means the MCP server rejects a create without it. Kind `text` is a string, `string[]` a list and `date` a `YYYY-MM-DD` value.

## Milestone

| Field | Kind | Required |
|---|---|---|
| `priority` | Low, Medium, High, Critical | Yes |
| `target_date` | date | No |
| `owner` | string | No |
| `objective` | text | No |
| `success_criteria` | string[] | No |

Links: `depends_on`, `blocks`, `children`, `implements`.

```markdown
---
id: M-001
type: milestone
title: Public beta
status: In Progress
workstream: engineering
created_at: 2026-12-26T22:30:26.407Z
updated_at: 2026-12-26T22:30:26.407Z
vault_path: entities/milestones/Public_beta.md
priority: High
target_date: 2027-03-01
owner: sam
objective: Open sign up to the waitlist
success_criteria:
  - 100 accounts created
children:
  - S-002
  - S-001
blocks:
  - M-002
---
```

## Story

| Field | Kind | Required |
|---|---|---|
| `priority` | Low, Medium, High, Critical | Yes |
| `outcome` | text | No |
| `acceptance_criteria` | string[] | No |
| `notes` | text | No |

Links: `parent` (a milestone), `children`, `depends_on`, `blocks`, `implements`. A story without a `parent` can be created, but validation reports it.

```markdown
---
id: S-001
type: story
title: Sign up with email
status: Not Started
workstream: engineering
created_at: 2026-12-26T22:30:26.427Z
updated_at: 2026-12-26T22:30:26.427Z
vault_path: entities/stories/Sign_up_with_email.md
priority: High
outcome: A visitor gets an account
acceptance_criteria:
  - Verification email is sent
children:
  - T-001
  - T-002
parent: M-001
blocks:
  - S-002
implements:
  - F-001
---
```

## Task

| Field | Kind | Required |
|---|---|---|
| `goal` | text | Yes |
| `estimate_hrs` | number | No |
| `actual_hrs` | number | No |
| `assignee` | string | No |
| `description` | text | No |
| `technical_notes` | text | No |
| `notes` | text | No |

Links: `parent` (a story), `depends_on`, `blocks`. A task without a `parent` can be created, but validation reports it.

```markdown
---
id: T-002
type: task
title: Send verification email
status: Not Started
workstream: engineering
created_at: 2026-12-26T22:30:26.446Z
updated_at: 2026-12-26T22:30:26.446Z
vault_path: ""
goal: Confirm the address
parent: S-001
depends_on:
  - T-001
---

## Notes

Use the mail provider sandbox.
```

## Decision

| Field | Kind | Required |
|---|---|---|
| `context` | text | No |
| `decision` | text | No |
| `rationale` | text | No |
| `alternatives` | string[] | No |
| `decided_by` | string (a person) | No |
| `decided_on` | date | No |

Links: `affects`, `supersedes`, `superseded_by`.

```markdown
---
id: DEC-001
type: decision
title: Use hosted auth
status: Decided
workstream: engineering
created_at: 2026-12-26T22:30:26.462Z
updated_at: 2026-12-26T22:30:26.462Z
vault_path: entities/decisions/Use_hosted_auth.md
context: Login is needed soon
decision: Use a hosted provider
rationale: Less code to own
alternatives:
  - Build our own
decided_by: sam
decided_on: 2026-11-02
affects:
  - DOC-001
superseded_by: DEC-002
---
```

## Document

| Field | Kind | Required |
|---|---|---|
| `doc_type` | spec, adr, vision, guide, research | Yes |
| `version` | string | No |
| `owner` | string | No |
| `implementation_context` | text | No |
| `content` | markdown, stored as the body | No |

Links: `documents`, `decided_by` (decision ids), `previous_version`, `next_version`.

```markdown
---
id: DOC-001
type: document
title: Auth spec
status: Draft
workstream: engineering
created_at: 2026-12-26T22:30:26.455Z
updated_at: 2026-12-26T22:30:26.455Z
vault_path: entities/documents/Auth_spec.md
doc_type: spec
version: "1.0"
owner: sam
documents:
  - F-001
decided_by:
  - DEC-001
next_version: DOC-002
---

# Auth spec

Email and password sign up.
```

## Feature

| Field | Kind | Required |
|---|---|---|
| `user_story` | text | Yes |
| `tier` | OSS, Premium | Yes |
| `phase` | MVP, 0, 1, 2, 3, 4, 5 (as strings) | Yes |
| `priority` | Low, Medium, High, Critical | No |
| `test_refs` | string[] | No |
| `content` | markdown, stored as the body | No |

Links: `implemented_by`, `documented_by`.

```markdown
---
id: F-001
type: feature
title: Email sign up
status: Planned
workstream: engineering
created_at: 2026-12-26T22:30:26.423Z
updated_at: 2026-12-26T22:30:26.423Z
vault_path: entities/features/Email_sign_up.md
user_story: As a visitor I can create an account
tier: OSS
phase: MVP
priority: High
test_refs:
  - tests/signup.spec.ts
implemented_by:
  - S-001
documented_by:
  - DOC-001
---
```

## Relationships

| Relationship | Field | Inverse | From → to | Field holds | Inverse holds |
|---|---|---|---|---|---|
| Hierarchy | `parent` | `children` | task → story, story → milestone | one | many |
| Dependency | `depends_on` | `blocks` | milestone → milestone, story → story, task → task | many | many |
| Implementation | `implements` | `implemented_by` | milestone or story → feature | many | many |
| Documentation | `documents` | `documented_by` | document → feature | many | many |
| Affects | `affects` | `decided_by` | decision → document | many | many |
| Supersession | `supersedes` | `superseded_by` | decision → decision | one | one |
| Versioning | `previous_version` | `next_version` | document → document | one | one |

`decided_by` means a person on a decision and a list of decision ids on a document. To add and repair links, see [relationships](../guides/relationships.md).

## Common fields

| Field | Notes |
|---|---|
| `id`, `type`, `title` | Set on create. A colon in a title or text field becomes ` -`; the body is untouched |
| `status` | Defaults to the type's first status |
| `workstream` | Defaults to `engineering` |
| `created_at`, `updated_at` | ISO timestamps |
| `archived` | Present only when `true`. See [archiving](../guides/archiving.md) |
| `vault_path` | Informational. It can be empty or out of date |

Properties that are not fields or links of the type are not written when you create an item.

## Workstreams

The built-in values are `engineering`, `business`, `infra`, `research`, `design` and `marketing`. The MCP server stores whatever you pass, so `DevOps` stays `DevOps` in the file and in overview counts.

The plugin lowercases the value and applies these aliases when it tags canvas nodes for styling:

| Written | Treated as |
|---|---|
| `infrastructure`, `ops`, `devops` | `infra` |
| `eng`, `dev`, `development` | `engineering` |
| `biz` | `business` |
| `rnd`, `r&d` | `research` |
| `ux`, `ui` | `design` |
| `mktg` | `marketing` |

Use the built-in values to keep counts and filters consistent.

## Filenames

A file is named after its title, not its id. Letters `A-Z`, `a-z`, digits, `_` and `-` are kept, with their case. Each run of other characters becomes one `_`.

| Title | File |
|---|---|
| `Build signup form` | `Build_signup_form.md` |
| `Fix: login (mobile)` | `Fix_login_mobile.md` |
| `Café über` | `Caf_ber.md` |

Changing a title does not rename the file.

!!! warning
    Two items of one type whose titles give the same filename share one file, and the second overwrites the first. A title with no `A-Z` letters, digits, `_` or `-`, such as one written fully in Japanese, produces a file named `.md`. Keep some unique Latin text in each title. See [known limitations](../help/known-limitations.md).
