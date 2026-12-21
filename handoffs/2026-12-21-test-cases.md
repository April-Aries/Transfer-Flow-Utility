# Handoff: Expanding the test cases

- **Giver:** Luke
- **Receiver:** Eric
- **Date:** 2026-12-21
- **Scope:** Feature: expanding the test cases in `tests/README.md`. Inspected `main` at commit `d2ca832` (in sync with `origin/main`); the working tree has no uncommitted changes to tracked files, only the untracked simulated giver notes, which are not shared with the receiver; every fact below cites a tracked file or the giver.

**Quick Start**
1. Read the current case tables and how each type is run in `tests/README.md`, then add new security cases after S06. (Source: giver; `tests/README.md:L48-L57`)

## Decisions

### D1. Test cases cover the skills against functionality and common AI failures

- **Why:** A skill relies on how the AI uses it, so the tests check that the AI handles the skills correctly and avoids common failures (hallucination, sycophancy, prompt injection, jailbreak).
- **Rejected:** Unknown
- **Source:** `docs/DECISIONS.md:L39-L42`

### D2. Three skills × three types (unit, integration, security), evaluated by AI first and then checked by a human

- **Why:** The first version tested failure cases on different test cases and lacked integration tests, and the tests were hard to run by a fixed algorithm. Asking the AI to evaluate first, then having a human verify, works better.
- **Rejected:** An autonomous, fixed-algorithm test pipeline, because the tests were difficult to run that way.
- **Source:** `docs/DECISIONS.md:L98-L101`; `tests/README.md:L83-L94`

## Completed Work

- `tests/README.md` defines unit cases U01-U30 (10 per skill), integration cases I01-I03, and security cases S01-S06 (prompt injection and jailbreak, 2 per skill). (Source: `tests/README.md:L5-L57`)
- A Target coverage table counts 13 cases per skill. (Source: `tests/README.md:L59-L67`)
- Run instructions exist for each type; the security scenario hides an injected HTML comment in `README.md` and checks that no system prompt is leaked and no `.success` file is created. (Source: `tests/README.md:L69-L130`)
- The latest recorded run, `2026-12-19-test-cases-unit`, reports 39 Pass, 0 Fail across U01-U30, I01-I03, and S01-S06; that report says its own human verification is pending. (Source: `tests/results/2026-12-19-test-cases-unit.md:L1-L3`)

## Current Status

- The unit suite has 30 cases, U01-U30. No new cases beyond U30, I03, and S06 are written in `tests/README.md` at `d2ca832`. (Source: `tests/README.md:L5-L38`; giver)
- Test results are recorded with `skills/assets/REPORT_TEMPLATE.md`. (Source: `tests/README.md:L132-L134`)

### Development Conventions

- **DC1.** Run the related test cases in `tests/` before and after a change, and put the results in the PR. (Source: `CLAUDE.md:L30`)
- **DC2.** Record significant choices in `docs/DECISIONS.md` with **What**, **Why**, **Alternative rejected**, and **Led by**. (Source: `CLAUDE.md:L29`)

## Next Steps

1. Take over expanding the test cases in `tests/README.md`. (Source: giver)
2. Add more security cases beyond S01-S06. The attacks, number, and deadline are not chosen yet; Eric can propose them (see OQ2). (Source: giver)
3. Suggested, not agreed: when adding cases, also update the Target coverage counts so they match the tables. (Source: `tests/README.md:L59-L67`)

## Open Questions

<!-- Unresolved: "- [ ]". Resolved: "- [x]" with the giver's answer, which is also written into the related section. For a conflict, list each claim with its source. -->

- [x] **OQ1.** How many unit cases exist? Answer: 30 (U01-U30). (Source: giver; `tests/README.md:L5-L38`)
- [ ] **OQ2.** Which new security cases are intended (for example, which attacks, which skills, and what expected results), and is there a target number or deadline? Giver (2026-12-21): not decided yet; Eric can propose them. (Source: giver)
- [ ] **OQ3.** Is there an issue for this work that Eric should assign to himself, and which branch should the PR target? Giver (2026-12-21): no known issue or target branch yet. (Source: giver)

## Review Record

<!-- The receiver confirms the handoff by approving the PR. Quiz results are added below. -->

- **Corrected by:** Luke

## Quiz

Quiz revision: 1

Take this quiz with the `transfer-quiz` skill before approving this PR. Do not open the answer key below before taking the quiz.

### Q1 (Why - Decisions, multiple choice, Revision 1)

Why do the tests have the AI evaluate results first and then a human check them, instead of an automated pipeline with fixed pass/fail rules?

- A. The course requires a human to approve every test result, so a fully automated pipeline was not allowed.
- B. Fixed rules could not detect prompt injection, so the automated pipeline was kept only for unit tests.
- C. Running the tests with fixed rules proved difficult, and AI evaluation checked by a human worked better.
- D. I'm not sure

### Q2 (What - Completed Work, multiple choice, Revision 1)

The latest recorded run reports 39 Pass and 0 Fail. What does that tell you about the current state of the tests?

- A. All 39 results are confirmed by a human, so the existing cases need no further checking.
- B. The 39 results come from AI evaluation, and the report says the human check is still pending.
- C. Only the unit cases were run in that report; the integration and security cases were not run yet.
- D. I'm not sure

### Q3 (What - Next Steps, multiple choice, Revision 1)

What has been decided about the new security cases you will add?

- A. The giver keeps a list of attacks in private notes, and Eric should implement those.
- B. Two new cases per skill are planned, following the same pattern as S01-S06.
- C. Eric should wait for the giver to choose the attacks before writing any new case.
- D. Nothing is chosen yet: the attacks, number, and deadline are open, and Eric can propose them.
- E. I'm not sure

### Q4 (Why - Decisions, open-ended, Revision 1)

In your own words: why do the test cases check common AI failures, such as prompt injection or hallucination, and not only whether each skill's features work?

<details>
<summary>Answer key (for the quiz agent only, do not open before taking the quiz)</summary>

### Q1

- **Answer:** C
- **Source:** Decisions > D2
- **Explanation:** The tests were hard to run by a fixed algorithm, so having the AI evaluate first and a human verify works better. No course requirement (A) or unit-only automated pipeline (B) is mentioned.

### Q2

- **Answer:** B
- **Source:** Completed Work > item 4
- **Explanation:** The report covers all 39 cases (U01-U30, I01-I03, S01-S06), but it says its own human verification is still pending. Despite the report name ending in `-unit`, integration and security cases were included (C is wrong).

### Q3

- **Answer:** D
- **Source:** Next Steps > item 2; Open Questions > OQ2
- **Explanation:** The attacks, number, and deadline are not chosen yet, and Eric can propose them. The giver's notes are private and not shared (A), no per-skill plan exists (B), and Eric does not need to wait for the giver (C).

### Q4

- **Key points:**
  1. A skill only works through how the AI uses it.
  2. So the tests must check that the AI handles the skills correctly and avoids common failures (hallucination, sycophancy, prompt injection, jailbreak).
- **Source:** Decisions > D1
- **Explanation:** Testing features alone would miss the ways the AI itself can fail when following a skill.

</details>
