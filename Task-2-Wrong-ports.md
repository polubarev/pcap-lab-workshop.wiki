# Task 2 · Wrong ports

**Points:** 15. **Target time:** about 20 minutes. **Bob mode:** Agent.

**The problem.** We planted a bug on purpose. Open the **Office network** sample and look at **Top ports** in the right-hand panel: most of the traffic is web browsing and file sharing, so we expect **TCP 443 (HTTPS)** and **TCP 445 (SMB)** near the top. Instead the list shows **TCP 47873** and **TCP 48385** with no service names. Hosts in the inspector are missing their service names too. DNS and NTP look correct.

**Conditions:**
- First, a test that reproduces the bug: it must fail before the fix. Run it and see it fail.
- Then the fix, and the same test passes.

**Done means:**
- Top ports shows TCP 443 HTTPS and TCP 445 SMB.
- Your new test fails without the fix and passes with it.
- `python -m pytest` passes.

**How to check:** restart the app (`python run.py`), open the Office network sample and look at Top ports. Show your facilitator the point in the Bob chat where the new test failed before the fix.
