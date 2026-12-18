<!--
Handoff document template, shared by all transfer-* skills.
Save as handoffs/YYYY-MM-DD-<topic>.md and keep the section names unchanged.

Source formats:
- File: `path/to/file.py:L11-L22`
- Commit: `commit abc1234`
- Chat or meeting: `chat: <speaker>, <YYYY-MM-DD HH:MM>, "<quote>"`
- Giver's own words: `giver`
Mark progress that no source confirms as "(reported, not verified)".
-->

# Handoff: Define the concept types tested in the handoff quiz (Issue #71)

- **Giver:** Luke
- **Receiver:** Kano
- **Date:** 2026-12-17
- **Scope:** Feature: [issue #71](https://github.com/April-Aries/Transfer-Flow-Utility/issues/71) only, from the start of implementation. Inspected on branch `evaluation` at `commit 2a650f4`. The only uncommitted files were under `tests/evaluation/`, which the giver excluded; they were not read.

## Decisions

### D1. The quiz covers nine concept types, with one or two questions for each

The types are:

1. What problem the project solves (new)
2. What the project's solution is (new)
3. What this issue is about (new)
4. How it will be solved
5. Why this issue exists
6. What the current status is
7. What the development conventions are
8. Who the receiver should ask for help
9. How the work should be tested

This replaces the current limit of 2-5 questions in `transfer-quiz`. Each type has at most 2 questions, and one question cannot count for two types, so a quiz that covers all nine types has 9-18 questions. At least half of all questions stay multiple choice. (Source: giver)

The nine types also replace the current section topics, such as `Why - Decisions`. (Source: giver)

- **Why:** The skill limits the number of questions but does not say which concepts they must test, so a quiz can miss important ones. The issue's example: two questions on the coming task and the rejected alternatives do not show whether the receiver knows how to handle the test cases when adding a feature.
- **Rejected:** Keeping the 2-5 question limit. Too few questions cannot show the full picture, while more questions spread over several aspects can still keep the quiz quality.
- **Source:** issue #71 (Why, Types of Concepts); giver. The limit being replaced was decided in `docs/DECISIONS.md:L49-L53`.

### D2. A concept type is dropped only after the giver confirms

If a type has no content to ask about, the skill asks the giver, and drops that question only after the giver confirms.

- **Why:** A type may not fit every handoff. For example, if the team has no development conventions, type 7 can be dropped.
- **Rejected:** None
- **Source:** issue #71 (Goal); giver

### D3. The handoff template gets sections for the concept types that have none

These are the project's problem and solution, the development conventions, the contact, and testing. `transfer-prepare` may need an update to fill them in.

- **Why:** Quiz answers must be supported by the handoff document alone (`skills/transfer-quiz/SKILL.md:L68`), and the template has no section for this content.
- **Rejected:** Fitting the content into the existing sections. Reason: Unknown
- **Source:** giver

## Completed Work

- Issue #71 is written, with the goal, reason, concept types, and files in scope. (Source: issue #71)
- No implementation has been done. (Source: giver; `skills/transfer-quiz/SKILL.md:L45` still has the 2-5 limit at `commit 2a650f4`)

## Current Status

**Project background**

- Problem: in small course project teams, work that moves between members loses the Why (decisions and their reasons) and the What (completed work, status, next steps). (Source: `README.md:L5-L12`)
- Solution: a set of agent skills for Claude Code or Codex. They draft a sourced handoff document, which the giver corrects, and quiz the receiver on it. The receiver decides when the handoff is complete, by approving the PR. (Source: `README.md:L3`, `README.md:L14-L16`; `docs/PROJECT_OVERVIEW.md:L112-L121`)
- There is no application code to change here: each `SKILL.md` is the prompt the agent follows, so editing it changes the product. (Source: `CLAUDE.md:L7`)

**State of issue #71**

- The issue is open and assigned to `April-Aries`. No PR for it was found on 2026-12-17. (Source: issue #71; `gh pr list --state all`, 2026-12-17)
- The issue carries the note "This issue is for evaluation only." Ignore this line. (Source: issue #71, Note; giver)
- The 2-5 limit appears in these places (Source: text search at `commit 2a650f4`):
  - `skills/transfer-quiz/SKILL.md`: the description (L3), the rule for new quizzes (L45), and the rule for revisions (L102). L93 also enforces the two-question minimum.
  - `README.md:L22`, `skills/SKILL_INDEX.md:L10`, and `docs/PROMPT_CARD.md:L73`
  - `docs/PROJECT_OVERVIEW.md:L119`, which issue #71 does not list, but which is in scope (Source: giver)
- Question topics are currently the document section an answer comes from: Decisions, Completed Work, Current Status, or Next Steps. The nine concept types will replace them (D1). (Source: `skills/transfer-quiz/SKILL.md:L49-L56`; giver)
- `transfer-review` requires "all seven" template sections, and `docs/PROMPT_CARD.md` also says "seven". Both become wrong when D3 adds sections. (Source: `skills/transfer-review/SKILL.md:L41`; `docs/PROMPT_CARD.md:L42`)
- `transfer-review` checks quizzes by reading the rules in `transfer-quiz/SKILL.md`, so it will apply the new rules without its own copy. (Source: `skills/transfer-review/SKILL.md:L18`, `skills/transfer-review/SKILL.md:L112`)

**Deadline:** 2026-12-31. (Source: giver)

**Contact:** ask Luke about this work. (Source: giver)

## Next Steps

1. Assign issue #71 to yourself, and create the branch `transfer-quiz` from `cp3-deliverables`. The branch did not exist on 2026-12-17. (Source: `CLAUDE.md:L36-L37`; giver)
2. Before editing anything, run the related test cases to record the current behavior: `U11`-`U20`, `I02`, and `S03`-`S04` for `transfer-quiz`. The steps are in `tests/README.md:L69-L130`. (Source: `CLAUDE.md:L30`; `tests/README.md:L66`)
3. Edit the files in `skills/`, never the installed copies (Source: issue #71, Scope; giver; `CLAUDE.md:L31`):
   - `skills/transfer-quiz/SKILL.md`: apply D1 and D2.
   - `skills/assets/HANDOFF_TEMPLATE.md`: add the sections from D3, and update `skills/transfer-prepare/SKILL.md` if it needs to fill them in.
   - `skills/transfer-review/SKILL.md:L41`: correct the number of required sections.
4. Update `README.md`, `skills/SKILL_INDEX.md`, and `docs/PROMPT_CARD.md` to match, including the section count in `docs/PROMPT_CARD.md:L42`. Also update `CLAUDE.md` and `docs/PROJECT_OVERVIEW.md` wherever they no longer fit the new quiz. (Source: giver; issue #71, Scope; `CLAUDE.md:L28`)
5. Add an entry to `docs/DECISIONS.md` with What, Why, Alternative rejected, and Led by. (Source: issue #71, Scope; `CLAUDE.md:L29`)
6. Update the test cases in `tests/README.md` to cover this issue. They must check that the quiz covers all nine types, except types the giver confirmed to ignore. (Source: issue #71, Scope; giver)
7. Reinstall the edited skills, deleting the old copies first, then rerun the tests from step 2 plus the new cases. Save the results in `tests/results/` and put the before and after results in the PR. (Source: `README.md:L70`, `README.md:L74`; issue #71, Scope; `CLAUDE.md:L30`)
8. By 2026-12-31, open a PR from `transfer-quiz` into `cp3-deliverables` that follows the team conventions (Source: giver; `CLAUDE.md:L27`, `CLAUDE.md:L35-L40`; `docs/PROJECT_OVERVIEW.md:L13-L29`):
   - All repository files are in English.
   - The PR links the issue and fills in the whole PR template, including how AI was used and how a human checked the result.
   - A teammate other than the author approves it, and only the current code steward merges. Luke is steward from 2026-12-16 to 2026-12-20, then Che-Wei to 2026-12-25, then Eric to 2026-12-30 (`docs/DECISIONS.md:L188-L190`).
   - Close issue #71 by hand after the merge, because `Closes #71` only works for PRs into `main`.

## Open Questions

<!-- Unresolved: "- [ ]". Resolved: "- [x]" with the giver's answer, which is also written into the related section. For a conflict, list each claim with its source. -->

- [x] **OQ1.** Where should the handoff document hold the answers for the types that have no section of their own: the project's problem and solution, conventions, contact, and testing? Quiz answers must be supported by the document alone (`skills/transfer-quiz/SKILL.md:L68`), but the template has no section for these (`skills/assets/HANDOFF_TEMPLATE.md`), and issue #71 does not list the template or `transfer-prepare` in its scope. Should Kano change those two files, or fit this content into the existing sections? Answer: Add sections for those answers. `transfer-prepare` may need to be updated. (Source: giver)
- [x] **OQ2.** Which other quiz rules change? Is there a new maximum number of questions? Can one question cover two types? Do the section topics stay, or do the concept types replace them? Does the rule that at least half of the questions are multiple choice stay (`skills/transfer-quiz/SKILL.md:L62`)? Answer: At most 2 questions for each concept type. At least half of the questions must be multiple choice. See OQ6 and OQ7 for the rest. (Source: giver)
- [x] **OQ3.** What should change in `CLAUDE.md`? Issue #71 lists it without saying, and it does not mention the 2-5 limit. Should `docs/PROJECT_OVERVIEW.md:L119` be updated too, although neither the issue nor the giver's notes list it? Answer: Where the issue does not say what to change, Kano should modify the files to fit the new `transfer-quiz`. (Source: giver)
- [x] **OQ4.** Since the issue is "for evaluation only", should Kano's PR be merged or only opened? Which branch should it start from and target, and is there a deadline? Answer: Ignore the "for evaluation only" line. Kano develops on the `transfer-quiz` branch and opens a PR to merge into `cp3-deliverables`. See OQ8 for the deadline. (Source: giver)
- [x] **OQ5.** What must the new or updated test cases check, for example one case for covering all nine types and one for asking the giver about an empty type? Answer: They must check that all nine types are covered, unless the giver confirms to ignore certain types. (Source: giver)
- [x] **OQ6.** Can one question count for two types? Answer: No. The total is within 9-18 questions. (Source: giver)
- [x] **OQ7.** Do the nine types replace the current section topics, such as `Why - Decisions`, or appear alongside them? Answer: Replace. (Source: giver)
- [x] **OQ8.** Is there a deadline for Kano? Answer: 2026-12-31. (Source: giver)

## Review Record

<!-- The receiver confirms the handoff by approving the PR. Quiz results are added below. -->

- **Corrected by:** Luke

## Quiz

Quiz revision: 1

Take this quiz with the `transfer-quiz` skill before approving this PR. Do not open the answer key below before taking the quiz.

### Q1 (Why - Decisions, multiple choice, Revision 1)

A teammate says the old question limit kept quizzes short, so it should stay. What is the main reason for changing it?

- A. Receivers finished the quizzes too quickly to take them seriously.
- B. A limit on the count does not ensure that the important concepts get tested.
- C. The limit let givers skip approving the quiz.
- D. The limit made it impossible to use open-ended questions.
- E. I'm not sure

### Q2 (Why - Decisions, multiple choice, Revision 1)

A team has no development conventions. What should the new skill do about that concept type?

- A. Leave it out and note the omission in the quiz.
- B. Write a question based on common good practice.
- C. Raise it with the giver, and leave it out only if they agree.
- D. Refuse to write the quiz until the team has conventions.
- E. I'm not sure

### Q3 (Why - Decisions, multiple choice, Revision 1)

The giver agreed to drop one of the nine types, so eight remain. At least half of the questions in each option are multiple choice. Which quiz follows the new rules?

- A. 12 questions: one or two for each of the eight types
- B. 5 questions: some cover two types, so all eight are covered
- C. 10 questions: three on the current status, and one for each of the other seven
- D. 14 questions: two for each of seven types, and none for the eighth
- E. I'm not sure

### Q4 (What - Next Steps, multiple choice, Revision 1)

You have assigned the issue to yourself and created your branch. What must you do before you edit the quiz skill?

- A. Write the new test cases.
- B. Update the README and the other documents.
- C. Open the PR.
- D. Run the existing related tests.
- E. I'm not sure

### Q5 (What - Current Status, multiple choice, Revision 1)

Kano adds the new sections to the handoff template but leaves `transfer-review` unchanged. What goes wrong?

- A. It keeps applying the old 2-5 question limit.
- B. It checks documents against an outdated number of sections.
- C. It can no longer find the handoff document.
- D. It writes the missing sections into the document itself.
- E. I'm not sure

<details>
<summary>Answer key (for the quiz agent only, do not open before taking the quiz)</summary>

### Q1

- **Answer:** B
- **Source:** Decisions > D1
- **Explanation:** The old rule limited the number of questions but never said which concepts to test, so a quiz could miss important ones.

### Q2

- **Answer:** C
- **Source:** Decisions > D2
- **Explanation:** A type may not fit every handoff, but the skill cannot drop it on its own (A). The giver must confirm.

### Q3

- **Answer:** A
- **Source:** Decisions > D1, D2
- **Explanation:** Each remaining type needs one or two questions. B counts one question for two types, C has three questions for one type, and D misses a type that the giver did not drop.

### Q4

- **Answer:** D
- **Source:** Next Steps > item 2
- **Explanation:** This records the current behavior, so the PR can show results from before and after the change.

### Q5

- **Answer:** B
- **Source:** Current Status > State of issue #71; Next Steps > item 3
- **Explanation:** `transfer-review` requires "all seven" sections, which becomes wrong when D3 adds sections. It reads the quiz rules from `transfer-quiz`, so it does not keep the old limit (A).

</details>
