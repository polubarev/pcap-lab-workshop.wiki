# Task 4 · Suspicious activity

**Points:** 25. **Target time:** about 30 minutes. **Bob mode:** Agent.

**The feature.** PCAP Lab only draws traffic. Make it point out suspicious behaviour by itself. Detect two patterns in a capture:

- **Port scan:** one host sends TCP connection attempts (SYN packets) to **more than 100 different ports** of one target **within 10 seconds**. Someone is testing which doors are open.
- **Beaconing:** an internal host opens TCP connections to the **same external address at least 5 times**, at **nearly constant intervals** (each gap within 10% of the average gap). Malware checking in with its controller looks like this.

Show the results in the app:

- A **Suspicious activity** section in the overview panel, with one plain sentence per finding (who, to whom, how many ports or connections, over what time or at what interval).
- The hosts involved are drawn **red** in the network graph.

**Done means:**
- The Office network sample shows exactly the suspicious activity it contains, and nothing from normal traffic.
- Both detectors have tests, including one that shows normal traffic is not flagged.
- `python -m pytest` passes.

**How it is scored:** your facilitator checks your findings against the answer key. A finding that is missing or a false alarm costs 5 points.
