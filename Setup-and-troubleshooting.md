# Setup and troubleshooting

Do this **before the workshop day**. It takes about 15 minutes. On the day we only run a quick check. Everything works on **Windows** and on **macOS**: where the steps differ, both are shown.

## 1. Install the tools

| Tool | Windows | macOS |
|---|---|---|
| Python 3.11 or newer | [python.org/downloads](https://www.python.org/downloads/). In the installer, tick **Add python.exe to PATH** | [python.org/downloads](https://www.python.org/downloads/), or `brew install python@3.12` |
| Git | [Git for Windows](https://git-scm.com/download/win), default options | Run `xcode-select --install` in Terminal, or `brew install git` |
| IBM Bob IDE | Link and license from your workshop invitation. Sign in once before the day | Same |

## 2. Get the project

**Windows:** open **PowerShell** and run:

```powershell
cd $HOME
git clone https://github.com/polubarev/pcap-lab-workshop.git
cd pcap-lab-workshop
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS:** open **Terminal** and run:

```bash
cd ~
git clone https://github.com/polubarev/pcap-lab-workshop.git
cd pcap-lab-workshop
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Your prompt now starts with `(.venv)`. From here on, `python` is the same command on both systems.

## 3. Check your machine

```
python check_setup.py
```

Every line should say `[ OK ]`. Then start the app:

```
python run.py
```

Your browser opens PCAP Lab. Click **Office network**: you should see a network graph. Press `Ctrl+C` in the terminal to stop the app.

## 4. Open it in Bob

1. Start Bob IDE, choose **File → Open Folder…** and select the `pcap-lab-workshop` folder in your home folder.
2. When Bob asks whether you trust the folder, choose to **trust** it. In an untrusted folder Bob works in safe mode, and project rules and auto-approval are switched off.
3. Open **Terminal → New Terminal** and activate the environment there too: `.venv\Scripts\Activate.ps1` on Windows, `source .venv/bin/activate` on macOS. Check that `python --version` works.
4. Let Bob work without asking about every step. In Bob's **Auto-approval Settings**, turn on auto-approval for **Read**, **Edit** and **Execute**. Bob can then read and edit files inside this project folder without asking. With Execute on, Bob runs only commands on the allowed list without asking: read-only ones such as `git status` and `git diff` are on it by default. Any other command still asks first.
5. Allow Bob's test command once. Start a new chat in **Agent** mode and send: `Run the tests with the project's virtual environment and tell me the result.` Bob runs `.venv\Scripts\python -m pytest` on Windows or `.venv/bin/python -m pytest` on macOS. When it asks, click **Allow command globally**. From now on Bob runs the tests without asking. On the day, do the same for other commands Bob keeps asking about: waiting for approvals costs more time than Bob's work.

## Troubleshooting

| Problem | Fix |
|---|---|
| Windows: `python` opens the Microsoft Store, or says "not found" | Reinstall Python from python.org with **Add python.exe to PATH** ticked. Or turn off *Settings → Apps → Advanced app settings → App execution aliases → python.exe*. You can also use `py` instead of `python`. |
| Windows: `Activate.ps1 cannot be loaded because running scripts is disabled` | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again. This only affects the current window. |
| macOS: `python: command not found` | Before the environment is active, use `python3`. After `source .venv/bin/activate`, `python` works. |
| macOS: `xcrun: error: invalid active developer path` when running `git` | Run `xcode-select --install` and try again. |
| `pip install` times out or fails with SSL errors | Your network may need a proxy: `pip install --proxy http://<proxy>:<port> -r requirements.txt`. Ask your IT team for the address. |
| `[FAIL] Port 8050 is free` | Another program uses the port. Run `python run.py --port 8060` and open <http://127.0.0.1:8060>. |
| `[FAIL] Running inside a virtual environment` | Activate it in this terminal first (step 2). Your prompt then starts with `(.venv)`. |
| The browser does not open | Open <http://127.0.0.1:8050> yourself. |
| Bob cannot reach its service | Check that your laptop can reach the internet from the workshop network. Tell your facilitator. |
