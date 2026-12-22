# CP3 Report


| Group   | 12              |
| :------- | :--------------- |
| Members | 吳承羲、向子聰、陳柏瑜、許哲葦 |


## Technical section

### What we built

Transfer Flow Utility helps small course project teams hand work from one member to another. A handoff is complete only when it transfers both the **Why** (decisions and their reasons) and the **What** (completed work, current status, and next steps). The **giver** hands off the work, and the **receiver** takes it over.

The tool is a set of four agent skills: instruction files (`SKILL.md`) that a coding agent, Claude Code or Codex, loads and follows inside the team's repository.

| Skill | Used by | What it does |
|---|---|---|
| `transfer-prepare` | Giver | Drafts the handoff document from chat logs, Git history, notes, and files, and later updates it if needed |
| `transfer-quiz` | Both | Writes a short quiz with the giver, then gives it to the receiver to check understanding, and handles each wrong answer |
| `transfer-review` | Giver | Checks the document and the quiz before the receiver sees them |
| `transfer-flow` | Both | One entry point that runs the other three in order |

There is no server, user interface, API key, or application code of our own. The prompts are the product. The output is one Markdown file in a [shared template](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/skills/assets/HANDOFF_TEMPLATE.md) ([example](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/handoffs/2026-12-11-skill-arch-pr67.md)).

### How it works

1. **Draft.** The agent drafts the document with a source for every fact. Missing or conflicting information becomes an Open Question.
2. **Correct.** The giver corrects the draft and answers the Open Questions.
3. **Quiz.** The agent drafts 2-5 questions. The giver answers them before seeing the answer key, and mismatches are fixed.
4. **Review.** The agent checks the document against its sources. The giver decides what to fix and opens a pull request (PR).
5. **Discuss.** The receiver comments on unclear points, and the answers go into the same document.
6. **Take the quiz.** The agent explains each wrong answer, or sends the question back to the giver if the document is unclear.
7. **Approve.** The receiver approves the PR, which completes the handoff.

The two people work in separate sessions, so the document and its PR carry everything the next step needs, including quiz results.

### Which AI approach we chose, and why

We chose a **workflow in which an agent carries out each step**. We fixed the order of the steps and where the AI must stop for a person. Within a step, the agent decides what to read and how to write it.

- **One prompt** could not stop for the giver's corrections, and it would show the receiver the answer key.
- **A prompt with pasted context** would make the giver collect every relevant commit, file, and message first. An agent can search the repository itself.
- **A fully autonomous agent** would have to guess what the giver meant and whether the receiver understood.

### What the model decides and what it does not

| Decided by | What |
|---|---|
| **The model** | Which sources matter (the giver can also specify them), the wording of the draft, what is missing, the quiz questions, and whether an answer is correct |
| **Rules in our prompts** | The order of steps, the document format, the limits of the quiz, and that the AI does not commit or push unless asked, and never approves or merges |
| **People** | Whether each item is true, the right quiz answers, what to fix, what to post, and whether the handoff is complete |

We have no code that enforces these rules, so a model could break one. This is why opening and approving the PR, where a mistake costs the most, are left to people.

### When the AI is wrong, slow, or unavailable

| Situation | What users see and can do |
|---|---|
| It cannot find something, or sources disagree | An Open Question, with each claim and its source. The giver answers it |
| The draft is wrong | A source next to each claim to check. The giver corrects it, and the receiver can question it in the PR |
| The answer key is wrong | A mismatch with the giver's own answer, before the quiz is written |
| It wrongly marks the receiver's answer as incorrect | An explanation with a quote. The receiver can send the question to the giver |
| It is slow | The agent's normal progress output. Users can stop and resume from the document |
| It is unavailable | The skills stop, but the document is plain Markdown, so people can continue by hand in the PR |


### Key architectural decisions

| Decision                                       | Why                                                                                        | Rejected alternative or cost                                           |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Use the team's own coding agent                | It can already read the repository or any information needed, and there is nothing to host | Users need Claude Code or Codex, and results can differ between models |
| One template shared by all skills              | The skills pass work through the document                                                  | A copy in each skill, which would drift apart                          |
| Separate skills with a thin entry point        | Each rule lives in one place                                                               | Repeating all rules in one large skill                                 |
| Update the document instead of regenerating it | It keeps the giver's corrections and shows the receiver what changed                       | A separate update skill with duplicate rules                           |

All decisions are in [`DECISIONS.md`](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/DECISIONS.md). What each prompt says is summarized in the [prompt card](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/PROMPT_CARD.md), and our 39 prompt test cases are in the [test suite](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/README.md).

## Design section

### What shaped the design

