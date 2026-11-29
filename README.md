# Transfer Flow Utility

Transfer Flow Utility is a human-in-the-loop tool that helps members of small course project teams hand off work completely, including both the reasons behind decisions and the current state of the work.

## Problem

Small university course project teams often divide the work at the start and coordinate through chat apps. When work moves from one member to another, either when a teammate takes over a piece of work or when parallel parts are combined at integration, important information gets lost:

- **Why (idea alignment):** the decisions behind the work and the reasons for them. Without this, members may understand the same thing differently.
- **What (work status):** what has been done, its current status, and what should happen next.

A handoff is complete only when both are transferred. See the [Project Overview](./docs/PROJECT_OVERVIEW.md) for interview evidence and details.

## Approach

The tool is a set of agent skills, run through Codex or Claude Code in the team's repository. Use `transfer-flow` to coordinate the full workflow or run each stage separately:

1. Draft a structured handoff document from chat history, Git history, notes, and the input of the person handing off.
2. Cover decisions and their reasons, completed work, current status, and next steps, linking each item to its source and listing missing information as open questions.
3. Apply the giver's approved corrections through prepare Update mode, generate and confirm the quiz, and run giver-side review before the giver opens the first PR.
4. Resolve receiver comments through document updates and quiz revision. The receiver then takes the quiz, submits the result, and decides whether to approve the PR.

## Human-AI Boundary

AI drafts the handoff document, links sources, and flags missing information and possible conflicts. Humans correct and complete the draft, resolve conflicts, and decide when a handoff is complete. See the [Draft Evaluation Plan](./docs/EVALUATION_PLAN.md) for the full boundary.

## Requirements

The complete flow requires the prepare Update mode from #50 and follows the giver-review rule in #55. This branch does not include those dependency updates yet; integrate the reviewed stage skills before running the complete flow.

