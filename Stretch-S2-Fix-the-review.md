# Stretch S2 · Fix what you found

**Points:** 5 per problem fixed with a test, for the problems your group found in the [code review](Bonus-Code-review). **Target time:** about 25 minutes. **Bob mode:** Agent. **Needs:** the bonus review done.

**The task.** The review found problems on `review/hostnames-export`. Now fix them on that code, each with a test that fails before the fix and passes after it.

**Work on a copy of the review branch.** Commit your work on `main` first, then:

```
git status
git switch -c review-fixes origin/review/hostnames-export
```

When you are done, commit, and go back with `git switch main`.

**Careful with the file-name problem.** If you try it by hand or in a test before it is fixed, use a harmless name such as `../evil.csv`. A name such as `../run.py` really overwrites the app's own file.

**Before you commit,** run `git status` and delete anything your tries or tests left behind, such as `evil.csv` in the project folder.

**Done means:**
- For each problem you fix: a test that fails before the fix (show it in the Bob chat) and passes after. Ask Bob for this order in your prompt: it does not always do it by itself.
- The feature still works: host names still appear in the inspector, and **Export conversations (CSV)** still downloads a CSV.
- `python -m pytest` passes on `review-fixes`.

**How it is scored:** your facilitator checks each fix and its test. Fixes for problems your group did not report in the review do not score.
