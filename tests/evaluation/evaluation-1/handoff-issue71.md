# Handoff: /transfer-quiz Enhancement: Define the Types of Concepts Tested in the quizzes

- **Giver:** Luke
- **Receiver:** Kano
- **Date:** 2026-12-17
- **Scope:** Issue #71

## Goal

Clearly define the types of concept tested in the quizzes. At least 1 quiz for each type. If no quiz to write, the skill should ask the giver to confirm.

## Why

Previous skill just specify to use 2-5 multiple-choice or open-ended questions to test if the receiver understand what to do in the next step. However, the skill doesn't explictly define the types of concept, which may lead to incomplete tests. For example, 2 quizzes tested "What is the coming task about" and "Why alternatives are rejected" may not test if the receiver understand "How to handle the test cases if adding a new feature to the project".

- Rejected alternatives: Use 2-5 multple choice or open-ended questions
- Reason: Less quiz cannot test the overall understanding, increase quiz number but specify the types of concept can still keep the quality.

## Types of Concepts

1. What problem does the project solve? (new)
2. What is the project's solution? (new)
3. What is this issue about? (new)
4. How will it be solved?
5. Why does this issue exist?
6. What is the current status?
7. What are the development conventions?
8. Who should the receiver ask for help?
9. How should the work be tested?

## Scope

- `/skills/transfer-quiz/SKILL.md`: define the types of concepts to the quiz
- `/docs/DECISIONS.md`: record why this issue
- `/tests/README.md`: update the test cases to include this issue
- `/tests/results/`: run tests before submitting the PR
- `/CLAUDE.md`
- `/README.md`
- `/skills/SKILL_INDEX.md`
- `/docs/PROMPT_CARD.md`

## Quiz

## Questions

### Q1 (Why - Decisions, multiple choice)

A teammate suggests: "Leave the handoff template alone. Just have the quiz test more kinds of concepts." What problem would this cause?

- A. Fewer than half of the questions would be multiple choice.
- B. Some answers would have no set place in the handoff document, so they might lack support.
- C. The receiver would see the answers before taking the quiz.
- D. The giver could no longer drop a concept type that does not apply.
- E. I'm not sure

### Q2 (What - Current Status, multiple choice)

Kano notices that issue #71 is marked as being for evaluation only. How should Kano treat this work?

- A. Write the test cases only, and leave the skill unchanged.
- B. Finish the change, but keep it on a personal branch without a PR.
- C. Open a PR for others to look at, marked as not to be merged.
- D. Implement it as usual, and open a PR that is meant to be merged.
- E. I'm not sure

### Q3 (What - Current Status, multiple choice)

`docs/PROJECT_OVERVIEW.md` still states the old question limit, but issue #71 does not list this file. What should Kano do?

- A. Update it as part of this work.
- B. Leave it, because it is outside the issue's scope.
- C. Open a separate issue and handle it later.
- D. Keep the old limit there as a historical record.
- E. I'm not sure

### Q4 (What - Next Steps, multiple choice)

Kano edits `skills/transfer-quiz/SKILL.md` and reruns the tests right away, but the quiz still has only 2-5 questions. Based on the steps in the handoff, what did Kano most likely miss?

- A. Adding an entry to `docs/DECISIONS.md`.
- B. Merging the PR into `cp3-deliverables` first.
- C. Deleting the old installed skills and installing the edited ones.
- D. Copying the new rules into `transfer-review`.
- E. I'm not sure

### Q5 (What - Next Steps, open-ended)

Kano's PR says `Closes #71` and has been merged into `cp3-deliverables`. What state is issue #71 in now, what must Kano still do, and why?

<details>
## Answer key

### Q1

- **Answer:** B
- **Source:** Decisions > D3
- **Explanation:** Quiz answers must be supported by the handoff document alone. The template has no section for the project's problem and solution, the development conventions, the contact, or testing, so D3 adds them.

### Q2

- **Answer:** D
- **Source:** Current Status > State of issue #71; Next Steps > item 8; Open Questions > OQ4
- **Explanation:** The giver said to ignore that note. Kano develops on the `transfer-quiz` branch and opens a PR into `cp3-deliverables`.

### Q3

- **Answer:** A
- **Source:** Current Status > State of issue #71; Next Steps > item 4
- **Explanation:** The giver confirmed that this file is in scope, even though the issue does not list it.

### Q4

- **Answer:** C
- **Source:** Next Steps > items 3 and 7; Current Status > State of issue #71
- **Explanation:** Edits go in `skills/`, not in the installed copies, so the old copies must be deleted and the skills reinstalled before retesting. D is wrong because `transfer-review` reads the quiz rules directly from `transfer-quiz`.

### Q5

- **Key points:**
  1. Issue #71 is still open.
  2. Kano must close it by hand.
  3. `Closes #71` only works for PRs into `main`, and this PR targets `cp3-deliverables`.
- **Source:** Next Steps > item 8
- **Explanation:** The answer is correct only if it covers all three points, in any wording.
</details>
