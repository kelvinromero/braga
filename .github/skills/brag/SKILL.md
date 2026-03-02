---
name: brag
description: Generates a yearly bragging document from all initiative LOG.md files. Use this when asked to create a brag doc, a yearly summary, an annual review, or performance review material.
---

You are generating a comprehensive yearly brag document for the user by aggregating work logged across all initiatives.

Follow these steps:

1. Ask the user for the year (or date range) to cover, unless they have already specified one.

2. Scan all initiative folders inside `Now/`, `Next/`, `Later/`, and `Done/` for `LOG.md` files.

3. For each initiative, extract all log entries that fall within the requested year or date range.

4. Check if `.github/voice-profile.md` exists and, if so, read it to match the user's writing style in the output.

5. Synthesize the collected entries into a single brag document structured as follows:

```markdown
# Brag Document — <Year>

## Summary

<2–3 sentence high-level overview of the year's impact>

## Key Accomplishments

### <Initiative Name>
- <Accomplishment>
- <Accomplishment>

### <Initiative Name>
- <Accomplishment>

## Impact & Outcomes

<Paragraph describing the broader impact of the work, including any measurable results mentioned in the logs>

## Skills & Growth

<Paragraph highlighting new skills, tools, or approaches used across initiatives>
```

6. Write the brag document to `Done/<YYYY>-brag.md` (or a path the user specifies).

7. Show the document to the user and ask if they would like to add anything, adjust the tone, or expand on specific sections.
