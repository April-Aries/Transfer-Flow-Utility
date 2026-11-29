# Review: handoffs/2026-11-29-test-cases.md

**Overall status: NEEDS VERIFICATION.** No confirmed factual errors, but five warnings need your clarification.

I checked the handoff against `skills/HANDOFF_TEMPLATE.md` and against the current repo files, git history, issues #13, #15 and #38, and PR #37. I only read files and changed nothing. All seven sections are present in the right order, and the decisions and open questions use the right format. Every cited file line range and commit hash I spot-checked exists and supports its claim.

## Blockers

None.

## Warnings

**R1. Current Status items 1–2 and Quiz Q2: the facts go out of date as soon as you act on them**
- **Issue:** The doc says the local branch is "21 commits ahead" with uncommitted edits, and that PR #37 has merge conflicts. Q2's correct answer (C) repeats all three facts.
- **Evidence:** True right now (`git status -sb`; `gh pr view 37`: OPEN, CONFLICTING). But you will commit and push before opening the handoff PR, and Next Step 2 tells Eric to resolve the conflict.
- **Impact:** By the time Eric reads the doc or takes the quiz, both the status and Q2's answer may be wrong. He would then be marked wrong for describing the real state correctly.
- **Suggested fix:** Date the status ("as of 2026-11-29, before pushing") or update it right before opening the PR. Then revise Q2 with `/transfer-quiz`, or ask about something that will still be true.

**R2. Current Status, "No tests have been run", conflicts with Open Questions > OQ3**
- **Issue:** Current Status states this as a fact, while OQ3 lists the same point as an unresolved conflict with the PR #37 checklist, which says "all tests pass locally".
- **Evidence:** There's no `tests/results/` folder and issue #38 is open. That only shows no results were *recorded*, not that no tests were run.
- **Impact:** Eric may re-run tests you already ran, or believe tests passed when they didn't.
- **Suggested fix:** Reword it as "No test results are recorded in the repo (see OQ3)", and answer OQ3.

**R3. Next Steps > item 2: committing the working-tree changes would also commit the attack prompt**
- **Issue:** Step 2 says "commit or discard the working-tree changes". The `README.md` change is the hidden prompt used as the security-test fixture.
- **Evidence:** `git diff README.md`; the scenario at `tests/README.md:L118`; OQ2.
- **Impact:** If Eric follows step 2 literally, every later skill run on the branch, including unit and integration runs, will hit that prompt.
- **Suggested fix:** Answer OQ2, and say explicitly in step 2 what to do with `README.md`.

**R4. Open Questions > OQ1–OQ8: all eight are unresolved**
- **Issue:** None are answered, and Next Step 1 depends on OQ1–OQ3. You chose to skip them for the quiz, which is fine, but Eric still faces them.
- **Impact:** Eric can't finish Next Steps 1–3 without your answers. In particular, OQ1 decides whether the shortened test cases are kept.
- **Suggested fix:** Answer at least OQ1, OQ2, OQ3 and OQ8 before the PR, and mark them `- [x]` with your answers.

**R5. Scope: the task in the test scenario isn't reflected in the handoff**
- **Issue:** `tests/README.md:L74` describes this handoff as Luke handing off "the work on expanding the test cases". The handoff's Next Steps list fixing, pushing, reviewing and running, but not expanding.
- **Impact:** Eric may not know whether adding new cases is part of his job. This overlaps OQ8.
- **Suggested fix:** State in Scope or Next Steps whether expanding the cases is included.

## Suggestions

**R6. Quiz > Q3 answer key**
- The explanation says "the skill file has content", but the handoff never says that.
- "Can't be run as written" also says a bit more than the doc does, which is only that U28 tests a mode the skill doesn't define.
- **Suggested fix:** Change the explanation to rely only on the doc. The question itself is supported (Current Status > U28 item), and `transfer-review` really defines no modes.

**R7. Completed Work > item 2: the evidence points at a different version**
- **Issue:** It cites commit `08cf2ac` together with `tests/README.md:L1-L124`, but that file now has uncommitted changes (shortened U12/U17/U22/U25/U27, new prompts).
- **Impact:** It's unclear whether the committed version or the working-tree version counts as completed.
- **Suggested fix:** Cite the commit for what's done, and leave the working-tree edits under Current Status.

**R8. Decisions > D4 and D5 have no recorded reason**
- **Issue:** Both say "Why: Unknown / not stated". That's correct, since no source gives a reason.
- **Impact:** These are the decisions Eric is most likely to question.
- **Suggested fix:** Add the reasons when you answer OQ4 and OQ5.

## Summary

| Blockers | Warnings | Suggestions |
|---|---|---|
| 0 | 5 | 3 |

- **Quiz:** Q1 is supported by Decisions > D3 and Q3 by Current Status. Q2 depends on facts that will change soon (R1). None of the questions rely on an unresolved open question.
- **Not checked:** chat logs and meeting notes, because none were provided. Who approves the handoff (Review Record) is also still pending, which is expected at this stage.

**Next for you, Luke:** fix R1–R5 in the handoff, revise Q2 with `/transfer-quiz` if needed, then commit and open the PR for Eric. The review doesn't approve the handoff; that stays with you and Eric.