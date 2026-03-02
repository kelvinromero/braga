# braga
Meet Braga: The Bragging Agent

This repository is a **Braga** workspace: a GitHub Copilot CLI agent and skills bundle that helps you keep track of everything you do at work and turn it into polished reports and brag documents.

## Workspace Structure

```
braga/
├── Now/        ← Active initiatives you are working on right now
├── Next/       ← Initiatives you plan to start soon
├── Later/      ← Ideas or initiatives for the future
├── Done/       ← Completed initiatives (and yearly brag docs)
└── LOG-TEMPLATE.md  ← Copy this into a new initiative folder to get started
```

### Initiative Folder Layout

Each initiative lives in one of the four status folders above and contains:

```
Now/my-initiative/
├── LOG.md          ← Daily work log (see LOG-TEMPLATE.md)
├── <context>.md    ← Optional context files (goals, notes, links, etc.)
└── report/         ← Auto-generated reports created by the /report skill
```

### LOG.md Format

Log entries are grouped by date using level-2 headings (`## YYYY-MM-DD`).
Each date contains bullet points for what was accomplished, with nested bullets for details.

```markdown
## 2024-06-10

- Shipped feature X
  - Implemented the backend endpoint
  - Added integration tests
- Reviewed three pull requests for the team
```

## Skills

Braga provides three Copilot CLI skills stored in `.github/skills/`:

| Skill | When to use |
|-------|-------------|
| `/set-voice-skill` | **Run once at setup.** Calibrates your writing voice so reports sound like you. |
| `/report` | Generate a daily, weekly, or custom-range report for a specific initiative. |
| `/brag` | Generate a full yearly brag document from all your initiative logs. |

## Getting Started

### 1. Set up your writing voice

Run this command in your Braga workspace to calibrate your writing style:

```
gh copilot chat "Use the /set-voice-skill to set up my writing voice"
```

Copilot will ask you to write a short paragraph in your own words, then build a voice profile at `.github/voice-profile.md`. All future reports will match your style.

### 2. Create your first initiative

1. Pick a status folder (`Now/`, `Next/`, `Later/`, or `Done/`)
2. Create a subdirectory with your initiative name (e.g., `Now/api-redesign/`)
3. Copy `LOG-TEMPLATE.md` into the folder and rename it `LOG.md`
4. Start logging your work under today's date

### 3. Generate a report

```
gh copilot chat "Use the /report skill to summarize what I did this week on api-redesign"
```

### 4. Create your yearly brag doc

```
gh copilot chat "Use the /brag skill to create my brag document for 2024"
```

## Moving Initiatives

As your work progresses, move initiative folders between status directories:

- `Later/` → `Next/` → `Now/` → `Done/`

The `/brag` skill scans all four folders, so nothing gets left out of your yearly summary.
