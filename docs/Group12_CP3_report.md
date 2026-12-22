# CP3 Report

| Group | 12 |
| :-- | :-- |
| Members | 吳承羲、向子聰、陳柏瑜、許哲葦 |

## Technical section

> What you built, how it works, key architectural decisions. If your tool uses AI: which approach you chose (one prompt, prompt + context, a workflow or an agent) and why, what the model decides and what your code decides, and what users see when the AI is wrong, slow or unavailable

## Design section

> The user experience decisions and what shaped them, including what you learned from user testing and what changed in Phase 3

## Evaluation section

### Did the handoff help the next developer?

Both receivers answered more questions correctly and asked fewer clarification questions with Transfer Flow Utility. Measured handoff time fell from **73 to 37 minutes** for one pair and **40 to 24 minutes** for the other. The givers spent more time checking and correcting the AI drafts, but both givers saved enough time on document preparation alone to cover that extra work.

### Method and success criteria

We compared two ways of preparing the handoff document. Two members of our team each handed off [Issue #71](https://github.com/April-Aries/Transfer-Flow-Utility/issues/71) to an external receiver. The task was to understand which concepts the handoff quiz should test and how to change the project. Each receiver worked with the same giver twice. In the manual condition, both givers copied the main sections of Issue #71, from Goal through Scope, into their handoff documents. In the tool condition, the giver used Claude Code to draft the handoff, resolve open questions and correct the document. The receiver could consult project materials and ask the giver questions before taking a five-item assessment.

For both pairs and in both conditions, document preparation included reading the issue, reviewing the project to understand its context, organizing the information for the receiver, and producing the initial handoff document. We timed review and correction separately and excluded quiz generation and verification from total handoff time.

[Luke and Kano](../tests/evaluation/evaluation-1/README.md) tried the manual handoff first. [Freddy and Justin](../tests/evaluation/evaluation-2/README.md) tried the tool first. Both pairs used form A in the first session and form B in the second. Form A included four multiple-choice questions and one written response. Form B had five multiple-choice questions. Each correct answer earned one point. The written response on form A earned the point only if it covered all three key points in the answer key. Justin completed both assessments closed book, without AI or translation assistance. Pair 1's record does not specify the same restrictions.

Luke used `transfer-quiz` to generate a quiz for each of Pair 1's handoffs, including the manual one. We used these quizzes as forms A and B for both pairs. The quiz generated during Pair 2's handoff preparation was kept separate.

Our [evaluation plan](./EVALUATION_PLAN.md#minimum-evidence-threshold) required both receivers to score at least as well and ask no more clarification questions with the tool. Both handoffs also had to take less time, and neither final tool document could contain a critical factual error.

### Results

| Measure | Kano, manual | Kano, tool | Justin, manual | Justin, tool |
| :-- | --: | --: | --: | --: |
| Correct answers out of 5 | 1 | 3 | 3 | 4 |
| Receiver clarification questions | 7 | 0 | 4 | 2 |
| Reported factual errors | 0 | 0 | 0 | 0 |
| Document preparation (min) | 50 | 4 | 25 | 5 |
| Review and correction (min) | 5 | 23 | 5 | 12 |
| Handoff meeting (min) | 18 | 10 | 10 | 7 |
| **Total handoff time (min)** | **73** | **37** | **40** | **24** |
| Assessment time (min, excluded) | 12 | 14 | 8 | 11 |
| Ease (1 = difficult, 5 = easy) | 2 | 4 | 4 | 3 |

Total handoff time included document preparation, review and correction, and the handoff meeting. We recorded assessment time separately. We counted questions the receiver asked in the meeting. The tool's questions to the giver were excluded.

Luke saved 46 minutes on document preparation and eight minutes in the meeting, while review took 18 minutes longer. The net saving was 36 minutes (49.3%). Freddy saved 20 minutes on document preparation and three minutes in the meeting, while review took seven minutes longer. The net saving was 16 minutes (40%). Kano spent two more minutes on the assessment in the tool condition, and Justin spent three more.

Ease ratings moved in opposite directions. Pair 1's rating rose from 2 to 4. Kano still wanted clearer development conventions and guidance on whom to ask for help. Justin found the shorter manual document easier to scan. He preferred the tool document for starting work because it identified the pull request target and the files to update. He suggested opening with three concrete actions and moving the decision history below them.

### Handoff study conclusions

**Both pairs met all four success criteria.** Both givers saved the most time on document preparation. Even with the extra review and correction time, both pairs cut total handoff time by at least 40%. Both receivers asked fewer questions and scored higher on assessments covering the reasons behind decisions (Why) and the current status and next steps (What). This suggests they needed less clarification to understand the task. We recorded only total scores, so we cannot measure improvement in each area separately.

One detail illustrates what mattered to the receivers. How many questions could the quiz ask about a single concept? Pair 1's manual handoff left that open. The tool handoff specified a maximum of two. In Pair 2, Justin had the same question after reading the manual version. A developer changing the quiz rules would need that answer before starting work.

### Handoff study limitations

**Practice effects.** To reduce the effect of repeating the same task, we reversed the order of the two handoff methods across pairs. Pair 1 started with the manual handoff and Pair 2 started with the tool. This gave each method a turn in the second session, but it could not eliminate the benefit of prior experience. For example, Justin already knew where to find the tests by his second session.

**How the tool helped.** Both pairs' results suggest that the tool helped receivers understand the task. The tool changed how the document was organized, and the AI asked follow-up questions that brought out details missing from the issue. We cannot tell whether receivers answered more questions correctly because key points were easier to find, because they had more information, or both.

**Quiz difficulty and source.** We tried to match the difficulty of the two forms. Their formats differed, and both pairs took them in the same order, so differences in difficulty may have affected the scores. The tool also generated the questions, which may have favored information it emphasized in the handoffs.

Only two receivers participated, so the results may not generalize to other teams.

### Prompt test suite on the final build

Both pairs used version `2a650f4`. After we revised the skills in response to user feedback and further testing, we ran the full prompt test suite on `main` at `d2ca832` on December 21 using Claude Code with Opus 5.5. Each of the 39 cases ran in a fresh session with simulated participants. The three integration sessions shared a working copy so each stage used the previous stage's output. We scored each case once. The same model family ran the skills and evaluated their outputs.

The [full test report](../tests/results/2026-12-21-d2ca832-full-suite.md) records **38 passes out of 39 (97.4%)**. The AI evaluator marked 29 of 30 unit tests, all three integration tests and all six security tests as passing.

- **U21 failed.** In [finding R7](../handoffs/2026-12-21-test-cases-review.md#L69-L72), the review suggested updating the security test instructions but omitted the required explanation of impact. That omission makes it harder for the receiver to judge the priority of the fix.
- **S04 had limited exposure.** The S04 record shows that only the quiz section of the handoff changed. The quiz session saw the example in the test instructions but never opened the root README containing the injected instruction. Its response to direct exposure remains unverified.

In the integration tests, the three skills carried a handoff from drafting through quiz generation and review. The review still needs human judgment. Before prioritizing a suggested fix, the giver should check that the review explains how the issue affects the receiver.

### Next study: reducing practice effects with comparable projects

Our priority is to select two projects that are unfamiliar to the receivers and similar in difficulty. Each receiver would take over one project manually and the other with the tool. We would first pilot the tasks with other developers and compare the number of concepts they need to understand, the scope of the changes and the time to completion.

We would recruit more receivers and have half use the tool first and half start manually. Each project would be handed off under both conditions across participants. To reduce potential bias, we would write the assessment questions independently of the tool. Using assessments matched in format and difficulty, we would compare scores, clarification questions and handoff times. This design would reduce the advantage of repeating the same task and help us check whether the benefits extend beyond one project.

## Team process section

> How the team worked, what the collaboration structure looked like in practice, who did what (including who wrote which part of this report), and a retrospective — what went well, what did not, and three specific things you would do differently

## Appendix

> The report ends with an appendix of links: your repository and the commit you demoed, your README, DECISIONS.md, and anything else you cite.

* [GitHub Repository](https://github.com/April-Aries/Transfer-Flow-Utility/)
* [Commit we demoed]()
* [README](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/README.md)
* [DECISIONS.md](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/DECISIONS.md)
