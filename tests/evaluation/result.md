# Evaluation

| Pair | 1 | 2 |
| :-- | :-- | :-- |
| Tool used | session 2 | Session 1 |
| Giver | Luke | Freddy |
| Receiver | Kano | Justin |
| Project and Issue | [Transfer-Flow-Utility](https://github.com/April-Aries/Transfer-Flow-Utility), [Issue #71](https://github.com/April-Aries/Transfer-Flow-Utility/issues/71) | [Transfer-Flow-Utility](https://github.com/April-Aries/Transfer-Flow-Utility), [Issue #71](https://github.com/April-Aries/Transfer-Flow-Utility/issues/71) |

# Steps

## Session 1

| Step | Pair 1 | Pair 2 |
| :--: | :-- | :-- |
| 1 | Giver drafted handoff by hand<br/>Giver generated quiz by skill<br/>Giver assigned issue to receiver | Giver drafted handoff by skill<br/>Giver generated quiz by skill<br/>Giver assigned issue to receiver |
| 2 | Receiver read materials<br/>Receiver is allowed to clarify | Receiver read materials<br/>Receiver is allowed to clarify |
| 3 | Receiver took quizzes | Receiver took quizzes |

## Session 2

| Step | Pair 1 | Pair 2 |
| :--: | :-- | :-- |
| 4 | Giver drafted handoff by skill<br/>Giver generated quiz by skill<br/>Giver assigned issue to receiver | Giver drafted handoff by hand<br/>Giver generated quiz by skill<br/>Giver assigned issue to receiver |
| 5 | Receiver read materials<br/>Receiver is allowed to clarify | Receiver read materials<br/>Receiver is allowed to clarify |
| 6 | Receiver took quizzes | Receiver took quizzes |

The quiz of both pairs are the same.

# Metrics

| Metric | Pair 1 | Pair 2 | Explanation |
| :-- | :-- | :-- | :-- |
| Receiver's quiz score | 1 -> 3 | 4 -> 3 | The quiz score is higher with our tools, even the receiver has read the whole project before in session 2 |
| Number of clarification | 7 -> 0 | 2 -> 4 | The AI-drafted handoff reduced the number of clarification around 80% |
| Number of factual errors in the handoff document | 0 -> 0 | 0 -> 0 |  |
| Total handoff time (unit: min) | Document preparation: 50 -> 4<br/>Review and correction: 5 -> 23<br/>Brief handoff meeting: 18 -> 10<br/>Quiz: 12 -> 14 | Document preparation: 5 -> 25<br/>Review and correction: 12 -> 5<br/>Brief handoff meeting: 7 -> 10<br/>Quiz: 11 -> 8 | AI drafts the handoff very quick, but requires more time to revise for human. The draft and check time reduced around 47% after using our skills<br/>The handoff meeting runs nearly the same with our skills<br/>The quiz runs nearly the same with or without the tools. |
| Ease ratings (1 (difficult) - 5 (easy), and which is preferred) | 2 -> 4 | 3 -> 4 | The receivers rate session 1 as more difficult. The reason may be session 1 is the first time the receiver get in touch with the project. |
| AI or translator usage | N/A | N/A |  |



# Comments from the Interviewee

[Pre-interview]

- **What are the handoff challenges you imagine before the evaluation**
   - Kano is currently working in a project which shares a PVE accross different sub-projects. However, there is no document recording what and why the changes, who is the one who made the change, current status. Additionally, he figures out the granularity of the document is not consistent.
   - Justin had used GitHub issues, branches and pull requests, and had once taken over a classmate's API. The project and Issue #71 were unfamiliar.
- **What should a handoff cover**
   - Project goal
   - Complete works
   - What has been tried but failed
   - Which decisions still applied
   - How to verify a change

[Post-interview]

- **What should be added in the AI-generated handoff**
   - Development conventions
   - FAQ (e.g., If I have question about part A, who or where should I look for?)
- **Any improvement**
   - Make sure interviewee experience, development convention before running the evaluation. For example, if the interviewee has 0 knowledge about GitHub, he/she will not know what is a PR
   - Tested project should be different from this one
- **What does the AI generated handoff helped**
    - Identified the PR target and the documents affected by the change
- **What was harder**
    - The question limits appeared in several places.
    - The shorter manual handoff was easier to scan, but left the receiver unsure of the maximum per concept.
- **What would improve the handoff**
    - Start with three concrete actions, then give the decision history.
    - Use a second task of similar difficulty in a future study.
