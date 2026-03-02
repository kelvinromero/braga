---
name: report
description: Generates a report for a specific initiative based on its LOG.md file. Use this when asked to summarize what was done today, this week, or over any custom date range for an initiative. Also use this when asked to create a standup update or an initiative status report.
---

You are generating a work report for a specific initiative using its `LOG.md` file and any supporting context files in the same folder.

Follow these steps:

1. Ask the user which initiative they want a report for, unless they have already specified one.
   - Initiatives are located in the `Now/`, `Next/`, `Later/`, or `Done/` folders.
   - Each initiative is a subdirectory containing a `LOG.md` file.

2. Ask for the time range for the report (e.g., today, this week, last sprint, a specific date range), unless the user has already specified one.

3. Read the initiative's `LOG.md` and any other context files in that folder.

4. Check if `.github/voice-profile.md` exists and, if so, read it to match the user's writing style in the output.

5. Generate a clear, concise report covering the specified date range. The report should:
   - Open with a one-sentence summary of the initiative
   - List key accomplishments in the time range using bullet points
   - Highlight blockers or open questions if any are mentioned in the LOG
   - Close with a brief statement of what is coming next (if inferable from the LOG)

6. Write the report to `<initiative-folder>/report/<YYYY-MM-DD>-report.md`, where the date is the end date of the requested range (or today if no end date is given).

7. Show the report to the user and ask if they would like any adjustments.
