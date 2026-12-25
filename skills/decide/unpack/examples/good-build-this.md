# Example: a brief that ends in "Build this" (Claude Code, saved)

A builder pasted six support emails and said: "Customers keep asking for CSV export. Unpack this, just give me the brief." So Claude skipped the questions and went straight to the brief.

---

# Problem brief: CSV export of practice schedules

2026-11-27

**My call: Build this**
**How sure I am: Fairly sure**, because four admins already retype the schedule by hand, but nobody has said what format the league takes.

## The real problem (my read)
Club administrators have to get the season schedule into their own spreadsheet to share it with the league and other clubs, and today they retype it.

## Who has it (my read)
A club administrator at the start of a season, coordinating fields and referees across teams.

## Evidence
- Strong: four admins describe copying the schedule into Excel by hand each season (a workaround, four people, support emails)
- Moderate: two of them describe the same moment, sending the schedule to the league office before opening day
- Weak: one email asks for "an export button" with no story behind it
Skimmed six support emails; pulled out three distinct items.

## What has to be true (riskiest first)
1. A plain CSV is what they need, not a direct link to the league's system (evidence: weak; no one said what format the league takes)
2. Admins, not coaches, are the ones who need it (evidence: strong)
3. The schedule fields they retype are the ones the app already stores (evidence: moderate)

**What would change my mind:** if the league only accepts entries typed into its own system, a file export wouldn't end the retyping.

## Your decisions
- Admins only for now, not coaches (you said so)

## Build prompt
```
Read briefs/problem-csv-export.md, then write a build brief for it: a CSV export of the season schedule for club administrators, so they stop retyping it into spreadsheets. Riskiest assumption to watch: a plain CSV is enough and they don't need a direct league integration. How sure this is: fairly sure. The problem is well evidenced, the format isn't. Decision: admins only, not coaches. Keep it small and include non-goals.
```

---

**Claude:** Want me to save this as briefs/problem-csv-export.md so Build Brief can pick it up?

**Builder:** yes

**Claude:** Saved to briefs/problem-csv-export.md, and the prompt above already points to it. Build this, fairly sure. Paste the prompt when you're ready.
