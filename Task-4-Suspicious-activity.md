# Task 4 · Suspicious activity

**Points:** 25. **Target time:** about 30 minutes. **Bob mode:** Agent.

**The feature.** PCAP Lab only draws traffic. Make it point out suspicious behaviour by itself. Detect two patterns in a capture:

- **Port scan:** one host sends TCP connection attempts (SYN packets) to **more than 100 different ports** of one target **within 10 seconds**. Someone is testing which doors are open.
- **Beaconing:** an internal host opens TCP connections to the **same external address at least 5 times**, at **nearly constant intervals** (each gap within 10% of the average gap). Malware checking in with its controller looks like this.

Show the results in the app:

- A **Suspicious activity** section in the overview panel, with one plain sentence per finding (who, to whom, how many ports or connections in total, over what time or at what interval).
- The hosts involved are drawn **red** in the network graph.

**Done means:**
- The Office network sample shows exactly the suspicious activity it contains, and nothing from normal traffic.
- Both detectors have tests, including one that shows normal traffic is not flagged.
- `python -m pytest` passes.

**How it is scored:** your facilitator checks your findings against the answer key. A finding that is missing or a false alarm costs 5 points.

<details>
<summary><strong>Stuck? Starter prompt</strong> (try your own first)</summary>

Paste it into a new chat in **Agent** mode:

```text
Add detection of suspicious activity to PCAP Lab.

- Port scan: one host sends TCP connection attempts (SYN packets) to more than 100
  different ports of one target within 10 seconds.
- Beaconing: an internal host opens TCP connections to the same external address at
  least 5 times, at nearly constant intervals (each gap within 10% of the average gap).

Show the results in a "Suspicious activity" section of the overview panel, one plain
sentence per finding: who, to whom, the total number of ports or connections, and over
what time or at what interval. Draw the hosts involved in red in the network graph.

Write the tests first: both detectors, including one that shows normal traffic is not
flagged. Then implement and run the whole test suite. At the end, list the findings for
the Office network sample and tell me exactly what to check in the browser.
```

</details>