**From our [interviews](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/PROJECT_OVERVIEW.md#22-evidence-from-users): record the reasons, not only the results.** One team found out only at integration that members had assumed different training settings. Another had documents that were too short to show why decisions were made.

**From our own judgment: discuss the handoff in a PR, and check understanding with a quiz.** No interviewee asked for these. We already used PRs to review work. We added the quiz because a receiver can find a document clear and still understand it differently from the giver.

### Main user experience decisions

- **Draft first then ask:** Correcting a draft is easier than answering a list of questions, so the agent asks only for the scope before drafting, and only if it is unclear.
- **Show what is not known:** A visible gap is safer than a guess that looks like a fact.
- **The giver answers the quiz first:** This finds wrong keys, ambiguous questions, and gaps in the document before the receiver sees them.
- **A wrong answer may be the document's fault:** The agent checks this first. If the document is unclear, the giver fixes it. If not, the agent explains the point, and the receiver restates it in their own words.
- **Keep the quiz low-pressure:** It is open book and mostly multiple choice, with an "I'm not sure" option and no score.

### What we learned from user testing

**Peer review by another team (2026-11-23, [issue #23](https://github.com/April-Aries/Transfer-Flow-Utility/issues/23)).** Two reviewers watched a demo and tried to make the AI fail.

| What they found | What we changed |
|---|---|
| Quiz results were too general | Each question shows its topic ([#32](https://github.com/April-Aries/Transfer-Flow-Utility/pull/32)) |
| A quiz could have only one question | At least two, covering both the Why and the What ([#32](https://github.com/April-Aries/Transfer-Flow-Utility/pull/32)) |
| Answers were generated before the giver confirmed anything | The giver answers before seeing the AI's answer key ([#33](https://github.com/April-Aries/Transfer-Flow-Utility/pull/33)) |
| The skill asked for input it could find itself | It finds the document and the mode on its own ([#33](https://github.com/April-Aries/Transfer-Flow-Utility/pull/33)) |
| There was no clear limit on explanations | At most two, and the receiver can turn to the giver at any time ([#33](https://github.com/April-Aries/Transfer-Flow-Utility/pull/33)) |

**Evaluation sessions (2026-12-17 and 2026-12-18, [Evaluation 1](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/evaluation/evaluation-1/README.md), [Evaluation 2](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/evaluation/evaluation-2/README.md)).** Two receivers who are not on our team each took over the same issue twice, once from a hand-written document and once from one made with our tool. The outcome numbers are in the Evaluation section.

| What the receivers told us | What we changed |
|---|---|
| Receiver 1 wanted the development conventions and who to ask about what | Optional Development Conventions and FAQ, each item with a source ([#77](https://github.com/April-Aries/Transfer-Flow-Utility/pull/77)) |
| Receiver 2 wanted three concrete actions first, then the decision history | An optional Quick Start of one to three actions taken from Next Steps ([#77](https://github.com/April-Aries/Transfer-Flow-Utility/pull/77)) |
| Receiver 2 preferred our tool's document for starting work, but found the shorter hand-written one easier to scan, and saw the same limit stated in several places | The document is written action-first and repeats a fact only in the short Quick Start ([#77](https://github.com/April-Aries/Transfer-Flow-Utility/pull/77)) |

Evaluation 1 also showed where the giver's time goes. With our tool, writing the draft took 4 minutes instead of 50, but checking and correcting it took 23 minutes instead of 5. This fits our choice that the giver corrects a draft, but it also means checking is now the slow part. The changes in #77 came after both sessions, so neither evaluation tested them.

### What changed in Phase 3

- **One entry point:** Users no longer need to know which skill comes next ([#48](https://github.com/April-Aries/Transfer-Flow-Utility/pull/48)).
- **Consistent skills:** The skills gave different instructions, so we aligned them. We also removed a `Confirmed by` field that nobody knew who should fill in. Approving the PR is now the only confirmation ([#62](https://github.com/April-Aries/Transfer-Flow-Utility/pull/62)).
- **Fixes from an end-to-end trial:** We ran the whole handoff in a sample project, with an AI playing both people, and found seven problems. After our changes, a second run showed five fixed and two partly fixed ([#73](https://github.com/April-Aries/Transfer-Flow-Utility/pull/73)). The most important fix is that the agent had recorded its own suggestion as the giver's words, and now it asks instead. The two partly fixed problems are quiz options that give the answer away and revised questions that lose their original point. The giver still has to check for both. The model also changed between the runs, so our edits may not explain every improvement.
- **Changes after the evaluations:** Quick Start, Development Conventions, and FAQ, described above ([#77](https://github.com/April-Aries/Transfer-Flow-Utility/pull/77)).

### What the design does not solve yet

- **Integration:** Each skill reads one document, so comparing decisions across several handoffs is still done by hand ([#63](https://github.com/April-Aries/Transfer-Flow-Utility/issues/63)).
- **Non-technical teams:** Both people need Git, GitHub, and a coding agent.
- **The answer key depends on trust:** It is collapsed in the document, not hidden.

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

- [GitHub Repository](https://github.com/April-Aries/Transfer-Flow-Utility/)
- [Commit we demoed (`d2ca832`)](https://github.com/April-Aries/Transfer-Flow-Utility/commit/d2ca832b11cb8c4f3954d7cb13f6f067f6b677bc)
- [Demo video](https://youtu.be/JtADCNzMP8U)
- [README](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/README.md)
- [DECISIONS.md](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/DECISIONS.md)
- [Project Overview](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/PROJECT_OVERVIEW.md)
- [Prompt card](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/docs/PROMPT_CARD.md)
- [Handoff document template](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/skills/assets/HANDOFF_TEMPLATE.md)
- [Example handoff document](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/handoffs/2026-12-11-skill-arch-pr67.md)
- [Prompt test suite](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/README.md)
- [Peer review by another team (issue #23)](https://github.com/April-Aries/Transfer-Flow-Utility/issues/23)
- [Evaluation 1 session record](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/evaluation/evaluation-1/README.md)
- [Evaluation 2 session record](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/evaluation/evaluation-2/README.md)
- [Evaluation results](https://github.com/April-Aries/Transfer-Flow-Utility/blob/main/tests/evaluation/result.md)
