# Skill Index

The skills of Transfer Flow Utility. Each skill reads and writes only the handoff document in `handoffs/`, in the format of [`HANDOFF_TEMPLATE.md`](./assets/HANDOFF_TEMPLATE.md). None of them commits, pushes, approves, or merges. See the [README](../README.md) for installation and the full flow.

| Skill | Run by | When | Reads | Writes |
|---|---|---|---|---|
| [`transfer-flow`](./transfer-flow/SKILL.md) | Giver or receiver, in their own stage | Starting or resuming the complete workflow | The request, current handoff document/PR, stage context, and child skill instructions | Routes stages to the other skills; no separate state file. Child skills own document changes and confirmed PR comments |
| [`transfer-prepare`](./transfer-prepare/SKILL.md), Create mode | Giver | Starting a handoff | Chat logs, Git history, meeting notes and documents, the giver's notes | A new sourced draft `handoffs/YYYY-MM-DD-<topic>.md`, optionally including Quick Start (1-3 actions), Development Conventions and FAQ, with unsupported gaps as Open Questions and Quiz left `Pending` |
| [`transfer-prepare`](./transfer-prepare/SKILL.md), Update mode | Giver | When the giver corrects the draft, and when the receiver asks questions on the PR | The handoff document, the giver's answers, the receiver's PR comments | Changes to the same document after the giver approves them, and replies to the PR comments after the giver confirms them |
| [`transfer-quiz`](./transfer-quiz/SKILL.md), Generate mode | Giver | After the giver has corrected the draft. Run it again after the document changes (see [Usage](../README.md#giver)) | The handoff document | The Quiz section: 2-5 questions with topics and an answer key, written after the giver answers and approves the quiz |
| [`transfer-review`](./transfer-review/SKILL.md) | Giver | After the quiz is written, before opening the first handoff PR | The handoff document, its cited sources, the template, the quiz rules in `transfer-quiz` | Nothing. It reports findings as Blocker, Warning, or Suggestion in the chat |
| [`transfer-quiz`](./transfer-quiz/SKILL.md), Take mode | Receiver | After reading the handoff document in the PR | The handoff document | A Quiz result in the Review Record (Passed or Waiting for giver), and PR comments to the giver after the receiver confirms them |

Before document selection, `transfer-prepare` checks explicit source paths and revisions. It stops on missing or unverifiable targets and checks decision history before reporting an unknown alternative. `transfer-quiz` and `transfer-review` reject unsupported explicit modes without falling back. Review has no named modes.

The seven main handoff headings stay unchanged. Quick Start is an optional header-level preview; Development Conventions is an optional subsection after Current Status; FAQ is an optional subsection after Next Steps. All factual items require sources, and optional entries are omitted when unsupported.

`transfer-prepare`, `transfer-quiz`, and `transfer-review` find the handoff document the same way: the file the user names, otherwise the handoff files that have uncommitted changes or are changed on the current branch. `transfer-prepare` uses Update mode when it finds an existing handoff document for the handoff, and Create mode otherwise. `transfer-quiz` picks its mode from the request, or from the document: the Quiz section and whether the user is the Giver or the Receiver.

`transfer-flow` delegates these choices to the responsible skill. It routes PR questions through prepare Update mode and quiz revision before the receiver resumes Take. The giver decides how to handle review findings; `READY FOR HUMAN REVIEW` is not a gate, and review is not required again after the PR is open.
