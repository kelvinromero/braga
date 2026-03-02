# Braga — Copilot Instructions

This is a Braga workspace. Braga is a work-tracking system that uses GitHub Copilot CLI to generate reports and brag documents from structured initiative logs.

## Workspace layout

- `Now/` — Active initiatives
- `Next/` — Upcoming initiatives
- `Later/` — Future or backlog initiatives
- `Done/` — Completed initiatives and yearly brag documents

Each initiative is a subdirectory inside one of these folders. Every initiative should contain:
- `LOG.md` — A date-grouped work log (see `LOG-TEMPLATE.md` at the repo root)
- Optional context files (`.md` files with goals, notes, links, etc.)
- A `report/` subdirectory where generated reports are saved

## LOG.md format

```markdown
## YYYY-MM-DD

- Accomplishment or task
  - Detail or sub-task
```

## First-time setup

When a user opens this repository for the first time, or when they ask about setup, remind them to run the `/set-voice-skill` to calibrate their writing voice before using `/report` or `/brag`.

## Skills available

- `/set-voice-skill` — Calibrates the user's writing voice. Run once at setup.
- `/report` — Generates a report for a single initiative from its `LOG.md`.
- `/brag` — Generates a yearly brag document from all initiative logs.

## Voice profile

If `.github/voice-profile.md` exists, always read it and apply the user's documented writing style when generating any report or brag document.

## General guidance

- When the user asks about their initiatives, scan `Now/`, `Next/`, `Later/`, and `Done/` to find the relevant folders.
- When creating reports, save them under `<initiative-folder>/report/`.
- Never modify `LOG.md` entries — they are the user's source of truth.
- Keep generated output concise and in the user's voice.
