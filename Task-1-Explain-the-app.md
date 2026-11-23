# Task 1 · Explain the app

**Points:** 10. **Target time:** about 15 minutes. **Bob mode:** Ask.

**The task.** Without changing any code, use Bob to understand PCAP Lab and explain the whole path from the moment a user clicks the **Office network** sample until the network graph appears on screen: which files and functions run, what data structures are built in between, and which API calls the browser makes.

Then answer these three questions with Bob's help:

1. Where does a port number get its service name, for example 443 → HTTPS, and where is that name shown in the UI?
2. How does the app decide that a host is "internal"?
3. Where would you add support for a new application protocol, so that its fields appear in the packet details panel?

**Done means:**
- A written explanation and a diagram of the flow (Bob can draw it as a Mermaid diagram).
- Correct answers to the three questions, with file names.
- `git status` shows no changed files.

**How it is scored:** your facilitator reads your diagram and asks one follow-up question.

<details>
<summary><strong>Stuck? Starter prompt</strong> (try your own first)</summary>

Paste it into a new chat in **Ask** mode:

```text
I'm new to this project. Without changing any files, explain the full path from the
moment a user clicks the "Office network" sample on the start screen until the network
graph appears: which frontend files and functions run, which API calls the browser makes,
which backend functions handle them, and what data structures are built in between.
Draw it as a Mermaid sequence diagram.

Then answer, with file and function names:
1. Where does a port number get its service name, for example 443 -> HTTPS,
   and where is that name shown in the UI?
2. How does the app decide that a host is internal?
3. Where would I add support for a new application protocol so that its fields
   appear in the packet details panel?
```

</details>
