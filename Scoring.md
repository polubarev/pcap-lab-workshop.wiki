# Scoring

| Task | Points |
|---|---|
| 1 · Explain the app | 10 |
| 2 · Wrong ports | 15 |
| 3 · Time window | 20 |
| 4 · Suspicious activity | 25 (−5 per missed finding or false alarm) |
| 5 · Decoder race | 30, +20 for the first group with the correct message, −5 per clue card |
| Bonus · Code review | 5 per real problem found |
| S1 · Window everywhere | 15 |
| S2 · Fix what you found | 5 per problem fixed with a test |
| S3 · Sensor dashboard | 15 |
| S4 · pcapng support | 20 |

## Rules

- **Bob does the work.** You decide what to ask and you check the result; Bob writes the code and the tests. Small manual edits are fine, but a task solved without Bob does not score.
- **A task scores when it is shown working** on a group member's laptop and `python -m pytest` passes there. Your facilitator checks it.
- **Each task scores once per group**, whoever in the group did it.
- **Tasks are independent.** Do them in any order, on any laptop in your group. Stretch tasks S1–S3 need their base task working on the same laptop.
- **Partial credit:** your facilitator may give half the points when the main goal works but a condition is missing (for example, no test).
- **Ties** are decided by who reached the score first.
