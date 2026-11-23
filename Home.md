# PCAP Lab hackathon: IBM Bob developer day

Instructions for Tuesday 24 November 2026. Your group works with **IBM Bob** on PCAP Lab, a small network-capture explorer: open a `.pcap` file and see who talks to whom, down to the last byte. Groups compete for points.

Not set up yet? Do [Setup and troubleshooting](Setup-and-troubleshooting) first.

## The day

| Time | Block |
|---|---|
| 11:00 | Kick-off: groups, rules and a tour of the app |
| 11:10 | Tasks 1–4, in any order |
| 12:00 | Lunch |
| 12:45 | **Decoder race (task 5) starts for everyone.** Continue tasks 1–4 and the bonus as you like |
| 14:15 | Final scoring |
| 14:30 | Each group presents, winner announced |

## Tasks

| Task | Theme | Points | Target time |
|---|---|---|---|
| [1 · Explain the app](Task-1-Explain-the-app) | Understand existing code | 10 | 15 min |
| [2 · Wrong ports](Task-2-Wrong-ports) | Fix a bug, test first | 15 | 20 min |
| [3 · Time window](Task-3-Time-window) | Feature across backend and UI | 20 | 30 min |
| [4 · Suspicious activity](Task-4-Suspicious-activity) | Detection logic | 25 | 30 min |
| [5 · Decoder race](Task-5-Decoder-race) | Decode an undocumented binary protocol | 30 + 20 for the first group | 45 min |
| [Bonus · Code review](Bonus-Code-review) | Review a prepared branch | 5 per problem found | 20 min |

**Done early? Stretch tasks** (the invitation email calls them "Backlog"). Each one builds on a task above, except S4.

| Stretch | Theme | Needs | Points | Target time |
|---|---|---|---|---|
| [S1 · Window everywhere](Stretch-S1-Window-everywhere) | Every number follows the time window | Task 3 | 15 | 25 min |
| [S2 · Fix what you found](Stretch-S2-Fix-the-review) | Fix the review's problems, test first | Bonus | 5 per fix | 25 min |
| [S3 · Sensor dashboard](Stretch-S3-Sensor-dashboard) | Chart the sensor's readings | Task 5 | 15 | 25 min |
| [S4 · pcapng support](Stretch-S4-pcapng) | Read Wireshark's newer file format | — | 20 | 30 min |

Points and rules: [Scoring](Scoring).

**Tasks are independent.** Do them in any order, and on any laptop in your group: split up, pair up or all work on one task together. Your call.

## Working in Bob: the basics

- **Open the project:** in Bob, **File → Open Folder…** and choose your `pcap-lab-workshop` folder.
- **Terminal:** **Terminal → New Terminal** opens a terminal in the project folder (PowerShell on Windows, zsh on macOS). Activate the environment once per terminal: `.venv\Scripts\Activate.ps1` on Windows, `source .venv/bin/activate` on macOS. After that, every command on these pages is the same on both systems.
- **New chat:** the **New chat** button at the top of the Bob chat panel starts a fresh task. Start a new chat for every task.
- **Modes:** the mode selector is left of the chat input. *Ask* explains without changing files or running commands, *Plan* designs before coding, *Agent* changes files and runs commands. Each task page says which mode to use.
- **Approvals:** when Bob wants to run a command it has not been allowed to run, it asks and waits. Watch the chat: Bob does nothing until you answer. Read the command, then approve it. Approvals were most of the waiting in our rehearsal: for a command Bob will run again and again, such as the project's Python (`.venv\Scripts\python …` on Windows, `.venv/bin/python …` on macOS), click **Allow command globally**.
- **Write your own prompts.** Describe the problem, the conditions and what "done" means. The goal is that Bob does the work and you steer it.
- **Ask for tests first.** Bob writes the failing test before the code only when your prompt asks for it. Say so whenever a task page asks for a test that fails before the fix.
- **Stuck?** Tasks 1–4 and the bonus have a hidden **starter prompt** at the bottom of the page. Try your own prompt first and open it only if you are stuck. Task 5 and the stretch tasks have none.

## How every task works

1. **Start a new Bob chat** for the task, in the mode the task page says, and work on it with Bob.
2. **Check the result.** In your terminal:
   ```
   python -m pytest
   python run.py
   ```
   Run the tests, then start the app and do the check on the task page. Stop the app with `Ctrl+C`; after code changes, start it again.

   **Always check in the browser.** Bob cannot see the browser. In our rehearsal, features passed every test and still did not work on screen. Your facilitator scores what the app shows.
3. **Save it with a commit** when the task works:
   ```
   git add -A
   git commit -m "Task <#>: <short summary>"
   ```
   This gives you a safe point: if the next task goes wrong, `git restore .` and `git clean -fd` take you back to it. Tasks 1 and the bonus change no files; "nothing to commit" is fine there.
4. **Call your facilitator** to score the task. They check the result on your laptop.

Work in your own copy on `main`. Do not push.

## Useful to know

- The app runs at <http://127.0.0.1:8050>. The **Office network** sample is what every task uses.
- `docs/architecture.md` in the repository explains how the code fits together.
- Stuck for more than 10 minutes? Call your facilitator.
