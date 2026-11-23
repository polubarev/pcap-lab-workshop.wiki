# Bonus · Code review

**Points:** 5 per real problem found. **Target time:** about 20 minutes. **Bob mode:** Agent (it needs to run `git diff`; Ask and Plan mode cannot run commands). Tell Bob not to change any files.

**The task.** A teammate prepared a branch, `origin/review/hostnames-export`. It shows host names learned from DNS answers in the inspector and adds an **Export conversations (CSV)** button. It is waiting for review before it goes into `main`.

Use Bob for a full code review of that branch, compared with where it branched from `main`, **without checking it out**:

```
git fetch origin
git diff main...origin/review/hostnames-export
```

Use the three dots: they show only what the branch changes.

**Done means:** a list of problems, each with:
- severity (critical, high, medium or low),
- file and line (Bob can read line numbers from the `@@` lines of the diff),
- what can go wrong, as a concrete scenario,
- a suggested fix.

No code changes.

**How it is scored:** your facilitator compares your list with the answer key. Each real problem scores 5 points. Style remarks do not score.

<details>
<summary><strong>Stuck? Starter prompt</strong> (try your own first)</summary>

Paste it into a new chat in **Agent** mode:

```text
A teammate prepared the branch origin/review/hostnames-export. Review its changes
compared with where it branched from main, using
git diff main...origin/review/hostnames-export (three dots).
Do not check the branch out and do not change any files.

Do a full code review covering security, performance, correctness and the tests.
For each problem give a severity (critical, high, medium or low), the file and line
number, a concrete scenario of what goes wrong, and a suggested fix.
```

</details>
