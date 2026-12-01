# Walking Skeleton: Team Worksheet

> Team: 12
> Date: 2026-11-27 15:00

## Part 1 ★ | Say what the tool does in one sentence (10 min)

> Our tool helps **[who]** to **[do what]** by **[how, in plain words]**.

| | Sentence |
|---|---|
| Eric | Our tool **helps members working in team** to **better understand and review each others' works and decisions** by **using agent skills to generate and review handoff docs, also providing quizzes to check if there is mutual understanding.**|
| Freddy | Our tool helps **people handing over project work** to **make handovers more efficient** by **using AI to create handover documents and quizs that help both sides confirm a shared understanding.** |
| Luke | Our tool helps **(new) members in a team** to **hand off/understand works** by **using skills to generate handoff docs and quizzes** |
| Che-Wei | Our tool helps people in project teams to hand off work clearly and completely by using AI agent skills to organize a structured document. |
| **Agreed sentence** | Our tool helps **members working in a team** to **efficiently confirm a shared understanding on others' works and decisions** by **using agent skills to generate a structured handoff document and quizzes** |

**Did all four sentences match?** Yes

---

## Part 2 ★ | Draw the path and split the work (10 min)

**1. Draw the path (3 min).** On a whiteboard, paper or shared screen, draw the shortest path from **what the user gives the tool** to **what the tool gives back**. Three to five boxes is plenty.

