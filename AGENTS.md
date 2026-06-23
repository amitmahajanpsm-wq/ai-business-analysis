# AI Business Analysis Workspace

This repository is a Business Analyst toolkit for Cursor: templates, custom agents, and a clear artifact pipeline from raw notes to PRDs to user stories.

## Workflow

```
sources/meeting-notes/  →  create-prd agent  →  outputs/prds/
outputs/prds/           →  create-user-stories agent  →  outputs/user-stories/
```

## Agents

| Agent | Location | Template | Output |
|-------|----------|----------|--------|
| create-prd | `.cursor/agents/create-prd.md` | `.github/templates/prd-template` | `outputs/prds/` |
| create-user-stories | `.cursor/agents/create-user-stories.md` | — | `outputs/user-stories/` |

Invoke agents from the Cursor agent picker or by referencing them in chat.

## Templates

| Template | Path | Use for |
|----------|------|---------|
| PRD | `.github/templates/prd-template` | Product/feature requirements before story decomposition |
| BRD | `.github/templates/brd-template.md` | Business initiative requirements (manual or future agent use) |

## Conventions

- Write in plain English; avoid jargon.
- PRDs use `REQ-###` IDs with priorities and validation notes.
- BRDs use MoSCoW prioritization.
- Do not guess — leave unresolved decisions in Open Questions with owner and status.
- Keep resolved questions visible with a Closed status instead of deleting them.

## Adding New Agents or Templates

- **Agents:** Add a `.md` file to `.cursor/agents/` with `name` and `description` in YAML frontmatter.
- **Templates:** Add files under `.github/templates/`.
- **Outputs:** Save generated artifacts under `outputs/` in the appropriate subfolder.
