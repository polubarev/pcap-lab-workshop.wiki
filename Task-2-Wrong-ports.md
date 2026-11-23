# Task 2 · Wrong ports

**Points:** 15. **Target time:** about 20 minutes. **Bob mode:** Agent.

**The problem.** We planted a bug on purpose. Open the **Office network** sample and look at **Top ports** in the right-hand panel: most of the traffic is web browsing and file sharing, so we expect **TCP 443 (HTTPS)** and **TCP 445 (SMB)** near the top. Instead the top of the list is **TCP 3018**, **TCP 47873** and **TCP 48385**, with no service names. Hosts in the inspector are missing their service names too. DNS and NTP look correct.

**Conditions:**
- First, a test that reproduces the bug: it must fail before the fix. Run it and see it fail.
- Then the fix, and the same test passes.

Bob does not always work test-first by itself: **say it in your prompt** ("first write a test that reproduces the bug and run it to show it fails; only then fix the code").

**Done means:**
- Top ports shows TCP 443 HTTPS and TCP 445 SMB near the top. A few ports without a name remain, such as one between 443 and 445: not every port has a well-known service, so that is expected.
- Your new test fails without the fix and passes with it.
- `python -m pytest` passes.

**How to check:** restart the app (`python run.py`), open the Office network sample and look at Top ports. Show your facilitator the point in the Bob chat where the new test failed before the fix.

<details>
<summary><strong>Stuck? Starter prompt</strong> (try your own first)</summary>

Paste it into a new chat in **Agent** mode:

```text
Bug: when I open the Office network sample, Top ports shows TCP 3018, 47873 and 48385
with no service names. Most of this traffic is web browsing and file sharing, so I expect
TCP 443 (HTTPS) and TCP 445 (SMB) near the top. DNS and NTP look correct.
Find the root cause.

Work test-first: first write a test that reproduces the bug, run it and show me that it
fails. Only then fix the code. Then run the new test and the whole suite with pytest.

At the end, tell me exactly what to check in the app to see that the bug is gone.
```

</details>
