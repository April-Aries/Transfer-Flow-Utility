# Prompt Card

What the AI in Transfer Flow Utility does, what it is told to do, and where humans stay in control. The prompts are the `SKILL.md` files in `skills/`. This card summarizes them. When the card and a `SKILL.md` disagree, the `SKILL.md` is what the agent follows, and the card should be fixed.

## Overview

- **Where the AI runs:** in the user's own Claude Code or Codex session, inside the team's repository. The project does not call a model API itself, so the model is whatever the user's agent uses.
- **Prompts:** three stage skills and one entry point, `transfer-flow`, that runs them in order. The agent loads a skill when the user calls it or when the request matches its description. [`CLAUDE.md`](../CLAUDE.md) holds the rules that all skills share.
- **Shared format:** every skill reads and writes the handoff document defined in [`skills/assets/HANDOFF_TEMPLATE.md`](../skills/assets/HANDOFF_TEMPLATE.md).
- **What the AI never does:** decide that a handoff is complete, commit, push, approve, or merge. It posts a PR comment only after the user confirms it.

## `transfer-flow`

Prompt: [`skills/transfer-flow/SKILL.md`](../skills/transfer-flow/SKILL.md)

| | |
|---|---|
| **Purpose** | One entry point for the whole handoff, so the giver and the receiver do not have to know which skill to call at each step. |
| **Run by** | The giver or the receiver, each in their own session, to start or resume the handoff. |
| **Input** | The user's request and materials, the existing handoff document or PR when resuming, and the `SKILL.md` of each stage skill. |
| **Output** | Nothing of its own. The stage skills write the document and post PR comments under their own rules. |

**What it is told to do**

- Read each stage skill's full instructions before running that stage, and leave the stage's rules, questions, and confirmations to that skill.
- Run the stages in the order of the README: draft, correct with Update mode, generate the quiz, giver review before the first PR, the PR comment loop with Update mode and quiz revision, then Take.
- When resuming, reuse the existing document and PR instead of drafting again, and ask only which stage or document to continue if that is unclear.
- Do not treat a draft, a quiz, or a review as a finished handoff. Report an approval only when it can be verified on the PR.
- Keep the answer key and the giver's review findings out of the receiver's session.

**Human control points:** the same as in each stage skill. The flow grants no extra permissions, and the giver still commits, pushes, and opens the PR.

## `transfer-prepare`

Prompt: [`skills/transfer-prepare/SKILL.md`](../skills/transfer-prepare/SKILL.md)

| | |
|---|---|
| **Purpose** | Draft a handoff document that covers both the Why and the What, so the giver does not start from a blank page, and keep that same document up to date as the giver corrects it and answers the receiver's questions. |
| **Run by** | The giver, at the start of a handoff (Create mode), and after each round of corrections or receiver questions (Update mode). |
| **Input** | From the giver: the handoff scope (Overall, a task or feature, a branch or commit, or files and directories), and who the giver and the receiver are. Chat logs, meeting notes, documents, and the giver's notes as `.txt` or `.md` files; Git history of the related branch, commits, or paths. In Update mode, also the existing document, the giver's answers, and the receiver's comments on the PR. |
| **Output** | Create mode: a new file `handoffs/YYYY-MM-DD-<topic>.md` with seven main sections and Quiz `Pending`; may include a short, source-backed Quick Start, Development Conventions, and FAQ when useful. Update mode: changes to the same file and draft PR replies. |

**What it is told to do**

- Look for an existing handoff document first, pick Create or Update mode, and tell the giver which one.
- Use the scope the giver states or the request makes clear. If it is still unclear, ask once before drafting: the scope is the only question asked before the draft. For an Overall handoff, summarize by major component and point to the decision log instead of copying it.
- Draft first, then ask all open questions in one message. List the cited files that the receiver cannot see on the pushed branch: files not tracked by Git, and files with changes that are not committed or pushed. Write `Unknown` for a giver or receiver that is not given, instead of guessing from Git authorship.
- Pair every fact with its source in the template's formats. Record the inspected branch, HEAD commit, and whether uncommitted changes are included.
- Ignore commits and messages that are not about the handoff.
- Tell reported progress, code observations, and execution results apart. Do not claim that something runs unless a result shows it.
- Verify explicit paths at the selected revision and stop on missing or unverifiable targets before creating or updating a document. Trace decisions through the decision log, scoped documentation and available history, including why earlier approaches were dropped.
- When a reason or rejected alternative is missing, write `Unknown` or add an Open Question instead of guessing. When sources conflict, list every claim with its source and do not pick one.
- Label its own suggestions in Next Steps as "Suggested, not agreed".
- Keep the handoff concise: Quick Start mirrors 1-3 supported Next Steps; optional `Current Status > DC1` conventions and `Next Steps > FAQ1` answers have sources and do not duplicate existing content. Missing answers stay in Open Questions.
- Use known receiver background to explain critical tooling terms briefly. If unknown and the jargon could block the first task, ask the giver once with the post-draft questions; do not interrupt drafting or infer expertise.
- In Create mode, stop instead of overwriting an existing file.
- In Update mode, first check whether the local branch is behind the PR, and pull only after the giver agrees. When a correction conflicts with a source, show the giver the source and let the giver decide: replace the item, or keep both claims as an Open Question. Edit only the affected parts of the same document, keep the existing IDs, never write an answer the giver did not give and no source supports, never draft an answer for the giver to accept, and show every change before writing it. Replies to PR comments contain only the giver's answer and what changed. Post them only after the giver confirms them and has pushed the update.

