# Changelog

## 1.1.0 (2026-12-19)

Three fixes found by running /unpack against a golden dataset: test cases with written pass/fail criteria, each run three times in a fresh session. Five runs (R1 to R5), one change per run.

- First draft lists the assumptions riskiest first and labels the top one "(riskiest)", so someone who stops after the first reply still sees it. In R1, none of the 15 answers named a riskiest assumption. In R2, all 12 that listed assumptions did.
- Verdicts: what being wrong would cost now decides between "Ready, with a named risk" and "Check first". A build the skill calls small and easy to undo is never "Check first". The same CSV-export idea got split verdicts in R3 (2 Ready, 1 Check first) and the same verdict 3 of 3 times in R4.
- Your decisions: skipping the questions is recorded only as "Skipped the questions and asked for the brief", never as a decision to build, and the Build Brief prompt may only repeat decisions listed there. In R3 and R4, 2 of 6 Ready briefs overstated the decision. In R5, 0 of 6 did.

R5 passed 12 of 12 attempts on the four full-brief cases, including the first "Ready to brief" verdict on a case with strong evidence. Claude ran the attempts and did the first-pass grading, so treat that score as evidence the fixes landed, not as proof the skill is finished.

The first run also showed that two of the original test cases checked for behavior the skill was never meant to have: a verdict in the first reply, and feature requests graded as moderate evidence. Those cases were kept as written, and new full-brief cases were added to test the verdict.

## 1.0.0 (2026-11-29)

First public release.

- Turns a feature idea into a one-screen problem brief: the real problem, who has it, graded evidence, ranked assumptions and a verdict
- Evidence ladder: Strong, Moderate, Weak, None, with evidence against the idea marked
- Three verdicts: Ready to brief; Ready, with a named risk; Check first
- Ready verdicts end with a paste-ready Build Brief prompt
- Works in chat and Claude Code; offers to save the brief as a file only in Claude Code
