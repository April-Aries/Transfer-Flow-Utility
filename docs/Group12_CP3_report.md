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

* Discussion & Meeitngs: on Discord channel
    * We used Discord for daily discussions and meetings.
* GitHub webhook: immediate notification
    * A GitHub webhook notification sent to our Discord channel when anything changed in the GitHub repo immediately.
    * For instance, someone opened a pull request (PR) or pushed new commits. Reviewers could see when an author had updated a PR without waiting for a separate message.
    ![](./assets/github-webhook.png)
* `DECISIONS.md`: track decisions and reasons
    * We tracked tasks in GitHub Issues and recorded key decisions and their reasons in `DECISIONS.md`.
* 2-Phase Code Steward Iteration
    * Our code steward coordinated reviews and merges.
    During CP2, we rotated this role every two PRs. A delayed review could hold up the next rotation.
    * On December 1, we switched to five-day shifts with a backup reviewer ([PR #66](https://github.com/April-Aries/Transfer-Flow-Utility/pull/66)). The backup stepped in when the steward authored a PR or could not review it within 24 hours. For example, when Luke submitted the evaluation results during his December 16–20 shift, Che-Wei reviewed and approved them.

### Contributions and report responsibilities

| Member | Project contributions | Report responsibility |
| --- | --- | --- |
| Che-Wei | 1. Implement `transfer-prepare` ([PR #16](https://github.com/April-Aries/Transfer-Flow-Utility/pull/16)) and `transfer-review` ([PR #34](https://github.com/April-Aries/Transfer-Flow-Utility/pull/34))</br>2. Add a Quick Start guide and FAQs incorporating feedback from the evaluation phase ([PR #77](https://github.com/April-Aries/Transfer-Flow-Utility/pull/77)) | 1. Poster</br>2. Team process section ([commit c681b17](https://github.com/April-Aries/Transfer-Flow-Utility/commit/c681b170bfe4cbb03a0853837e7c2e60fc9641c8)) |
| Eric | 1. Designed the shared template ([PR #11](https://github.com/April-Aries/Transfer-Flow-Utility/pull/11))</br>2. Implement `transfer-quiz` ([PR #9](https://github.com/April-Aries/Transfer-Flow-Utility/pull/9))</br>3. Fix issues found during end-to-end testing ([PR #73](https://github.com/April-Aries/Transfer-Flow-Utility/pull/73)) | 1. Technical section </br>2. Design sections |
| Freddy | 1. Implement `transfer-prepare` ([PR #20](https://github.com/April-Aries/Transfer-Flow-Utility/pull/20))</br>2. Integrate the three skills through `transfer-flow` ([PR #48](https://github.com/April-Aries/Transfer-Flow-Utility/pull/48)) | 1. Evaluation 2 ([commit 0fabaf](https://github.com/April-Aries/Transfer-Flow-Utility/commit/0fabafae785e6ba7aa3adbe54c1aed7515e0151a))</br>2. evaluation section |
| Luke | 1. Designe the test suit ([PR #37](https://github.com/April-Aries/Transfer-Flow-Utility/pull/37))</br>2. Compile the results from both pairs ([commit 4a7071](https://github.com/April-Aries/Transfer-Flow-Utility/commit/4a707197615f091836f847b8628fa7230ad2f654)) | 1. Evaluation 1 ([commit cf8af5](https://github.com/April-Aries/Transfer-Flow-Utility/commit/cf8af53b35c2120d7de33a1a506bf517e4ffe0e7))</br>2. demo video</br>3. handoff |

### What went well

* **Code steward and backup reviewer system**  
    We established a [code steward rotation with designated backup reviewers](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/DECISIONS.md#L181-L192) to ensure that every PR could receive an independent review. For example, when Luke submitted the evaluation results in [PR #75](https://github.com/April-Aries/Transfer-Flow-Utility/pull/75) during his shift as code steward, Che-Wei stepped in as the backup reviewer and [reviewed and approved the PR](https://github.com/April-Aries/Transfer-Flow-Utility/pull/75#pullrequestreview-6423531732). This arrangement clarified review responsibilities and helped prevent unnecessary delays.

* **Automated GitHub notifications through Discord**  
    We integrated a GitHub webhook into our Discord channel to automatically notify team members whenever a PR was opened or new commits were pushed. This allowed reviewers to stay informed without requiring PR authors to send separate reminders, reducing communication overhead. 

### What did not go well

* Same work is done by different members
    As we recorded in `DECISIONS.md` on November 23 ([PR #22](https://github.com/April-Aries/Transfer-Flow-Utility/pull/22)), Che-Wei and Freddy independently implemented `transfer-prepare` because the issue had no assignee. Freddy had to rework his changes to improve the merged version. We then agreed to check existing issues and PRs and assign an owner before starting work.
* Merge conflict
    On November 29, several PRs added entries to the end of `DECISIONS.md`. We lost entries while resolving a merge conflict, and Freddy restored them. We also skipped the fresh-clone test after the merges. ([commit 0b2916](https://github.com/April-Aries/Transfer-Flow-Utility/commit/0b291607a880dae70126ef4703cd2d6ec942d152))

### Three things we would do differently

1. **Assign work before coding**
    From day one, we would check existing issues and PRs, name one owner, and list the files each task is likely to change.
2. **Check both versions of the decision log**
    After a conflict, a second teammate would compare the merged log with both branches and verify that each decision and its rationale survived.
3. **Test the merged version before each deadline**
    A day before each deadline, two teammates would clone `main`, follow the README, and run a full handoff. They would record the tested commit and results together.

## Appendix

> The report ends with an appendix of links: your repository and the commit you demoed, your README, DECISIONS.md, and anything else you cite.

* [GitHub Repository](https://github.com/April-Aries/Transfer-Flow-Utility/)
* [Commit we demoed](https://github.com/April-Aries/Transfer-Flow-Utility/commit/d2ca832b11cb8c4f3954d7cb13f6f067f6b677bc)
* [README](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/README.md)
* [DECISIONS.md](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/DECISIONS.md)
* [Demo video](https://youtu.be/JtADCNzMP8U)
