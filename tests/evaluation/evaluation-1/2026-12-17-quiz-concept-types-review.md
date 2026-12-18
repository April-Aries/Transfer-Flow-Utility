# Review: Define the concept types tested in the handoff quiz (Issue #71)

- **Reviewed document:** [2026-12-17-quiz-concept-types.md](./2026-12-17-quiz-concept-types.md), quiz revision 1
- **Date:** 2026-12-17
- **Reviewed with:** `transfer-review`, run by the giver (Luke)
- **Repository version:** branch `evaluation` at `commit 2a650f4`; the handoff document was uncommitted
- **Status:** NEEDS VERIFICATION (0 Blockers, 3 Warnings, 3 Suggestions)

## Blockers

None.

## Warnings

### R1. The test list is too short for the work

- **Location:** Next Steps > items 2 and 7
- **Issue:** The steps rerun only the `transfer-quiz` tests, but step 3 also changes the template, `transfer-review`, and possibly `transfer-prepare`.
- **Evidence:** `CLAUDE.md:L30` requires the related tests before and after a change. `tests/README.md:L65-L67` lists the tests for each skill.
- **Impact:** Kano could break the other two skills without noticing, and would have no "before" results for them.
- **Suggested fix:** Add `U01`-`U10`, `I01`, `S01`-`S02` (`transfer-prepare`) and `U21`-`U30`, `I03`, `S05`-`S06` (`transfer-review`).

### R2. The deadline falls after the CP3 dates

- **Location:** Current Status > Deadline; Next Steps > item 8
- **Issue:** The deadline is 2026-12-31, but the PR targets `cp3-deliverables`. It is also unclear whether the PR must be opened or merged by then.
- **Evidence:** Issue #68 aims to finish CP3 before 12/20 at 23:59. `docs/meeting_minute.md:L20` gives the submission as 12/24 at 23:59. The steward schedule ends on 2026-12-30 (`docs/DECISIONS.md:L190`).
- **Impact:** Kano could meet the deadline and still miss CP3, or have no scheduled steward to merge the PR.
- **Suggested fix:** Confirm the date and what it applies to. If the work is not meant for the CP3 submission, say so.

### R3. Other rules in `transfer-quiz` conflict with D1

- **Location:** Current Status > State of issue #71; Next Steps > items 3 and 4
- **Issue:** The document lists the 2-5 limit and the old topics, but not everything that depends on them.
- **Evidence:** In `skills/transfer-quiz/SKILL.md`, L45 says "Two good questions are better than five weak ones"; L45, L93, and L102 require a question on the Why and one on the What; and the format examples at L185, L194, and L231-L233 use the old topics. `docs/PROMPT_CARD.md:L74` also describes the old topics.
- **Impact:** The skill could end up telling the agent to do two different things.
- **Suggested fix:** List these places in Next Steps items 3 and 4.

## Suggestions

### R4. D3 has no reason for its rejected alternative

- **Location:** Decisions > D3
- **Issue:** The reason for not using the existing sections is `Unknown`.
- **Evidence:** The giver chose new sections in OQ1 but gave no reason.
- **Impact:** Kano cannot explain the choice in `docs/DECISIONS.md`.
- **Suggested fix:** Add the giver's reason, or leave it as `Unknown`.

### R5. Q5 refers to Kano by name

- **Location:** Quiz > Q5
- **Issue:** Q5 says "Kano adds", while Q4 says "you".
- **Evidence:** Kano is the person taking the quiz.
- **Impact:** Slightly confusing. The answer is not affected.
- **Suggested fix:** Use "you" in Q5.

### R6. Some sources do not use the template's formats

- **Location:** Current Status > State of issue #71
- **Issue:** "text search" and `gh pr list` are not source formats listed in the template.
- **Evidence:** The comment at the top of `skills/assets/HANDOFF_TEMPLATE.md`.
- **Impact:** These two claims are a little harder to check.
- **Suggested fix:** Cite the file lines directly for the first. Keep the command and date for the second, since no listed format fits it.

## Summary

- **Structure:** All seven sections, the header, the numbering, and the resolved Open Questions are in order.
- **Sources:** Every cited file line exists and supports its claim. On 2026-12-17, issue #71 was open with no PR, and the `transfer-quiz` branch did not exist.
- **Quiz:** It follows the current rules, and every answer is supported by the document. None of the suggested fixes changes a correct answer.

## Limits

- The same AI session drafted and reviewed the handoff document, so this is not a fully independent review.
- Statements sourced to `giver` rest on the giver's word.
- No tests were run.
