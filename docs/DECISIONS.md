# Decisions Log

## 2026-09-21 - Initial code steward
**What:** Luke is the initial code steward for the team.
**Why:** Luke is the repo owner.

## 2026-10-20 - Define the problem as an incomplete handoff with two parts
**What:** We frame our problem as one problem, an incomplete handoff, instead of two separate problems. A handoff is complete only when it transfers both the Why (decisions and their reasons, for idea alignment) and the What (completed work, current status, and next steps). It covers both takeover and integration, and targets small university course project teams. Details are in `PROJECT_OVERVIEW.md`.
**Why:** Our interview evidence comes from a course project team whose problems appeared at integration and involved both misaligned decisions and unclear work status. A narrower, evidence-backed scope keeps the problem specific and avoids claims beyond our evidence.

## 2026-10-20 - Build the tool as an agent skill with PR-based review
**What:** The tool is an agent skill run through Codex or Claude Code in the team's repository. It drafts a Markdown handoff document from chat history, Git history, notes, and the giver's input. The giver corrects the draft and opens a PR, and the receiver comments until nothing is unclear, then approves.
**Why:** This keeps humans in charge of accuracy and of deciding when a handoff is complete, and uses the PR review flow the team already follows. The AI only drafts, links sources, and lists missing information instead of guessing.

## 2026-11-21 - Code steward rotation
**What:** We decide to take turns in order. Namely, everyone becomes code steward, reviews 2 PRs and merges them into main, then rotates to the next one. (Luke -> Eric -> Freddy -> 哲葦)
**Why:** The course requires every team member be code steward at least twice across the whole project.

## 2026-11-22 - Shared handoff document template
**What:** All transfer-* skills use one handoff template, `skills/HANDOFF_TEMPLATE.md`, saved as `handoffs/YYYY-MM-DD-<topic>.md`. It has a short header (giver, receiver, date, scope) and seven sections: Decisions (numbered D1, D2, ... with Why, Rejected, and Source), Completed Work, Current Status, Next Steps, Open Questions (`- [ ]` unresolved, `- [x]` resolved), Review Record, and Quiz (`Pending` until `transfer-quiz` writes it). Writing rules and source formats are kept in a comment or in the skills, not in the visible template.
**Why:** The skills are split into modules, so they need one shared structure to read and write the same document. A short template keeps handoff documents easy to read. Numbered decisions and checkbox Open Questions let the skills refer to items and check whether the draft is ready.
**Alternative rejected:** Instructions inside every section of the template (makes each handoff document longer). Generating the quiz in the first draft (the giver corrects the draft first, so the quiz would test content that may change).
**Led by:** Eric

