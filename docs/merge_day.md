# Merge Day: Team Worksheet

> Team: 12
> Date: 2026-11-29
> Present: Eric, Freddy, Luke, Che-Wei (all four)
> Note: The merge plan below was written after the session, from what we agreed in it. During the session we agreed to merge every open PR once its review comments are resolved.

## Part 0 ★ | The steward's merge plan (before the session, ~15 min, the current code steward)

The plan is recorded in [`DECISIONS.md`](./DECISIONS.md) under "2026-11-29 - Merge plan for merge day".

**List every open branch and pull request:**

| # | Branch / PR | What it does (one line) | Author | Ready? (yes / needs work / close it) | Touches the same files as… |
|---|---|---|---|---|---|
| 1 | #53 `cp2-transfer-prepare` | Overall handoff scope in `transfer-prepare` | Che-Wei | yes | every PR (`docs/DECISIONS.md`) |
| 2 | #54 `code_steward` | Code steward summary and reviewer assignment | Luke | yes | every PR (`docs/DECISIONS.md`) |
| 3 | #37 `cp2-testcases` | Test cases and the first test results | Luke | yes | every PR (`docs/DECISIONS.md`) |
| 4 | #56 `review-before-pr` | Giver runs `transfer-review` before opening the handoff PR | Eric | yes | #48 (`README.md`, `skills/SKILL_INDEX.md`), every PR (`docs/DECISIONS.md`) |
| 5 | #57 `walking-skeleton` | Walking skeleton worksheet | Luke | yes | None |
| 6 | #48 `cp2-integrate-three-skills` | `transfer-flow` skill that runs the other three skills | Freddy | needs work (changes requested, conflicts with `cp2-deliverables`) | #56 (`README.md`, `skills/SKILL_INDEX.md`), every PR (`docs/DECISIONS.md`) |
| 7 | `cp2-deliverables` -> `main` | All CP2 work into `main` (still at CP1) | Eric | yes, after #1-#6 | None (no conflict with `main`) |
| 8 | Merge day PR `merge-day` -> `main` | This worksheet and the merge plan outcome | Eric | yes, last | `docs/DECISIONS.md` |

**Merge order** (and why this order: for example "small and independent first", "the shared data model before the features that use it"):

> 1. #53, #54, #37, #56: in the order they were approved.
> 2. #57: it only adds a document and has no conflict.
> 3. #48: it must first merge `cp2-deliverables` and resolve its conflicts with #56.
> 4. `cp2-deliverables` -> `main`: only after every CP2 PR is in, so `main` gets all of the CP2 work at once.
> 5. Merge day PR: last, because it records the outcome of the merges above.

**Conflicts we expect** (which files, between which PRs):

> `docs/DECISIONS.md` between every PR, because each one adds an entry at the end. #53 with `cp2-deliverables`: `skills/transfer-prepare/SKILL.md`. #48 with #56: `README.md` and `skills/SKILL_INDEX.md`.

**What "done" means today** (one sentence: what must run end to end?):

> On a fresh clone of `main`, following only the README, a giver and a receiver can run the full handoff: `transfer-prepare` -> `transfer-quiz` Generate -> `transfer-review` -> handoff PR -> `transfer-quiz` Take.

**PRs we will close without merging, and why:**

> None.

---

## Part 1 | Agree the plan (5 min)

Read the steward's plan together. Change the order if someone sees a problem. Then decide who **drives** (types) for each merge: rotate so at least three of you drive.

| Merge # | Driver | Reviewer on screen |
|---|---|---|
| 1 (#53) | Eric | Eric |
| 2 (#54) | Freddy | Freddy |
| 3 (#37) | Freddy | Freddy |
| 4 (#56) | Che-Wei | Che-Wei (merged without an approve review on GitHub) |
| 5 (#57) | Che-Wei | Che-Wei |
| 6 (#48) | Not merged (left for Phase 3) | - |
| 7 (`cp2-deliverables` -> `main`, #58) | Eric | Waiting for a teammate's approval (`main` requires one) |
| 8 (merge day PR) | Eric | Waiting for a teammate's approval |

---

## Part 2 ★ | Merge one at a time (about 35 min)

| # | PR | Conflicts? (where) | How we resolved them | Tests after merge (pass / fail) | App runs on `main`? |
|---|---|---|---|---|---|
| 1 | #53 | `docs/DECISIONS.md`, `skills/transfer-prepare/SKILL.md` | Che-Wei merged `cp2-deliverables` into the branch (`2639111`) and fixed `SKILL.md` (`defac38`) | See note below | See note below |
| 2 | #54 | `docs/DECISIONS.md` | Freddy merged `cp2-deliverables` into the branch (`cb06ab1`). Entries lost in that merge were restored in `0b29160` | See note below | See note below |
| 3 | #37 | `docs/DECISIONS.md` | Freddy merged `cp2-deliverables` into the branch (`b1cd401`) | See note below | See note below |
| 4 | #56 | `docs/DECISIONS.md` | Eric merged `cp2-deliverables` into the branch and resolved only the conflict, keeping both entries (`019608f`) | See note below | See note below |
| 5 | #57 | None | - | Not rerun | Not checked |
| 6 | #48 | Not merged: changes requested, conflicts in `README.md`, `skills/SKILL_INDEX.md`, `docs/DECISIONS.md` | Left for Phase 3 because of the CP2 deadline | - | - |
| 7 | `cp2-deliverables` -> `main` (#58) | None | - | Not rerun | Not checked |

Note: We did not rerun the tests or the skills after each merge. Luke's test run on 2026-11-29 (35 pass, 3 fail) used the `cp2-testcases` branch at `96c9961`, before #53, #54, #56, and #57 were merged.

---

## Part 3 ★ | The fresh-clone test (10 min)

| | |
|---|---|
| Who did it | Not done after the merges. Luke ran the test suite earlier on 2026-11-29 |
| Did the README work without help? (yes / partly / no) | Not tested on a fresh clone |
| What was missing from the README? | Not tested on a fresh clone |
| Did the main task work end to end? | Not on a fresh clone of `main`. Luke's test run covered `transfer-prepare`, `transfer-quiz`, and `transfer-review` on the `cp2-testcases` branch at `96c9961`: 35 pass, 3 fail (U21, U28, U29). See [`tests/results/2026-11-29-test-cases-unit.md`](../tests/results/2026-11-29-test-cases-unit.md) |
| Any API key or setup step that only one person knows? | No |

---

## Part 4 ★ | Record the outcome (5 min)

The outcome is recorded under the merge plan in [`DECISIONS.md`](./DECISIONS.md).

**Team check** (honestly, in a line each):

1. What made merging harder than it needed to be? (for example: long-lived branches, big PRs, two people editing the same file)
    > Almost every PR adds an entry to the end of `docs/DECISIONS.md`, so they conflict with each other. While resolving one of these conflicts in #54, some entries were lost and had to be restored (`0b29160`).
2. One habit we will change for Phase 3:
    > Assign reviewer once opening the PR so that the reviewer order will not be blocked or messy if one reviews slowly.
3. Could each of us run the prototype and do the main task without help? If not, who will practise with whom before CP2?
    > Yes.

---

## Quick checklist (for you, not for grading)

- [ ] The merge plan was in `DECISIONS.md` before the session started (written after the session, see the note at the top)
- [x] All four of us were there
- [ ] Every open PR was merged or closed with a reason (#48 stays open for Phase 3)
- [ ] Tests and the app were run on `main` after each merge
- [ ] Someone other than the steward ran the fresh-clone test
- [x] The outcome is written under the merge plan
- [x] This worksheet is saved as `docs/merge_day.md`