**Human control points:** the giver chooses the scope and the inputs, approves every change to the document, answers the Open Questions and the receiver's questions, and confirms each PR reply before it is posted.

## `transfer-quiz`

Prompt: [`skills/transfer-quiz/SKILL.md`](../skills/transfer-quiz/SKILL.md)

| | |
|---|---|
| **Purpose** | Check that the receiver understood the handoff the way the giver meant it, before the receiver approves the PR. |
| **Run by** | The giver (Generate mode) after correcting the draft and after each later change; the receiver (Take mode) after reading the document. |
| **Input** | The handoff document. |
| **Output** | Generate mode: the Quiz section, with an answer key in a `<details>` block. Take mode: a Quiz result in the Review Record (`Passed` or `Waiting for giver`), and PR comments for the giver. |

Before document lookup, reject unsupported explicit modes and stop. Infer Generate or Take only when no mode is specified.

**Before either mode:** check whether the local branch is behind the PR, and pull only after the user agrees.

**What it is told to do: Generate mode**

- Do not start while Open Questions are unresolved, unless the giver says they do not matter to the receiver.
- Write 2-5 questions on the points where a misunderstanding would do real damage: decisions and their reasons first, then current status, next steps, and easily confused points. At least one question on the Why and one on the What. No trivia, and no questions added just to reach five.
- Label each question with its topic, the section its answer comes from, such as `Why - Decisions`.
- Use multiple choice for at least half of the questions, always with an `I'm not sure` option. Write the options with similar length and detail, so that the receiver cannot pick the correct one just because it stands out, for example because it is the only long or specific option.
- Every answer must be supported by the document alone. If it is not, ask the giver to add the information to the document instead of hiding it in the answer key.
- Show the giver the questions without the answer key and ask the giver to answer them first. Resolve every difference by fixing the key, rewriting the question, or asking the giver to add to the document. Write the quiz only after the giver approves it.
- When the document changes, revise only the affected questions and raise their revision number. A revised question keeps testing its point unless the giver agrees to drop it.

**What it is told to do: Take mode**

- Show all questions at once, without hints, and never show the answer key before the receiver answers.
- Clarify the wording of a question at most once. Do not answer questions about the content until the answers are in.
- For each wrong answer, first decide whether the receiver misunderstood or the document is unclear.
- If the receiver misunderstood: explain with a quote from the document, then ask the receiver to restate the point in their own words. Explain at most twice.
- If the document or the question is unclear, the receiver still does not understand, or the receiver asks for the giver: draft a PR comment for the giver, post it only after the receiver confirms, and record the reason (`document unclear`, `question unclear`, `still not understood`, or `receiver asked`).
- Never treat an unclear document as the receiver's mistake.

**Human control points:** the giver owns the questions and the answer key. The receiver confirms every PR comment and decides whether to approve the PR.

## `transfer-review`

Prompt: [`skills/transfer-review/SKILL.md`](../skills/transfer-review/SKILL.md)

| | |
|---|---|
| **Purpose** | A check of the handoff document before the receiver sees it, to catch errors that the giver might miss. |
| **Run by** | The giver, after the quiz is written and before opening the handoff PR for the first time. It is required, but its status does not block the PR. |
| **Input** | The handoff document, its cited sources, Git history, the template, and the quiz rules in `transfer-quiz`. |
| **Output** | Findings in the chat only, each with an ID (R1, R2, ...), location, issue, evidence, impact, and suggested fix, ranked as Blocker, Warning, or Suggestion. An overall status: `NEEDS CORRECTION`, `NEEDS VERIFICATION`, or `READY FOR HUMAN REVIEW`. It does not change the document. |

**What it is told to do**

- Reject unsupported execution modes before document lookup. Review has a single workflow.
- Find the handoff document the same way as the other skills, and check the structure against the actual template file. Verify apparent text corruption using the explicit file encoding before reporting it.
- Check that each cited source exists and supports its claim. Classify each claim as Supported, Unsupported, or Not verified, and prefer Not verified when the evidence is insufficient. A commit message alone does not prove that a feature works.
- Look for decisions without reasons, unverified completion claims, missing blockers, vague next steps, Open Questions marked resolved without an answer, and exposed secrets.
- Check optional Quick Start, Development Conventions and FAQ placement, numbering, citations, relevance and consistency; flag excessive duplication and unexplained critical jargon when relevant to the receiver. Do not require optional content when evidence is missing.
- Check the quiz against the rules in `transfer-quiz`, and check that its questions match the document and do not depend on unresolved Open Questions. If the quiz is still `Pending`, report that the quiz review was not done.
- Never give `READY FOR HUMAN REVIEW` when the quiz is missing or a check could not be completed.
- Use read-only inspection. Do not run project scripts or modify code.
- After the findings, tell the giver to fix the ones they agree with (by hand or with `transfer-prepare` Update mode), to revise the affected quiz questions, and then to open the PR without running review again.

**Human control points:** the giver decides which findings to fix and when to open the PR. The result is a report, not an approval.

## Known failure modes

To be added after the test runs in #38 and the team's review of the results.
