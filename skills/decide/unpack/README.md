# Problem Unpacker

**Diagnose before you prescribe.**

A Claude skill that unpacks an idea before you build it. You bring "build X." It hands back the problem X is meant to solve, who has it, how solid the evidence is, which assumption could sink it, a clear recommendation, and a build prompt. About five minutes, one screen, and the decision stays yours.

Works in Claude chat and in Claude Code.

## Why

When building is cheap, choosing the problem is the whole game. Three things get in the way:

- **The AI agrees with you.** Say "build me notifications" and it starts building. Nobody asks what problem that solves or how you know.
- **Nobody is across the table.** On a team, someone asks "what's the evidence?" Building alone, nobody does.
- **All evidence feels equal.** "Two customers asked," "a competitor has it," and "I watched five people hack around it" are not the same. They get treated the same.

You walk into a doctor's office asking for a specific prescription. A good doctor asks about your symptoms first, then tells you whether that prescription fits. This skill does that for feature ideas.

## What it does

1. **First draft, then up to three questions.** It gives its read right away, then asks only the questions whose answers would change the recommendation. Say "just give me the brief" to skip them.
2. **Finds the real problem.** Restates your idea as the pain underneath it. "Add Slack alerts" becomes "people miss changes until it's too late."
3. **Names who has it.** A specific person in a specific moment, not "users."
4. **Grades the evidence.** Strong, Moderate, Weak or None, with where each piece came from. It never invents statistics.
5. **Ranks the assumptions.** Riskiest first, with the one fact that would change its mind.
6. **Recommends a call.** Build this, build this instead, or skip it for now, and how sure it is. You decide.
7. **Always hands you a build prompt.** Whatever the call, you leave with something to paste. No homework.

## How it runs

- **Claude chat:** say "unpack this" or "should I build this?" and describe your idea. Paste any customer feedback you have. Everything happens in the conversation.
- **Claude Code:** the same, or type `/unpack`. At the end it offers to save the brief as `briefs/problem-<short-name>.md` so the next step can pick it up. It only saves if you say yes.

## Install in Claude chat (claude.ai or the desktop app)

1. Go to **Settings > Capabilities** and turn on **Code execution and file creation** (in newer layouts it's called **Create and edit files**). Skills need this on.
2. Download the `unpack` folder from this repo (`skills/decide/unpack`).
3. Zip the folder itself, not the files inside it. On a Mac: right-click the `unpack` folder and choose **Compress**. On Windows: right-click, then **Send to > Compressed (zipped) folder**.
4. Go to **Customize > Skills**, click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip file.
5. Turn the skill on with the toggle next to it.

On a Team or Enterprise plan, an owner may need to turn on skills for your organization first. If the upload fails, check that you zipped the folder (not its contents) and that the folder is still named `unpack`.

## Install in Claude Code

Open Claude Code and paste this prompt:

```
Install the "unpack" skill (Problem Unpacker) for me as a personal skill so it works in all my projects. Create the folder ~/.claude/skills/unpack and copy everything from the skills/decide/unpack folder of this repo into it, keeping the same structure (SKILL.md, templates, examples, evals, README.md). Then confirm it worked by telling me whether /unpack shows up as an available skill. Walk me through anything I need to do in plain English.
```

If you downloaded the files instead of cloning the repo, tell Claude where the downloaded `unpack` folder is.

## Try it in 60 seconds

1. Think of a feature you've been meaning to build.
2. Say: "Should I build <your feature>? Unpack this."
3. Answer its questions, or say "just give me the brief."
4. Read the call, how sure it is, and the riskiest assumption.

## Works best with Build Brief

[Build Brief](../build-brief/) turns a defined problem into a bounded assignment for an AI coding tool. Problem Unpacker ends with a ready-to-paste prompt to start it.

## Files

| File | What it is |
| --- | --- |
| `SKILL.md` | The instructions Claude follows |
| `templates/problem-brief.md` | The problem brief format |
| `examples/` | A full run ending in "Build this instead," a saved brief ending in "Build this," and a bad unpack with notes on why |
| `evals/evals.json` | 15 test cases plus a short checklist every run must pass |

Part of [Product Thinking Skills](../../../README.md). MIT license.
