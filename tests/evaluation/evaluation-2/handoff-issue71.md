# Handoff: /transfer-quiz Enhancement: Define the Types of Concepts Tested in the quizzes

- **Giver:** Freddy
- **Receiver:** Pair 2 Receiver
- **Date:** 2026-12-17
- **Scope:** Issue #71

## Goal

Clearly define the types of concept tested in the quizzes. At least 1 quiz for each type. If no quiz to write, the skill should ask the giver to confirm.

## Why

Previous skill just specify to use 2-5 multiple-choice or open-ended questions to test if the receiver understand what to do in the next step. However, the skill doesn't explictly define the types of concept, which may lead to incomplete tests. For example, 2 quizzes tested "What is the coming task about" and "Why alternatives are rejected" may not test if the receiver understand "How to handle the test cases if adding a new feature to the project".

- Rejected alternatives: Use 2-5 multple choice or open-ended questions
- Reason: Less quiz cannot test the overall understanding, increase quiz number but specify the types of concept can still keep the quality.

## Types of Concepts

1. What problem does the project solve? (new)
2. What is the project's solution? (new)
3. What is this issue about? (new)
4. How will it be solved?
5. Why does this issue exist?
6. What is the current status?
7. What are the development conventions?
8. Who should the receiver ask for help?
9. How should the work be tested?

## Scope

- `/skills/transfer-quiz/SKILL.md`: define the types of concepts to the quiz
- `/docs/DECISIONS.md`: record why this issue
- `/tests/README.md`: update the test cases to include this issue
- `/tests/results/`: run tests before submitting the PR
- `/CLAUDE.md`
- `/README.md`
- `/skills/SKILL_INDEX.md`
- `/docs/PROMPT_CARD.md`
