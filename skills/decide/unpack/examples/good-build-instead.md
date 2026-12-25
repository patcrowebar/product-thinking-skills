# Example: a full run that ends in "Build this instead" (chat)

A builder runs a small app that helps youth sports coaches schedule practices. This shows the whole run: the first draft with three questions, the answers, and the final brief.

---

**Builder:** Should I build Slack alerts for schedule changes? Unpack this.

**Claude:**

Here's my first read from what you've said.

- **The real problem (my read):** parents and players find out about schedule changes too late and show up at the wrong time or place.
- **Who has it (my read):** probably parents of younger players, on the day of a changed practice. Not confirmed.
- **Evidence so far:** None yet. The idea is a solution, and I don't know what prompted it.
- **What has to be true:** the people who miss changes use Slack (riskiest); people miss changes today; and the miss is caused by how they're notified, not by coaches changing plans late.

Three questions that would change my recommendation most:

1. What made you think of this: something you saw, someone asked for it, or a hunch?
2. Tell me about the last time someone missed a change. Who was it, and what happened?
3. How do coaches tell people about changes today?

**Builder:** Two coaches asked for Slack. I don't know of anyone actually missing a practice. Coaches text the parents one by one today.

**Claude:**

# Problem brief: Slack alerts for schedule changes

2026-11-27

**My call: Build this instead: let a coach text every parent at once**
**How sure I am: Educated guess**, because it rests on two coaches and nobody has described a missed practice.

## The real problem (my read)
Coaches have to text each parent separately when a practice changes. The pain looks like the coach's busywork, not families missing changes.

## Who has it (my read)
A coach who changes a practice on short notice and has a dozen parents to tell.

## Evidence
- Moderate: coaches text parents one by one today (a workaround you described)
- Weak: two coaches asked for Slack alerts (feature requests, two people)
- None: no known case of a family missing a changed practice

## What has to be true for Slack alerts (riskiest first)
1. Families use Slack (evidence: none; coaches reach them by text today)
2. Families miss changes often enough to matter (evidence: none)

**What would change my mind:** if most of these parents were already on Slack, I'd say build the alerts.

## Build prompt
```
Write a build brief for letting a coach text every parent at once when a practice changes. Problem: coaches text a dozen parents one by one on short notice. Who has it: a coach changing a practice that day. How sure this is: an educated guess, based on two coaches. Riskiest assumption to watch: that the one-by-one texting is a real time cost. Keep it small and include what's not in this build.
```

## Still want your original idea?
```
Write a build brief for Slack alerts when a practice schedule changes. Two coaches asked for it. Riskiest assumption to watch: that families use Slack, since coaches reach them by text today. Keep it small and easy to undo, and include what's not in this build.
```

Build this instead, educated guess. Both prompts are above, better idea first.