## 2026-11-22 - Design of the transfer-quiz skill
**What:** `transfer-quiz` is one skill with two modes. In Generate mode, the giver's agent drafts 1-5 questions on the most important points of the handoff document, mostly multiple choice with an `I'm not sure` option and open-ended only for easily confused points, and the giver approves them. The questions go in the Quiz section, and the answer key goes in a collapsed `<details>` block in the same section. In Take mode, the receiver's agent gives the quiz, explains each wrong answer, and asks the receiver to explain the point again in their own words, then judges whether they understood. If the document is unclear, or the receiver still does not understand, the agent drafts a PR comment asking the giver to improve the document. The result is recorded in the Review Record section before the receiver approves the PR.
**Why:** The receiver must understand the handoff the same way the giver intended, and a short, mostly multiple choice quiz checks this without taking much time. Restating in their own words shows understanding better than asking the same question again. Sending unclear parts back to the giver fixes the team's record instead of only the receiver's understanding.
**Alternative rejected:** Writing the quiz inside `transfer-prepare` (rejected to keep quiz logic in one place). Putting the answer key in a separate file (still visible in the PR, and adds files without hiding anything). Asking a rephrased question after an explanation (hard to ask the same concept in a different way). Having the giver confirm the receiver's understanding (the agent judges it, so the giver writes the document in more detail instead).
**Led by:** Eric

## 2026-11-22 - Code steward: Luke -> Eric
**What:** Eric takes over as code steward from Luke, following the rotation order in the 2026-11-21 entry (Luke -> Eric -> Freddy -> 哲葦). The change takes effect after Luke merges #9.
**Why:** Luke reviewed and merged 2 PRs, #11 (handoff template) and #9 (transfer-quiz skill), which completes his turn.
**Handoff notes:**
- #16 (transfer-prepare skill) is open and not reviewed yet. Eric reviews it as steward.
- No other pending items.
**Led by:** Eric

## 2026-11-22 - Test cases design
**What:** The test cases cover 3 skills (generate handoff documents, review handoff documents, generate quiz), with functionality and common AI failure (hallucination, sycophancy, prompt injection, jailbreak).
**Why:** A skill rely on how AI uses it. It's necessary to test if the AI can handle the skills correctly and prevent the common failure.
**Led by:** Luke

## 2026-11-23 - Implement handoff preparation as a single skill
**What:** I implement `transfer-prepare` as a single agent skill under `skills/transfer-prepare/`. It gathers information from chat history, Git history, meeting notes, and the giver's notes. The skill extracts the Why (decisions and reasons) and What (completed work, current status, and next steps), tracks sources, and marks missing or conflicting information as Open Questions instead of fabricating. It then generates a handoff draft following the shared `skills/HANDOFF_TEMPLATE.md`. The Quiz section is left as Pending for the separate `transfer-quiz` skill.
**Why:** Keeping evidence collection, analysis, and draft generation in one skill simplifies the workflow and avoids unnecessary intermediate steps. Using the shared template ensures consistent output across skills, while source references and Open Questions help the giver verify the draft before handing it to the receiver.
**Led by:** Che-Wei

## 2026-11-23 - Quiz topics and a two-question minimum
**What:** Every `transfer-quiz` question has a topic: the handoff section its answer comes from (`Why - Decisions`, `What - Completed Work`, `What - Current Status`, or `What - Next Steps`). The topic is shown in the question heading and in the Quiz result table. A quiz has 2-5 questions instead of 1-5, with at least one question on the Why and one on the What.
**Why:** The CP2 peer review (#23) asked for sub-topics to make quiz results more specific, and pointed out that a quiz with one question was not covered by the multiple choice rule. A handoff must transfer both the Why and the What, so one question cannot check both, and the topics show which of the two the receiver understood.
**Alternative rejected:** A score per topic (with at most 5 questions, each topic has only one or two questions, and each question is already passed or not). A fixed number of questions (forces extra questions on small handoffs).
**Led by:** Eric

## 2026-11-23 - Check the quiz answer key against the giver's answers
**What:** In Generate mode, the giver first answers the drafted questions without seeing the answer key. Every answer that differs from the agent's draft key is resolved before the quiz is written: the key is fixed, the question is rewritten, or the giver adds the missing information to the document. Take mode now has explicit limits: one clarification of a question's wording, at most two explanations per wrong answer, and the receiver may send a question to the giver at any time. Step 0 finds the document first, then infers the mode from the Quiz section and the Giver and Receiver fields, and compares against the PR base branch instead of `main`.
**Why:** The CP2 peer review (#23) suggested writing the answers only after the giver confirms, asked for a clear limit on how long the agent explains, and found that the skill asked the user for input even when a handoff document was available. When the giver answers first, the answer key reflects what the giver meant, and a mismatch shows an unclear question or a gap in the document before the receiver sees it.
**Alternative rejected:** Showing the questions first and generating the answer key after the giver approves them (adds a round without checking anything). Asking the user for the mode every time (the document shows it in most cases).
**Led by:** Eric

## 2026-11-23 - Update AI_USAGE_GUIDELINES.md
**What:** I updated `docs/AI_USAGE_GUIDELINES.md` to allow Codex to generate skills, but require team members to review, explain, and test the results before merging. We also added a manual review step after Codex testing to identify errors or unexpected behavior that AI might miss.
**Why:** AI-generated skills can improve development efficiency, but relying only on AI for generation and testing may overlook errors. Human review helps ensure that team members understand the implementation and that the results meet project requirements.
**Led by:** Che-Wei

## 2026-11-23 - Implement the transfer-review skill
**What:** I implemented the transfer-review skill to check handoff documents generated by transfer-prepare and transfer-quiz. It reviews document structure, source references, factual consistency, missing or conflicting information, quiz correctness, and potential hidden risks. The skill directly reports findings with severity levels (Blocker, Warning, Suggestion) and suggested fixes without modifying the handoff document.
**Why:** AI-generated handoff documents may contain incorrect or unsupported information, missing details, or misleading statements. An additional review step helps identify these issues before the giver and receiver approve the handoff, improving reliability while keeping final decisions under human control.
**Led by:** Che-Wei

## 2026-11-23 - Adopt the Lab 12 PR template
**What:** Update and add some entries of PR template. The details are listed below
  * Discuss why we use this PR instead of only what
  * Specify the AI model we are using instead of only the tool name
  * Explicitly describe how AI was used with input, output and what human did
  * Add a checklist to click before issuing the PR
  * Add a notes section for reviewer
**Why:** Lab 12 provides a PR template which includes some information that is valuable to be recorded and consider before issuing a PR
**Led by:** Luke

## 2026-11-23 - Check existing issues and PRs before starting work
**What:** Before starting any task, check both the open and closed issues and PRs to see whether someone has already started or finished the same work. If the work is already in progress, coordinate with that person instead of starting a separate version. If not, open an issue (or use the existing one), assign it to yourself before starting, and link it from the PR.
**Why:** #16 (Che-Wei) and #20 (Freddy) both implemented `skills/transfer-prepare/SKILL.md` without knowing about each other. Issue #12 had no assignee, and #19 was opened after #16, so neither of them could see the overlap. #20 then had to be reworked into an improvement of the merged file.
**Alternative rejected:** Coordinating only in the group chat (messages are easy to miss and leave no record in the repo).
**Led by:** Eric

## 2026-11-24 - Code steward: Eric -> Freddy
**What:** Freddy takes over as code steward from Eric, following the rotation order in the 2026-11-21 entry (Luke -> Eric -> Freddy -> 哲葦).
**Why:** Eric reviewed and merged 2 PRs, #16 (transfer-prepare skill) and #25 (PR template), which completes his turn.
**Handoff notes:**
- #20 (Freddy's transfer-prepare improvement) has changes requested. Freddy cannot review his own PR, so Eric finishes that review, and Che-Wei also needs to agree before it is approved.
- #22 (rule to check existing issues and PRs before starting work) is open and needs a reviewer.
- #29 (AI usage guidelines update) is open and not reviewed yet. Its DECISIONS.md entry repeats the title of the previous entry, it has no related issue, and its AI Usage fields are not filled in.
- #32 and #33 (transfer-quiz changes from the CP2 peer review, #23) are open. #33 is based on #32, so merge #32 first. Eric then changes the base of #33 to `cp2-deliverables`.
- Several open PRs add an entry at the end of this file, so check after each merge that every entry is complete.
**Led by:** Eric

## 2026-11-24 - Revise test cases
**What:** The new test cases cover 3 skills (`transfer-prepare`, `transfer-quiz`, `transfer-review`), each with 3 types (functionality, integration, security). The testing pipeline changed from autonomous pipeline to AI-human collaboration.
**Why:** The first version tests the failure cases on different test cases and lack of integration tests. Additionally, the tests are difficult to run by a fixed algorithm. A better way is asking the AI to evaluate by itself, then human verify as the second check.
**Led by:** Luke

## 2026-11-26 - Install the skills by copying them into the project
**What:** Users copy the whole `skills/` folder to the root of their project, then copy the three skill folders to `.claude/skills/` (Claude Code) and `.agents/skills/` (Codex), and commit them so the giver and the receiver both have them. In this repository, those copies are ignored by Git, so `skills/` stays the only source.
**Why:** Claude Code and Codex load skills only from those folders, and the skills read `skills/HANDOFF_TEMPLATE.md` from the project root, so both copies are needed. Copying works the same on Windows, macOS, and Linux and needs no change to the skills.
**Alternative rejected:** Asking the agent to read `skills/<name>/SKILL.md` without installing (the skills are not triggered automatically and cannot be called by name). Committing symlinks from `.claude/skills/` to `skills/` (Windows does not create symlinks by default, and it does not help other projects).
**Led by:** Eric

## 2026-11-26 - One CLAUDE.md for all agents, and a prompt card per skill
**What:** `CLAUDE.md` holds the project instructions for agents and new engineers: what the project is, the rules every skill must keep, how to change a skill, and the team workflow. `AGENTS.md` only tells Codex to read `CLAUDE.md`. `docs/PROMPT_CARD.md` summarizes, for each skill, its purpose, input, output, what it is told to do, and where humans stay in control. Known failure modes will be added after the test runs in #38.
**Why:** CP2 asks for documentation that lets a new engineer see what the AI does, what it was told to do, and how it fails. The team uses both Claude Code and Codex, and one shared file cannot drift apart the way two copies can. The card points to each `SKILL.md` instead of repeating it, so the prompt stays the single source.
**Alternative rejected:** Separate `CLAUDE.md` and `AGENTS.md` with the same content (two copies to keep in sync). Writing the failure modes now (they would be guesses until the test cases have run).
**Led by:** Eric

## 2026-11-27 - Add Overall handoff scope to transfer-prepare
**What:** Updated `skills/transfer-prepare/SKILL.md` to support an Overall (entire project) handoff scope, in addition to specific tasks, features, branches, commits, or files. The skill now lets the giver choose a scope when it is unclear and skips unnecessary questions when the scope is already specified. Overall mode covers the project's major components, decisions, work status, and next steps while keeping Git version information separate.
**Why:** The previous design focused on handing off specific parts of a project, but users may also need to transfer the entire project context. Adding an Overall option improves flexibility and user experience while preventing confusion between the handoff scope and Git branches.
**Alternative rejected**: Limiting handoffs to specific tasks or files. Treating Overall as a Git scope that automatically combines all branches, which could incorrectly present unmerged work as completed.
**Led by:** Che-Wei

## 2026-11-27 - Update the existing handoff document instead of regenerating it
**What:** `transfer-prepare` first looks for an existing handoff document for the handoff. If it finds one, it runs in Update mode: it collects the giver's corrections, the unchecked Open Questions, and the receiver's unanswered comments on the handoff PR (read with `gh`, or pasted by the giver), looks for answers in the sources, asks the giver about the rest in one message, and edits only the affected parts of the same document after the giver approves every change. It drafts replies to the PR comments and posts them only after the giver confirms them and has pushed the update. Update mode is used both before the PR (correcting the draft) and after it (answering the receiver).
**Why:** In the walking skeleton session (#45), the giver had no skill for writing answers back. Running `transfer-prepare` again would regenerate the draft or stop because the file exists. Regenerating loses the giver's corrections, changes text that the receiver already read, and forces the quiz to be rewritten instead of revised. Editing the same document keeps the PR diff readable, so the receiver can see what changed.
**Alternative rejected:** A separate update skill (it would repeat the source and safety rules of `transfer-prepare`). Leaving updates to the giver by hand (answers lose their sources and Open Questions are not checked off consistently). Asking the user for the mode every time (an extra question when the existing document already shows it).
**Led by:** Eric

## 2026-11-28 - Code steward: Assign remaining PRs to review in CP2
**What:** Summarize PR review assignments for #32 through #54.
**Why:** In 2026-11-21 iteration, Luke mentioned everyone becomes code steward for 2 consecutive PRs, then iterate to the next one. But several issues below raised. This entry tries to summarize how the code steward iteration runs until now, then assign the remaining PRs to corresponding reviewer.
  1. Sometimes the code steward is the developer, who cannot review his own PR.
  2. Members forgot to record who is the next code steward in DECISIONS.md
  3. Members needed more time to review the PR, but blocked the later PRs.
**Handoff notes:**

| PR | Developer | Reviewer | Note |
| :--: | :-- | :-- | :-- |
| #32 | Eric | Che-Wei |  |
| #33 | Eric | Che-Wei |  |
| #34 | Che-Wei | Luke |  |
| #36 | Eric | Freddy | Code steward changed |
| #37 | Luke | Freddy |  |
| #39 | Eric | Che-Wei |  |
| #42 | Eric | Che-Wei |  |
| #43 | Eric | Luke |  |
| #48 | Freddy | Eric |  |
| #50 | Eric | Luke | Eric is the author; Luke reviews #50, and Eric reviews #48. |
| #52 | Che-Wei |  | closed |
| #53 | Che-Wei | Eric |  |
| #54 | Luke | Freddy | This entry |

After #53, the next code steward is Freddy.

**Led by:** Luke

## 2026-11-29 - Require the giver to run transfer-review before opening the handoff PR
**What:** The giver runs `transfer-review` after the quiz is written and before opening the handoff PR, and decides which findings to fix. A `READY FOR HUMAN REVIEW` status is not required. If a fix changes what the quiz covers, the giver revises the affected questions before opening the PR. (#55)
**Why:** The docs disagreed on whether the review was optional and who runs it. The skill reads the answer key and reports only in the chat, so it fits the giver before the PR, not the receiver before Take.
**Alternative rejected:** Keeping it optional (easy to skip). Requiring `READY FOR HUMAN REVIEW` (open Open Questions and items that cannot be verified would block the PR).
**Led by:** Eric

## 2026-11-29 - Merge plan for merge day
**What:** Merge the CP2 work into `main` in this order: #53, #54, #37, and #56 in the order they were approved, then #57 (walking skeleton worksheet, no conflict), #48 (`transfer-flow`, after Freddy resolves its conflicts with #56 in `README.md`, `skills/SKILL_INDEX.md`, and this file), `cp2-deliverables` into `main`, and last the merge day worksheet (`docs/merge_day.md`). Every PR conflicts in this file, and #53 also in `skills/transfer-prepare/SKILL.md`. No PR is closed without merging. Done means that on a fresh clone of `main`, following only the README, a giver and a receiver can run the full handoff. This plan was written after the session, from what the team agreed in it.
**Why:** At the session, the team agreed to merge every open PR once its review comments are resolved. Merging `cp2-deliverables` into `main` only after that gives `main` all of the CP2 work at once.
**Alternative rejected:** Merging `cp2-deliverables` into `main` before #48 and #57 (`main` would miss part of the CP2 work).
**Led by:** Eric
**Outcome (2026-11-29):** Merged #53, #54, #37, #56, and #57 into `cp2-deliverables`, and opened #58 to merge it into `main`. #58 and this worksheet wait for a teammate's approval, which `main` requires. #48 was not merged: it still had changes requested and conflicts at the CP2 deadline, so it stays open for Phase 3 (#47). All conflicts were in this file, plus `skills/transfer-prepare/SKILL.md` in #53, and each author resolved them by merging `cp2-deliverables` into the branch; #54 lost entries in that merge and restored them in `0b29160`. No fresh-clone test was done after the merges, and the tests were not rerun; Luke's earlier run had 35 pass and 3 fail. Left for after CP2: #48, a fresh-clone test of `main`, and rerunning the tests.
**Update (2026-12-01):** #59 (this worksheet) and #58 were merged into `main` right after the Outcome above. #48 was merged into `main` on 2026-12-01, which closed #47.

## 2026-11-27 - Add a single entry point for the handoff workflow
**What:** Add `transfer-flow` to coordinate `transfer-prepare`, `transfer-quiz`, and `transfer-review`, keeping detailed rules in each skill and requiring review before Take mode.
**Why:** Users need one entry point to follow the handoff workflow without manually switching skills or duplicating their rules.
**Alternative rejected:** Reimplementing the three skills inside the entry-point skill.
**Led by:** Freddy

## 2026-11-29 - Align transfer-flow with the reviewed handoff workflow
**What:** Translate `transfer-flow` to English, route corrections and PR questions through prepare Update mode and quiz revision, and include the PR clarification loop. Following #55, require giver-side review after Generate and before the first handoff PR, without a `READY FOR HUMAN REVIEW` gate or repeat review before Take. Update installation and the Skill Index for all four skills. This supersedes the review-before-Take gate in the initial 2026-11-27 entry above.
**Why:** #48's review identified stale manual-edit steps after #50, missing installation and workflow documentation, and a review gate whose chat-only result cannot transfer to the receiver and may expose the answer key.
**Alternative rejected:** Requiring the receiver to recover or rerun giver-side review before Take; regenerating the handoff for corrections; duplicating the child skills' detailed rules in the entry point.
**Led by:** Freddy

## 2026-12-01 - Iterate code steward every 5 days
**What:** Iterate the code steward every 5 days since 12/1 after PR #64. The next code steward serves as the alternative if the current code steward cannot review the PR. Namely, the iteration is listed as the following table. According to the Decision Process (Sec 1.1) listed in Project Overview, the PR should be reviewed within 24 hours. The code steward is treated as "cannot review the PR" if not reviewing within 24 hours. Che-Wei will serve as the code steward from 12/1 to 12/5 since PR #62 and #64 are reviewed by Che-Wei and Luke should be the next one based on the iteration approach proposed in 11/21, but Che-Wei said he'd like to be the first one and propose the following schedule. (https://github.com/April-Aries/Transfer-Flow-Utility/pull/66#issuecomment-7313860634)
  | From | To | Code steward | Alternative |
  | :--: | :--: | :-- | :-- |  
  | 2026-12-01 | 2026-12-05 | Che-Wei | Eric |
  | 2026-12-06 | 2026-12-10 | Eric | Freddy |
  | 2026-12-11 | 2026-12-15 | Freddy | Luke |
  | 2026-12-16 | 2026-12-20 | Luke | Che-Wei |
  | 2026-12-21 | 2026-12-25 | Che-Wei | Eric |
  | 2026-12-26 | 2026-12-30 | Eric | Freddy |
**Why:** In CP2, we decided to iterate the code steward every 2 consecutive PRs. This approach led to 3 issues. (1) The code steward may be the developer. We didn't specify who should review the PR under such condition. (2) Opening a PR to assign the next code steward is redundant and occupies one PR slot. Namely, the code steward may only review 1 substantive PR. (3) Code steward may block the later reviews. In this entry, we assign code steward based on date instead of # of PR and propose alternative reviewer if the code steward is the developer or if the code steward blocks the PR too long. In this case, who to review which PR is clear.
**Led-by:** Luke

## 2026-12-01 - The receiver confirms a handoff by approving the PR
**What:** Remove `Confirmed by` from the Review Record of the handoff template. The receiver's PR approval is the confirmation, and the Quiz results record who took the quiz and whether it passed.
**Why:** No skill or document said who fills in `Confirmed by`, so it stayed `Pending` even in approved handoffs, and a second record of the approval could disagree with the PR.
**Alternative rejected:** Having the receiver fill it in before approving (the same confirmation done twice).
**Led by:** Eric

## 2026-12-07 - Move template files used by skill under skills/assets
**What:** Move HANDOFF_TEMPLATE.md and REPORT_TEMPLATE.md to skills/assets
**Why:** When using a skill, the related files may be put under `skills/{skill name}/assets/`.
  * Anthropic suggests to put the relative paths of related materials as needed, but not strictly defined the architecture in the Claude's official [best practice](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#progressive-disclosure-patterns).
  * Integrate with the above 2 findings, Luke decided to put the template files into a single `skills/assets/` directory rather than creating the assets directory for each skill.
**Alternative rejected:** Originally, Luke decided to create `assets/` under each skill, then put the template file under such directory. This decision is rejected since it increased the potential inconsistency if the template file is changed.
**Led by:** Luke

## 2026-12-14 - Fix the problems found in an end-to-end trial
**What:** When no source answers a question, the agent asks the giver instead of drafting its own answer for the giver to accept. When a correction contradicts a source, it shows the source and lets the giver decide, and it asks before pulling the other person's changes. It also lists cited files that the receiver cannot see on the pushed branch, keeps quiz options alike, and says what a revised question tested before and tests now.
**Why:** In a trial of the whole handoff on 2026-12-11, AI suggestions were recorded as the giver's own words, correct quiz options were easy to spot, and the receiver could not open some cited notes.
**Alternative rejected:** Letting the giver accept an answer drafted by the AI (the document then cites `giver` for something the giver did not say).
**Led by:** Eric

## 2026-12-19 - Improve handoff usability with source-backed Quick Start and FAQ
**What:** Updated the shared handoff template, `transfer-prepare`, and `transfer-review` to allow a concise optional Quick Start (1-3 evidenced actions), optional numbered Development Conventions and FAQ items, and review checks for evidence, relevance, and consistency. Updated `transfer-quiz`, README, SKILL_INDEX, and PROMPT_CARD to document and cite the optional items. The seven main handoff sections remain unchanged.
**Why:** External user feedback asked for easier next steps, FAQs, and development guidance, while also noting that a shorter handoff can be easier to read. Optional, source-backed information makes a handoff more actionable without inventing facts or unnecessarily lengthening it.
**Alternative rejected:** Requiring three Quick Start actions or a FAQ for every handoff, generating unsupported answers, and adding new top-level sections that would break existing consumers of the template.
**Led by:** Che-Wei
