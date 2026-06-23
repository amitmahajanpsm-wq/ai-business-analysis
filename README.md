# ai-business-analysis

Skills and artifacts for Business Analysis in Cursor.

## Quick start

1. Place raw notes or meeting transcripts in `sources/meeting-notes/`.
2. Run the **create-prd** agent with your notes to produce a PRD in `outputs/prds/`.
3. Run the **create-user-stories** agent with the PRD path to produce story drafts in `outputs/user-stories/`.

## Folder map

| Folder | Purpose |
|--------|---------|
| `.cursor/agents/` | Custom Cursor agents (create-prd, create-user-stories) |
| `.github/templates/` | BRD and PRD templates |
| `sources/meeting-notes/` | Raw inputs — notes, transcripts, drafts |
| `outputs/prds/` | Generated product requirements documents |
| `outputs/user-stories/` | Generated user story markdown drafts |

See [AGENTS.md](AGENTS.md) for the full workflow index and conventions.

## Example input

A sample meeting transcript is available at `sources/meeting-notes/GMT20260619-000424_Recording.transcript.vtt`.

## Adding content

- **New agent:** Create `.cursor/agents/your-agent.md` with YAML frontmatter (`name`, `description`) and workflow instructions.
- **New template:** Add to `.github/templates/` and reference the path from your agent.
- **New output type:** Add a subfolder under `outputs/` and update the relevant agent.
