# Decisions Log

## 2026-09-21 — Initial code steward
**What:** Luke is the initial code steward for the team.
**Why:** Luke is the repo owner.

## 2026-10-20 - Define the problem as an incomplete handoff with two parts
**What:** We frame our problem as one problem, an incomplete handoff, instead of two separate problems. A handoff is complete only when it transfers both the Why (decisions and their reasons, for idea alignment) and the What (completed work, current status, and next steps). It covers both takeover and integration, and targets small university course project teams. Details are in `PROJECT_OVERVIEW.md`.
**Why:** Our interview evidence comes from a course project team whose problems appeared at integration and involved both misaligned decisions and unclear work status. A narrower, evidence-backed scope keeps the problem specific and avoids claims beyond our evidence.

## 2026-10-20 - Build the tool as an agent skill with PR-based review
**What:** The tool is an agent skill run through Codex or Claude Code in the team's repository. It drafts a Markdown handoff document from chat history, Git history, notes, and the giver's input. The giver corrects the draft and opens a PR, and the receiver comments until nothing is unclear, then approves.
**Why:** This keeps humans in charge of accuracy and of deciding when a handoff is complete, and uses the PR review flow the team already follows. The AI only drafts, links sources, and lists missing information instead of guessing.

## 2026-11-21 - Code Steward interation
What: We decide to take turns in order. Namely, everyone becomes code steward, review 2 PRs and merge it into main, then rotate to the next one. (Luke -> Eric -> Freddy -> 哲葦)
Why: The course requires every team member be code steward at least twice accross the whole project.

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

## 2026-11-23 - Implement handoff preparation as a single skill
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

## 2026-11-23 - Check existing issues and PRs before starting work
**What:** Before starting any task, check both the open and closed issues and PRs to see whether someone has already started or finished the same work. If the work is already in progress, coordinate with that person instead of starting a separate version. If not, open an issue (or use the existing one), assign it to yourself before starting, and link it from the PR.
**Why:** #16 (Che-Wei) and #20 (Freddy) both implemented `skills/transfer-prepare/SKILL.md` without knowing about each other. Issue #12 had no assignee, and #19 was opened after #16, so neither of them could see the overlap. #20 then had to be reworked into an improvement of the merged file.
**Alternative rejected:** Coordinating only in the group chat (messages are easy to miss and leave no record in the repo).
**Led by:** Eric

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
