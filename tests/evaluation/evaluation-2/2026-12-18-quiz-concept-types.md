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

# Handoff: Define the concept types tested by transfer-quiz (Issue #71)

- **Giver:** Freddy
- **Receiver:** Pair 2 Receiver
- **Date:** 2026-12-18
- **Scope:** Task: Issue #71 only (https://github.com/April-Aries/Transfer-Flow-Utility/issues/71), "/transfer-quiz Enhancement: Define the Types of Concepts Tested in the quizzes". Implementation has not started, and the receiver takes it over from the beginning. Inspected version: branch `pair2-evaluation`, HEAD `commit 2a650f4`, working tree clean (no uncommitted changes). Sources: Issue #71 (read on 2026-12-18), this repository, and the giver's notes. Files under `tests/evaluation/` and other handoff documents for Issue #71 were excluded at the giver's request.

## Decisions

### D1. Define nine concept types for the transfer-quiz questions, with at least one question for each applicable type, in place of the current 2-5 question limit

- **Why:** The current skill limits the quiz to 2-5 questions but does not define which kinds of concept they must test, so a quiz can miss important points. For example, two questions can cover what the coming task is and why alternatives were rejected, but miss how test cases are handled when a feature is added. Too few questions cannot show the full picture, while more questions spread over several aspects can keep the quiz quality. (Source: Issue #71, body; giver)
- **Rejected:** Keeping the 2-5 question limit. Too few questions cannot show the full picture, while more questions spread over several aspects can still keep the quiz quality. (Source: Issue #71, body; giver)
- **Source:** Issue #71, body ("Types of Concepts"); giver
- **The nine types, as listed in both sources** ("(new)" marks the three newly introduced types, which need no special handling; Source: giver):
  1. What problem the project solves (new)
  2. What the project's solution is (new)
  3. What this issue is about (new)
  4. How it will be solved
  5. Why this issue exists
  6. The current status
  7. The development conventions
  8. Who to ask for help
  9. How to test the work

### D2. When a concept type has no content in the handoff, the skill asks the giver and drops that question only after the giver confirms

- **Why:** Some concept types may not apply to every handoff; for example, a team may have no development conventions. The giver must confirm that a missing type is truly inapplicable before it is dropped. (Source: giver)
- **Rejected:** None explicitly rejected. (Source: giver)
- **Source:** Issue #71, body; giver

### D3. The nine concept types replace the four section topics, and each applicable type has 1-2 questions

- **Why:** The number of questions follows the applicable concept types. A type is omitted only when the giver explicitly confirms it has no content (D2). This answers the earlier reason against a fixed number of questions (`docs/DECISIONS.md:L52`). (Source: giver)
- **Rejected:** Unknown
- **Source:** giver
- **Rules:**
  - The nine concept types replace `Why - Decisions`, `What - Completed Work`, `What - Current Status`, and `What - Next Steps` as the question topics.
  - Each applicable type has 1 or 2 questions. One question cannot count toward two types. Only when all nine types apply does the quiz have 9-18 questions.
  - At least half of the questions stay multiple choice.
  - The no-trivia rule stays, and unnecessary questions are avoided. Coverage of the applicable types comes first.
  - Any other conflicts with the old rules are listed in the PR for implementation review (see Next Steps).

### D4. Add sections to the handoff template for the project's problem, solution, development conventions, contact, and testing

- **Why:** Quiz answers must be supported by the handoff document alone (`skills/transfer-quiz/SKILL.md:L68`), and the current template has no dedicated sections for this content. (Source: giver)
- **Rejected:** Fitting the content into the existing sections. Reason: Unknown. (Source: giver)
- **Source:** giver
- **Note:** `transfer-prepare` is updated if needed so that it fills the new sections. (Source: giver)

## Completed Work

- None. Implementation of Issue #71 has not started. (Source: giver)
- As of 2026-12-18, Issue #71 shows "No branches or pull requests", and no commit on the inspected version mentions the issue. (Source: Issue #71, Development field; `commit 2a650f4`)

## Current Status

- **Issue #71:** open and assigned to April-Aries, not to the receiver. The giver checked the body, requirements, rejected alternative, concept types, open status, and assignee against GitHub. The label `enhancement`, type Feature, and opening date 2026-12-17 come from the 2026-12-18 read and were not re-checked. The issue's last line says it is for evaluation only; within this handoff, the receiver ignores that note. (Source: Issue #71; giver)
- **The rule the work replaces.** `transfer-quiz` Generate mode asks for "2 to 5 questions", with at least one question on the Why and one on the What, chosen in a priority order (decisions, current status, next steps, easily confused points). It also says never to add questions just to reach five. (Source: `skills/transfer-quiz/SKILL.md:L36-L45`)
- **Other places in transfer-quiz that enforce the old limit:** the skill description (`skills/transfer-quiz/SKILL.md:L3`), the giver's final check in G5 step 3, which flags a quiz with fewer than two questions (`skills/transfer-quiz/SKILL.md:L93`), and the revision rule in G6 step 2, which keeps the total between 2 and 5 (`skills/transfer-quiz/SKILL.md:L102`).
- **Existing question topics.** Each question currently has one of four topics that name the handoff section its answer comes from: `Why - Decisions`, `What - Completed Work`, `What - Current Status`, `What - Next Steps`. Topics appear in the question heading and in the Quiz result table. (Source: `skills/transfer-quiz/SKILL.md:L49-L56`; `docs/DECISIONS.md:L49-L53`) The nine concept types replace these topics (D3).
- **Earlier decision affected.** The 2026-11-23 decision log entry set the 2-5 limit. It rejected "a fixed number of questions" because that forces extra questions on small handoffs. D1 sets a minimum of one question for each applicable type; D3 addresses this reason. (Source: `docs/DECISIONS.md:L49-L53`)
- **Documents that state the 2-5 limit:** `README.md:L22`, `skills/SKILL_INDEX.md:L10`, `docs/PROMPT_CARD.md:L73`, and `docs/PROJECT_OVERVIEW.md:L119`. The giver's notes and the issue list the first three for syncing. `docs/PROJECT_OVERVIEW.md` and `CLAUDE.md` are also updated wherever needed (see Next Steps). (Source: files as cited; giver; Issue #71, Scope)
- **Related review and test rules.** `transfer-review` checks the quiz against the transfer-quiz rules, including the number of questions (`skills/transfer-review/SKILL.md:L112`). The quiz format unit test U11 expects the quiz to follow `skills/transfer-quiz/SKILL.md`, with at least half multiple choice (`tests/README.md:L19`).
- **Execution not verified.** No tests were run for this handoff, and no test results for Issue #71 exist. (Source: Issue #71, Development field; `tests/results/` contains only results from 2026-11-29 and 2026-12-11)
- **Target branch and deadline:** the work goes on a new `transfer-quiz` branch from `cp3-deliverables`, with a PR targeting `cp3-deliverables`, merged through the normal review process. Deadline: 2026-12-31. (Source: giver)
- **Template does not cover all nine types yet.** `skills/assets/HANDOFF_TEMPLATE.md` has no sections for the project's problem, solution, development conventions, contact, or testing (`skills/assets/HANDOFF_TEMPLATE.md:L13-L54`), so the quiz currently has no section to draw types 1, 2, 7, 8 and 9 from. D4 adds them.

## Next Steps

1. Ask the giver or the team to assign Issue #71 to you. The team rule is to check for duplicate work and assign the issue to yourself before starting, and the issue is currently assigned to April-Aries. (Source: `CLAUDE.md:L36`; Issue #71, Assignees)
2. Run the affected test cases before the change: the `transfer-quiz` cases U11-U20, I02, S03-S04, plus the `transfer-prepare` and `transfer-review` regression cases that the template change affects, such as U01, U21, I01, and I03. The procedure is in `tests/README.md`, and results are recorded with `skills/assets/REPORT_TEMPLATE.md`. (Source: `CLAUDE.md:L30`; giver; `tests/README.md:L59-L67`, `tests/README.md:L69-L134`)
3. Edit `skills/transfer-quiz/SKILL.md` to define the nine concept types (D1), replace the four section topics with them, require 1-2 questions for each applicable type with no question counted twice, keep at least half multiple choice (D3), and ask the giver before dropping a type that has no content (D2). Update the description, G2, G5 step 3, G6 step 2, the Quiz format, and the Quiz result format. Also update Take mode's topic reporting (`skills/transfer-quiz/SKILL.md:L129`). Edit `skills/`, never the copies in `.claude/skills/` or `.agents/skills/`. (Source: Issue #71, Scope; giver; `CLAUDE.md:L31`)
4. Add sections for the project's problem, solution, development conventions, contact, and testing to `skills/assets/HANDOFF_TEMPLATE.md`, and update `transfer-prepare` if needed so that it fills them (D4). Check `skills/transfer-review/SKILL.md` for references and checks that depend on the old quiz rules or the template, such as the question count at `skills/transfer-review/SKILL.md:L112`. Update the assumption of exactly seven template sections in `skills/transfer-review/SKILL.md:L41` and `docs/PROMPT_CARD.md:L42`. (Source: giver)
5. Record the decisions, including the template change (D4), as new entries in `docs/DECISIONS.md` with **What**, **Why**, **Alternative rejected**, and **Led by**. Do not rewrite historical entries such as `docs/DECISIONS.md:L20` and `docs/DECISIONS.md:L49-L53`. In the PR, list any remaining conflicts between the new rules and the old ones, such as the G2 priority order and the "at least one Why and one What" rule, for implementation review. (Source: Issue #71, Scope; `CLAUDE.md:L29`; giver)
6. Update the test cases in `tests/README.md` so that they check coverage of all nine concept types, unless the giver explicitly confirms that some types are omitted. (Source: Issue #71, Scope; giver)
7. Keep `README.md`, `skills/SKILL_INDEX.md`, and `docs/PROMPT_CARD.md` in sync with the new rule. Also update `CLAUDE.md`, `docs/PROJECT_OVERVIEW.md` (including L119), the topic labels in `docs/PROMPT_CARD.md:L74`, and any other file that depends on the quiz rules, so they match. (Source: giver; `CLAUDE.md:L28`; Issue #71, Scope)
8. Run the same affected tests again after the change, save the results under `tests/results/`, and put them in the PR. (Source: Issue #71, Scope; `CLAUDE.md:L30`)
9. Work on a `transfer-quiz` branch from `cp3-deliverables` and open the PR against `cp3-deliverables` by 2026-12-31. Link Issue #71 and close it by hand after the merge, because `Closes #N` does not close issues when the base is not `main`. Fill in the PR template completely (including AI Usage and the Decision section), and get approval from a teammate other than the author. The code steward on the actual merge date merges, per the schedule in `docs/DECISIONS.md:L183-L189`. (Source: giver; `CLAUDE.md:L35`, `CLAUDE.md:L37-L38`; `.github/PULL_REQUEST_TEMPLATE.md`; `docs/PROJECT_OVERVIEW.md:L17-L23`)
10. Ask Luke when you have questions about this work, including on days when Luke is not the code steward. (Source: giver)

## Open Questions

<!-- Unresolved: "- [ ]". Resolved: "- [x]" with the giver's answer, which is also written into the related section. For a conflict, list each claim with its source. -->

- [x] **OQ1.** Who is the receiver? The request gives `[Receiver]`, which looks like a placeholder, so the header says `Unknown`. Answer: Pair 2 Receiver. (Source: giver)
- [x] **OQ2.** Why must the skill ask the giver before dropping a concept type with no content (D2), and not drop it automatically? Was any alternative rejected? Answer: Some types may not apply to every handoff, such as development conventions; the giver must confirm a missing type is truly inapplicable before it is dropped. No alternative was explicitly rejected. See D2. (Source: giver)
- [x] **OQ3.** How do the nine concept types fit the rest of transfer-quiz? (a) Do they replace or add to the four section topics (`Why - Decisions`, ...) used in question headings and the Quiz result table? (b) Is there a new upper limit on the number of questions? (c) Do the G2 priority order, the "at least one Why and one What" rule, the rule against adding questions to reach a number, and the no-trivia rule still apply? (d) How should the new rule answer the earlier reason against a fixed number of questions (`docs/DECISIONS.md:L52`)? Answer: (a) They replace the four topics. (b) 1-2 questions per applicable type, with no question counted toward two types; only when all nine types apply is the total 9-18; at least half stay multiple choice. (c) Keep the no-trivia rule and avoid unnecessary questions; coverage of the applicable types comes first; remaining conflicts with the old rules are listed for implementation review. (d) The number of questions follows the applicable types, and the giver can explicitly confirm that a type with no content is omitted. See D3. (Source: giver)
- [x] **OQ4.** What does "(new)" on types 1-3 mean? For example, does it mark types that no current quiz rule covers, or something else the receiver must handle differently? Answer: It marks the three newly introduced types; no special handling is specified. (Source: giver)
- [x] **OQ5.** What change is expected in `CLAUDE.md`, which Issue #71 lists in its scope without details? Should `docs/PROJECT_OVERVIEW.md:L119` (which also states 2-5) and `skills/transfer-review/SKILL.md:L112` (which checks the number of questions) be updated as well? Answer: Update `CLAUDE.md`, `docs/PROJECT_OVERVIEW.md`, and other dependent files wherever needed to match the new rules, and check `transfer-review` for affected references and checks. (Source: giver)
- [x] **OQ6.** What does "This issue is for evaluation only" mean for the receiver? Which base branch should the PR target, and is the change meant to be merged into `main`? `CLAUDE.md:L37` says to branch from the checkpoint branch during a checkpoint, and the inspected branch is `pair2-evaluation`. Answer: Ignore the note within this handoff. Create a `transfer-quiz` branch from `cp3-deliverables` and open the PR against `cp3-deliverables`, merged through the normal review process. Deadline: 2026-12-31. (Source: giver)

## Review Record

<!-- The receiver confirms the handoff by approving the PR. Quiz results are added below. -->

- **Corrected by:** Freddy

## Quiz

Quiz revision: 1

Take this quiz with the `transfer-quiz` skill before approving this PR. Do not open the answer key below before taking the quiz.

### Q1 (Why - Decisions, multiple choice, Revision 1)

What is the main reason Issue #71 drops the 2-5 question limit?

- A. Peer reviewers asked for a separate score for each topic.
- B. Without defined concept types, a short quiz can leave important parts of a handoff untested.
- C. A fixed number of questions forces extra questions on small handoffs.
- D. A longer quiz makes the receiver read the document more carefully.
- E. I'm not sure

### Q2 (Why - Decisions, multiple choice, Revision 1)

The handoff has nothing to say about one concept type, for example because the team has no development conventions. Under the new rules, what should `transfer-quiz` do?

- A. Drop that type automatically, since there is nothing to test.
- B. Write a question for that type from repository files outside the handoff document.
- C. Ask the giver, and drop the type only after the giver confirms it does not apply.
- D. Give one of the other types an extra question to make up for it.
- E. I'm not sure

### Q3 (Why - Decisions, multiple choice, Revision 1)

All nine concept types apply to a handoff. Which quiz meets the new rules?

- A. 9 questions, one per type: 4 multiple choice and 5 open-ended.
- B. 8 questions, where one question covers both "how it will be solved" and "why this issue exists".
- C. 20 questions, with at least two for every type.
- D. 14 questions, 1 or 2 per type, no question counted for two types, and 8 of them multiple choice.
- E. I'm not sure

### Q4 (What - Next Steps, multiple choice, Revision 1)

How should the receiver set up the branch and PR for this work, and what happens to Issue #71?

- A. Branch `transfer-quiz` from `cp3-deliverables`, open the PR against `cp3-deliverables`, and close Issue #71 by hand after the merge.
- B. Branch from `main`, open the PR against `main`, and let `Closes #71` close the issue.
- C. Keep working on `pair2-evaluation` and open the PR against `main`.
- D. Branch from `cp3-deliverables`, open the PR against `main`, and let `Closes #71` close the issue.
- E. I'm not sure

### Q5 (What - Current Status, open-ended, Revision 1)

Why might the current handoff document lack sufficient information to generate quiz questions about the project's problem, its solution, development conventions, the contact person, or testing? Besides `skills/transfer-quiz/SKILL.md`, what must the receiver change to address this gap?

<details>
<summary>Answer key (for the quiz agent only, do not open before taking the quiz)</summary>

### Q1

- **Answer:** B
- **Source:** Decisions > D1
- **Explanation:** Without defined concept types, a 2-5 question quiz can miss important points, such as how to test a new feature. C is the earlier reason against a fixed number of questions (Current Status > "Earlier decision affected"), not the reason for this change.

### Q2

- **Answer:** C
- **Source:** Decisions > D2
- **Explanation:** Some types may not apply to every handoff, and only the giver can confirm that a missing type is truly inapplicable. A skips the giver, and B breaks the rule that answers come from the handoff document alone.

### Q3

- **Answer:** D
- **Source:** Decisions > D3
- **Explanation:** Each applicable type has 1-2 questions, no question counts toward two types, and at least half are multiple choice. A has fewer than half multiple choice, B counts one question for two types, and C exceeds 2 per type (and 18 in total).

### Q4

- **Answer:** A
- **Source:** Current Status > "Target branch and deadline"; Next Steps > item 9
- **Explanation:** The base is `cp3-deliverables`, not `main`, so `Closes #N` does not close the issue and it must be closed by hand after the merge.

### Q5

- **Key points:**
  1. Quiz answers must be supported by the handoff document alone.
  2. The current template has no dedicated sections for these five kinds of content.
  3. Add those sections to `skills/assets/HANDOFF_TEMPLATE.md`, and update `transfer-prepare` if needed so that it fills them.
- **Source:** Decisions > D4; Current Status > "Template does not cover all nine types yet"; Next Steps > item 4
- **Explanation:** The receiver only has the document, and the template gives this content no place. Mentioning a check of `transfer-review` is a correct extra but not required.

</details>