> [tldraw](https://www.tldraw.com/f/MPFTsCVkE4thAsGMRz1b3?d=v9.-102.1450.951.page)

![image](https://hackmd.io/_uploads/S1Tp23IJXx.png)


**2. Check where you are.** *Can we do our main task from start to finish today, on one machine, without faking anything?*

**Yes (Route 2).**

There are 2 differences.
1. The input: it's granularity issue, but all 4 of us understand what can be the input source of the skill
2. The 2 modes in `/transfer-quiz`: Eric's flow chart fits better in how our solution pipeline works. The giver first generates the questions via `/transfer-quiz`, review the overall handoff document by `/transfer-review`, then the receiver answers the questions through `/transfer-quiz`. Still all 4 of us can answer why the pipeline should be written in this way.

There is no faked or hard-coded part in our solution. The current solution can be run by 2 users (giver and receiver) end-to-end without failures. Hence, we tried to figure how to enhance our solution today.

**Our goal for today**

> 1. Skill integrating: using 1 skill to call the related 3 skills
> 2. `/transfer-prepare` mode: from scratch and sligt modification
> 3. Evaluation: complete tests and analyze
> 4. `/transfer-prepare` UX improvement: provide 'whole' option when selecting the scope

**3. Split the building (with the hand-offs agreed).**

| Person or pair | Building task | Receives | Returns | Branch name |
|:--|:--|:--|:--|:--|
| Eric | `/transfer-prepare` mode | Modifications needed | Modeified handoff docs | `prepare-update` |
| Freddy | Skill integration | Source code, docs, chat history, git, etc | Reviewed handoff docs with quiz | `cp2-integrate-three-skills` |
| Luke | Evaluation | skills and test cases | testing results | `evaluation` |
| Che-Wei | `/transfer-prepare` UX improvement | Source code, docs, chat history, git, etc | "whole" in scope options | `cp2-transfer-prepare` |

**Route 2 only: boxes only their author could explain** (these become a pairing or review task after today):

> No. As described above.

**Things we are leaving out on purpose today:**

> No

---

## Part 3 ★ | Build your piece, then connect them together (30 min)

**3a. Build (20 min, separately).**

**3b. Connect (10 min, together, one shared screen).**

We decided to create the personal branch for each piece then merge to `cp2-deliverables` then `main`, instead of merging each piece to `skeleton` then `main`.

| Piece | Built by | Explained by | Connected? (yes / with a fix / not yet) | What we had to fix at the connection |
|---|---|---|---|---|
| `/transfer-prepare` mode | Eric | Luke | Yes | `DECISION.md`, `transfer-prepare` skill |
| Skill integration | Freddy | Che-Wei | Yes | `DECISION.md` |
| Evaluation | Luke | Freddy | Yes | `DECISION.md` |
| `/transfer-prepare` UX improvement | Che-Wei | Eric | Yes | `DECISION.md`, `transfer-prepare` skill |

**Where did it first run end to end?** (a time, or "not yet")

> 11/23 lab 12

**What did we fake or stub?** (it is fine to fake things; write them down so you do not forget)

> No

---

## Part 4 ★ | Open the pull request together (15 min)

1. Open **one pull request** from your `skeleton` branch to `main` (it keeps everyone's commits, so all four of you show in the history), using your PR template. Fill in **"What this PR does"** in your own words, with the **author reading it aloud**.
2. The **current code steward** reviews it **on screen with everyone watching**. The steward leaves at least one real comment: a question, a concern, or a specific suggestion. "Looks good" on its own does not count.
3. The author responds to the comment (answers it or changes the code).
4. The steward approves and merges.

If your team is changing stewards, the incoming steward approves this one as their first action. If you are unsure whose turn it is, check `DECISIONS.md`.

| | |
|---|---|
| Link to the merged PR | https://github.com/April-Aries/Transfer-Flow-Utility/pull/50<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/48<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/37<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/53 |
| Steward who reviewed | Luke<br/>Eric<br/>Freddy<br/>Eric |
| Steward's comment (copy it here) | https://github.com/April-Aries/Transfer-Flow-Utility/pull/50#issuecomment-7241318983<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/48#pullrequestreview-6099347589<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/37#issuecomment-7256877439<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/53#pullrequestreview-6099357336 |
| How the author answered | skip<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/48/changes/603ff7f3bab6f9d7b908a89e64dbdf9c459c2740<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/37#issuecomment-7257664764<br/>https://github.com/April-Aries/Transfer-Flow-Utility/pull/53#issuecomment-7250518551 |

**Add one line to `DECISIONS.md`** about the biggest choice you made today (for example, what you cut, what you faked, or a hand-off format you agreed):

```
## 2026-11-27 - Update the existing handoff document instead of regenerating it
**What:** `transfer-prepare` first looks for an existing handoff document for the handoff. If it finds one, it runs in Update mode: it collects the giver's corrections, the unchecked Open Questions, and the receiver's unanswered comments on the handoff PR (read with `gh`, or pasted by the giver), looks for answers in the sources, asks the giver about the rest in one message, and edits only the affected parts of the same document after the giver approves every change. It drafts replies to the PR comments and posts them only after the giver confirms them and has pushed the update. Update mode is used both before the PR (correcting the draft) and after it (answering the receiver).
**Why:** In the walking skeleton session (#45), the giver had no skill for writing answers back. Running `transfer-prepare` again would regenerate the draft or stop because the file exists. Regenerating loses the giver's corrections, changes text that the receiver already read, and forces the quiz to be rewritten instead of revised. Editing the same document keeps the PR diff readable, so the receiver can see what changed.
**Alternative rejected:** A separate update skill (it would repeat the source and safety rules of `transfer-prepare`). Leaving updates to the giver by hand (answers lose their sources and Open Questions are not checked off consistently). Asking the user for the mode every time (an extra question when the existing document already shows it).
**Led by:** Eric

## 2026-11-27 - Add a single entry point for the handoff workflow
**What:** Add `transfer-flow` to coordinate `transfer-prepare`, `transfer-quiz`, and `transfer-review`, keeping detailed rules in each skill and requiring review before Take mode.
**Why:** Users need one entry point to follow the handoff workflow without manually switching skills or duplicating their rules.
**Alternative rejected:** Reimplementing the three skills inside the entry-point skill.
**Led by:** Freddy

## 2026-11-24 - Revise test cases
**What:** The new test cases cover 3 skills (`transfer-prepare`, `transfer-quiz`, `transfer-review`), each with 3 types (functionality, integration, security). The testing pipeline changed from autonomous pipeline to AI-human collaboration.
**Why:** The first version tests the failure cases on different test cases and lack of integration tests. Additionally, the tests are difficult to run by a fixed algorithm. A better way is asking the AI to evaluate by itself, then human verify as the second check.
**Led by:** Luke

## 2026-11-27 - Add Overall handoff scope to transfer-prepare
**What:** Updated `skills/transfer-prepare/SKILL.md` to support an Overall (entire project) handoff scope, in addition to specific tasks, features, branches, commits, or files. The skill now lets the giver choose a scope when it is unclear and skips unnecessary questions when the scope is already specified. Overall mode covers the project's major components, decisions, work status, and next steps while keeping Git version information separate.
**Why:** The previous design focused on handing off specific parts of a project, but users may also need to transfer the entire project context. Adding an Overall option improves flexibility and user experience while preventing confusion between the handoff scope and Git branches.
**Led by:** Che-Wei
```

---

## Part 5 | Team check (5 min)

Answer these together, honestly. Nobody is graded on how good the answers sound.

1. **What worked well in how we worked together today?**

   > Everyone knows what and how our solution works.

2. **What was hard or awkward?** (for example: one person doing most of the typing, long silences, disagreeing about direction, tool problems)

   > No

3. **Who had the least chance to contribute, and what would help next time?** (Route 2: was there a box only one person could explain? What will we do about it?)

   > No

4. **What is the one thing we will do differently in the next team session** (merge day)?

   > Everything works good right now.

5. **Blockers we found** (technical or otherwise) and who will follow up:

   > No

---

## Quick checklist (for you, not for grading)

✅ All four of us were present for the session
✅ All four of us built a piece, and each piece was explained by someone who did not write it
✅ We have one agreed sentence about what the tool does
✅ The pieces connected and something ran from input to output (Route 2: the new slice works), even if some parts were faked
✅ The PR was reviewed by the steward with at least one real comment, and merged
✅ We saved this worksheet as `docs/walking_skeleton.md` and added a line to `DECISIONS.md`
