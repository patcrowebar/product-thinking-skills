# Bet Review

**Set the stop rules before you need them.**

A Claude skill that decides how much to put into a bet, and when to stop. A bet is any project, feature or idea you're spending time or money on. New bet writes a one-screen bet card before you invest anything. Review holds every open bet to its own rules and recommends Push, Park or Kill. You decide.

Works in Claude chat and in Claude Code.

## Why

AI made starting a project almost free. Stopping one costs as much as it always did.

- **Bets with no finish line.** Nobody decided up front what "worth continuing" looks like, or what would make you stop. "Almost there" never ends.
- **More open bets than you can steer.** AI can build several things at once. Your decisions, reviews and checks can't. Unsteered bets drift and still cost attention.
- **Hours spent feel like a reason.** After 60 hours, stopping feels like a waste. It isn't: those hours are gone either way.

Good investors write down why they bought and when they'd sell before the price moves. This skill does that for your bets.

## What it does

**New bet:** a one-screen bet card.

1. **The bet and the problem it serves.**
2. **What goes in:** hours, money and an end date for this round.
3. **Worth continuing if:** one or two signals you could actually see by the check-in.
4. **Stop rules:** Kill if… and Park if….
5. **A check-in date.**

**Review:** every open bet at once.

1. **Capacity first.** How many bets are open against how many you can steer.
2. **Each bet against its own rules.** What happened, what it might mean, then Push, Park or Kill with one line on why.
3. **Overdue bets and bets with no rules surface.** Rules written late are marked "set after the fact."
4. **Parking done right.** Every park records why and what would justify coming back.
5. **Where your next hours go.** One line.

Hours already spent never count as a reason to push. And nothing changes on your list without your yes.

## Where it fits

| Skill | The question it answers |
| --- | --- |
| [Problem Unpacker](../unpack/) (`/unpack`) | Is the problem real, who has it, and is it worth building? |
| **Bet Review (`/bets`)** | **How much do I put in, and when do I stop?** |
| [Build Brief](../build-brief/) (`/build-brief`) | What exactly are we building this time? |

Bet Review is safe to use on its own. The others are optional next steps.

## How it runs

- **Claude chat:** say "review my bets" and paste your bets list, or name your bets in a line each. For a new idea, say "/bets new" or "should I bet on this?" You get the updated list back to copy and keep.
- **Claude Code:** type `/bets new` or `/bets review`, or plain `/bets` and it picks. It keeps your bets in one `BETS.md` file wherever you choose (your home folder works well, since bets span projects). It reads it each time, and only changes it when you say yes. It never touches your project's CLAUDE.md.

## Install in Claude chat (claude.ai or the desktop app)

1. Go to **Settings > Capabilities** and turn on **Code execution and file creation** (in newer layouts it's called **Create and edit files**). Skills need this on.
2. Download the `bets` folder from this repo (`skills/decide/bets`).
3. Zip the folder itself, not the files inside it. On a Mac: right-click the `bets` folder and choose **Compress**. On Windows: right-click, then **Send to > Compressed (zipped) folder**.
4. Go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip file.
5. Turn the skill on with the toggle next to it.

On a Team or Enterprise plan, an owner may need to turn on skills for your organization first. If the upload fails, check that you zipped the folder (not its contents) and that the folder is still named `bets`.

## Install in Claude Code

Open Claude Code and paste this prompt:

```
Install the "bets" skill (Bet Review) for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/bets and copy everything from the skills/decide/bets folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /bets shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `bets` folder is.

## Try it in 60 seconds

1. List everything you're building right now, one line each.
2. Say: "Review my bets. I can really only steer <number>."
3. Give a one-line update on each when it asks.
4. Read the top line. If you're over your limit, that's the first thing to fix.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/bets.md` | The bets list format, bet card included (also built into SKILL.md) |
| `templates/review.md` | The review format (also built into SKILL.md) |
| `examples/` | A new bet from idea to card in chat, a review in Claude Code that runs over the limit and handles "but I've put 60 hours in," and a bad review that pushes everything, with notes on why |
| `evals/evals.json` | 13 test cases plus a short checklist every run must pass |

Part of [Product Thinking Skills](../../../README.md). MIT license.