- [Claude Code](https://code.claude.com/docs) or [Codex](https://developers.openai.com/codex)
- Git, and a GitHub repository where the team works
- [GitHub CLI](https://cli.github.com/) (`gh`), signed in. Optional: `transfer-quiz` uses it to find the PR base branch and to post PR comments. Without it, the agent gives you the comment text to post yourself.

## Install

The giver and the receiver both need the skills, so install them once in the team's repository and commit them.

1. Clone this repository next to your project, for example to `../Transfer-Flow-Utility`.
2. In the root of your project, copy the `skills/` folder. The skills read `skills/HANDOFF_TEMPLATE.md` at this path, so keep the folder at the repository root.
3. Copy all four skill folders (`transfer-flow`, `transfer-prepare`, `transfer-quiz`, and `transfer-review`) together to where your agent loads skills from: `.claude/skills/` for Claude Code, `.agents/skills/` for Codex. Copy to both if your team uses both.
4. Commit the copied folders.

macOS or Linux:

```bash
TFU=../Transfer-Flow-Utility
cp -r "$TFU/skills" .
mkdir -p .claude/skills .agents/skills
cp -r skills/transfer-flow skills/transfer-prepare skills/transfer-quiz skills/transfer-review .claude/skills/
cp -r skills/transfer-flow skills/transfer-prepare skills/transfer-quiz skills/transfer-review .agents/skills/
```

Windows (PowerShell):

```powershell
$TFU = "..\Transfer-Flow-Utility"
Copy-Item -Recurse "$TFU\skills" .
New-Item -ItemType Directory -Force .claude\skills, .agents\skills | Out-Null
Copy-Item -Recurse skills\transfer-flow, skills\transfer-prepare, skills\transfer-quiz, skills\transfer-review .claude\skills\
Copy-Item -Recurse skills\transfer-flow, skills\transfer-prepare, skills\transfer-quiz, skills\transfer-review .agents\skills\
```

To update the skills later, delete the old copies first, then copy again. Otherwise the new folders are copied inside the old ones.

To check the install, start a new session of your agent in the project root and ask "Which transfer skills are available?". It should list `transfer-flow`, `transfer-prepare`, `transfer-quiz`, and `transfer-review`.

**To try the skills in this repository**, for example to run the tests, skip step 2 and copy only the skill folders (step 3). The copies in `.claude/skills/` and `.agents/skills/` are ignored by Git here, so `skills/` stays the only source.

## Usage

Start the agent in the root of the project. In Claude Code, call a skill with `/transfer-prepare`. In Codex, mention it with `$transfer-prepare`. You can also describe the task in plain words, for example "prepare a handoff for the data loader", and the agent picks the skill.

### Complete workflow

In Claude Code, start with `/transfer-flow Hand off the data loader work to Alice. Chat log: notes/chat-2026-11.txt.` In Codex, use `$transfer-flow` with the same request.

Answer the giver's questions, confirm document updates, and answer and approve the quiz when prompted. The flow runs the giver review before asking you to open the first PR. You still commit, push, and open the PR yourself.

To resume, name the handoff file or PR and what happened, for example "Resume transfer-flow for handoffs/2026-11-29-data-loader.md; I am the giver and Alice has posted questions on the PR." The flow routes corrections through prepare Update mode and quiz revision. In the receiver's session, resume after reading and discussing the PR to take the quiz. Giver-side review findings and the answer key should not be copied into the receiver's session before answering.

You can also run individual stages as below.

### Giver

1. **Draft the document.** Run `transfer-prepare` and say what you are handing off, to whom, and where the evidence is. For example:

   ```
   /transfer-prepare Hand off the data loader work on branch data-loader to Alice.
   Chat log: notes/chat-2026-11.txt. My notes: notes/handoff-notes.md.
   ```

   The draft is saved as `handoffs/YYYY-MM-DD-<topic>.md`. Export chat logs as `.txt` or `.md` files first, because the agent cannot read LINE or Discord directly.
2. **Correct the draft.** Check every item against its source. Run `transfer-prepare` again and tell the agent what is wrong and the answers to the Open Questions. It finds the existing draft, shows you every change before writing it into the same file, and marks the answered Open Questions as `- [x]`. You can also edit the file by hand.
3. **Write the quiz.** Run `transfer-quiz`. The agent shows the questions without the answers and asks you to answer them first. Where your answer differs from its draft, it fixes the answer key, rewrites the question, or asks you to add the missing information to the document. It writes the quiz only after you approve it.
4. **Check the document.** After the quiz is written, run `transfer-review` before opening the first handoff PR. Decide how to handle each finding; a `READY FOR HUMAN REVIEW` status is not required. Review is not required again in the PR discussion loop or before Take.
5. **Open the PR.** Commit the document, push, and open a PR with the receiver as reviewer. The PR contains the quiz from the start.
6. **Answer comments.** When the receiver comments, run `transfer-prepare`. It reads the receiver's comments on the PR (or the ones you paste), asks you what it cannot find in the sources, and updates the same document after you approve the changes. Then run `transfer-quiz` again so it revises only the affected questions, and commit and push. After you push, the agent posts the replies to the comments that you approved.

### Receiver

1. **Read and comment.** Read the handoff document in the PR, and comment on anything unclear or missing. Do not open the `<details>` block at the end of the Quiz section: it holds the answer key.
2. **Take the quiz.** Check out the PR branch and run `transfer-quiz`. Answer all questions in one reply, for example `Q1: B, Q2: C, Q3: <short explanation>`. The handoff document is open book. For each wrong answer, the agent either explains the point and asks you to restate it in your own words, or, if the document is unclear, drafts a PR comment for the giver that it posts only after you confirm.
3. **Record and approve.** The agent writes the result into the Review Record as **Passed** or **Waiting for giver**. Commit and push it. If it is Waiting for giver, run the quiz again after the giver updates the document. When it has passed and you have no other questions, approve the PR.

## Project Architecture

```
.
├── CONTRIBUTORS.md               # All contributors to this project
├── docs                          # Documents
│   ├── AI_USAGE_GUIDELINES.md
│   ├── DECISIONS.md
│   ├── EVALUATION_PLAN.md
│   └── PROJECT_OVERVIEW.md
├── examples                      # Example data for tests / demonstration
├── README.md
├── skills                        # Source file: skills
│   ├── transfer-flow              # Entry point for the complete workflow
│   │   └── SKILL.md
│   ├── SKILL_INDEX.md
│   ├── transfer-prepare
│   │   └── SKILL.md
│   ├── transfer-quiz
│   │   └── SKILL.md
│   └── transfer-review
│       └── SKILL.md
└── tests                         # Test cases and programs
```

## Project Documents

- [Project Overview](./docs/PROJECT_OVERVIEW.md): team charter, problem statement, and interaction design
- [AI Usage Guidelines](./docs/AI_USAGE_GUIDELINES.md)
- [Draft Evaluation Plan](./docs/EVALUATION_PLAN.md)
- [Decisions Log](./docs/DECISIONS.md)
- [Contributors](CONTRIBUTORS.md)
