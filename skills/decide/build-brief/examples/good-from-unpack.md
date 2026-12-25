# Example: a brief picked up from Problem Unpacker (Claude Code, saved)

A builder ran Problem Unpacker on "CSV export," got "Build this," fairly sure, and saved the problem brief. They paste the Build Brief prompt it wrote. This shows the whole run: reading the problem brief, the project look, the draft with two questions, the answers, the brief, and the save.

---

**Builder:** Read briefs/problem-csv-export.md, then write a build brief for it: a CSV export of the season schedule for club administrators, so they stop retyping it into spreadsheets. Riskiest assumption to watch: a plain CSV is enough and they don't need a direct league integration. How sure this is: fairly sure. The problem is well evidenced, the format isn't. Decision: admins only, not coaches. Keep it small and include non-goals.

**Claude:**

I read the problem brief and took a quick look at the project (README and folder layout only, nothing changed).

- **The problem:** club admins retype the season schedule into spreadsheets to share it with the league.
- **What to build:** an Export button that downloads the season schedule as a CSV file.
- **Done when (first draft):** an admin downloads the file; it opens in Excel with one row per game; a coach sees no button; an empty season gives headers, not an error.
- **Not in this build:** a league integration (it's the risk we're testing), coach access (you decided), scheduled exports.
- **Size:** one build. It's small and easy to undo.

Two questions that would change the brief:

1. Which columns do admins retype? I'd guess date, time, field, home team and away team.
2. One file for the whole season, or one per team?

**Builder:** Those five columns. One file per season.

**Claude:**

# Build brief: CSV export of practice schedules

2026-11-27 · Source: briefs/problem-csv-export.md · Size: One build

## The problem or opportunity
Club admins retype the season schedule into spreadsheets to share it with the league. It happens at the start of each season, while coordinating fields and referees.

## What to build
An admin can download the whole season's schedule as one CSV file and open it straight in Excel or Google Sheets, without retyping anything.
Rules that must hold: admins only.

## Done when
- [ ] As an admin, open the schedule, click Export, and a .csv file downloads.
- [ ] The file opens in Excel with one row per game: date, time, field, home team, away team.
- [ ] Signed in as a coach, there is no Export button.
- [ ] A season with no games yet downloads a file with just the headers, not an error.
- [ ] Everything under "Must keep working" still works.

## Not in this build
- A direct link to the league's system: it's the risk we're testing first (later, if CSV isn't enough)
- Export for coaches: you decided admins only (not planned)
- Choosing columns or file formats: no one asked (not planned)
- Scheduled or emailed exports: no evidence of need (not planned)

## Decisions
**Yours**
- Admins only, not coaches.
- These five columns, one file per season.

**Assumed (confirm or change before building)**
- The button goes on the schedule page.

**The agent decides**
- How the export is built, as long as no schedule data changes.

## Risks
If this goes wrong: the file could be missing games or show wrong times. Admins would notice when the league office spots it. Easy to undo: remove the button, and no schedule data is touched.
Product risk to watch: a plain CSV may not be enough, and admins may need a league integration. This build will show it by asking the four admins after their next season start whether it replaced the retyping.

## Guardrails
- Must keep working: the schedule page and admin sign-in (seen in the project); coach and admin permissions (the README says)
- Don't touch: how schedules are created or edited.
- Stop and ask before: deleting or changing existing data, changing who can see or do what, adding a paid service or new sign-in, putting anything live, building anything under "Not in this build", or any change users would see that this brief doesn't cover.

## Start-building prompt
```
Read briefs/build-csv-export.md and build from it. Before writing any code, tell me your plan in plain English, list everything under "Assumed" so I can confirm or change it, and wait for my go. Then build only what's in scope, and stop and ask before anything on the "Stop and ask before" list. When you're done, report what changed, how each "Done when" check went, anything you did differently from the brief, and what's unfinished or risky. I'll decide whether it's done.
```

---

**Claude:** Want me to save this as briefs/build-csv-export.md?

**Builder:** yes

**Claude:** Saved to briefs/build-csv-export.md, next to the problem brief, and the prompt above already points to it. One build, ready. Next: paste the start-building prompt when you want to start.
