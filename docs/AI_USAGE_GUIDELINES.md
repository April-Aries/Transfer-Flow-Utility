# Draft AI Usage Guidelines

## Section 1 - What AI tools we plan to use, and what we will use each for

- We will ask an AI coding agent, Claude Code or Codex, to evaluate team-written skills for correctness, clarity, missing edge cases, and consistency with project requirements. We can use the agent to generate skills, but we must personally review, explain, and test them before merging.
- We will use the agent to test our skills with representative inputs, followed by a manual review to identify cases where they do not work as intended.
- We will use the agent to summarize team discussions, decisions, and work handoff information.
- The agent will not decide whether the team has reached a consensus, assign responsibilities, or decide whether a handoff is complete. Team members must verify and approve the summary.

## Section 2 - How we will document AI interactions

- When an AI interaction affects repository code, documentation, or a project decision, we will document it in the **AI Usage** section of the pull request that contains the change (see [`.github/PULL_REQUEST_TEMPLATE.md`](../.github/PULL_REQUEST_TEMPLATE.md)):
  - The AI tool and model used
  - The instruction given to the AI, with a link to the prompt or spec if it is long
  - What the AI produced
  - What we changed afterwards, and why
- Every pull request must state whether AI was used, how it was used, and how a human verified the result.
- One-off questions do not need to be recorded if their output does not affect the repository or a project decision.
- We will add an entry to `DECISIONS.md` when:
  - A new concern arises and requires a team decision
  - The problem or solution changes
  - The organization of the team changes, such as choosing the Code Steward

## Section 3 - How we will handle disagreements about AI output quality

- Disagreements about AI-generated code or ideas follow the shared [Team Charter decision process](PROJECT_OVERVIEW.md#11-decision-process), including its 48-hour resolution window, Code Steward recusal rule, and decision-recording requirements. This section adds AI-specific review checks; it does not define a separate decision process.
- Any teammate may raise an objection with a reason and supporting evidence under that process. The disputed output will be paused and reviewed before it is accepted or relied on.
- The output will be rejected if it fails tests, conflicts with project requirements, contains factual errors, or cannot be explained by the contributor.
