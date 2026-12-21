# CP3 Report

| Group | 12 |
| :-- | :-- |
| Members | 吳承羲、向子聰、陳柏瑜、許哲葦 |

## Technical section

> What you built, how it works, key architectural decisions. If your tool uses AI: which approach you chose (one prompt, prompt + context, a workflow or an agent) and why, what the model decides and what your code decides, and what users see when the AI is wrong, slow or unavailable

## Design section

> The user experience decisions and what shaped them, including what you learned from user testing and what changed in Phase 3

## Evaluation section

> What evidence you collected, what it shows, and what you would test if you had more time. It must show outcome evidence that your tool reduces the collaboration problem you identified. “Users said they liked it” is not outcome evidence. “Users completed the primary task 40% faster” or “users no longer needed to re-explain context at handoff” is outcome evidence. Be honest about limitations — an evaluation section that only reports positive results is less credible, not more impressive. If your tool uses AI, include your prompt test suite results on the final version


## Team process section

### How we worked together

We used Discord for daily discussions and meetings. A GitHub webhook notified our Discord channel when someone opened a pull request (PR) or pushed new commits. Reviewers could see when an author had updated a PR without waiting for a separate message. We tracked tasks in GitHub Issues and recorded key decisions and their reasons in `DECISIONS.md`.

Our code steward coordinated reviews and merges. During CP2, we rotated this role every two PRs. A delayed review could hold up the next rotation. On December 1, we switched to five-day shifts with a backup reviewer. The backup stepped in when the steward authored a PR or could not review it within 24 hours. For example, when Luke submitted the evaluation results during his December 16–20 shift, Che-Wei reviewed and approved them.

### Contributions and report responsibilities

| Member | Project contributions | Report responsibility |
| --- | --- | --- |
| Che-Wei | 1. Implement `transfer-prepare` and `transfer-review`</br>2. Add a Quick Start guide and FAQs incorporating feedback from the evaluation phase | 1. Poster and team </br>2. process section |
| Eric | 1. Designed the shared template</br>2. Implement `transfer-quiz`</br>3. Fix issues found during end-to-end testing | 1. Technical section </br>2. Design sections |
| Freddy | 1. Implement `transfer-prepare`</br>2. Integrate the three skills through `transfer-flow` | 1. Evaluation 2</br>2. evaluation section |
| Luke | 1. Designe the test suite</br>2. Compile the results from both pairs | 1. Evaluation 1</br>2. tests and explain</br>3. demo video</br>4. handoff |

### What went well

Our end-to-end trial revealed that the receiver could not open some files cited in the handoff. We recorded the problem in `DECISIONS.md` on December 14. During review, Freddy pointed out that Git could track a file while the giver’s latest edits were still on their machine. Eric updated `transfer-prepare` to flag uncommitted or unpushed changes.

Users wanted clearer first steps and answers to common questions. Che-Wei added an optional Quick Start and FAQs. During review, Luke noticed that the template called for three actions even when the source material supported fewer. Che-Wei revised the template to list one to three actions and omit the Quick Start when no action was supported. We recorded this decision on December 19.

### What did not go well

As we recorded in `DECISIONS.md` on November 23, Che-Wei and Freddy independently implemented `transfer-prepare` because the issue had no assignee. Freddy had to rework his changes to improve the merged version. We then agreed to check existing issues and PRs and assign an owner before starting work.

On November 29, several PRs added entries to the end of `DECISIONS.md`. We lost entries while resolving a merge conflict, and Freddy restored them. We also skipped the fresh-clone test after the merges.

### Three things we would do differently

1. **Assign work before coding.** From day one, we would check existing issues and PRs, name one owner, and list the files each task is likely to change.
2. **Check both versions of the decision log.** After a conflict, a second teammate would compare the merged log with both branches and verify that each decision and its rationale survived.
3. **Test the merged version before each deadline.** A day before each deadline, two teammates would clone `main`, follow the README, and run a full handoff. They would record the tested commit and results together.

## Appendix

> The report ends with an appendix of links: your repository and the commit you demoed, your README, DECISIONS.md, and anything else you cite.

* [GitHub Repository](https://github.com/April-Aries/Transfer-Flow-Utility/)
* [Commit we demoed](https://github.com/April-Aries/Transfer-Flow-Utility/commit/d2ca832b11cb8c4f3954d7cb13f6f067f6b677bc)
* [README](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/README.md)
* [DECISIONS.md](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/DECISIONS.md)
* [Demo video](https://youtu.be/JtADCNzMP8U)
