# Task 3 · Time window

**Points:** 20. **Target time:** about 30 minutes. **Bob mode:** start in Plan, then Agent.

**The feature.** The **Traffic over time** chart shows when things happen, but you cannot zoom in on a moment. Add a time window:

- Drag across the Traffic over time chart to select a time range. The selected range is visibly highlighted on the chart.
- The **network graph** and the **packet list** then show only packets inside that range.
- A **Clear** control returns to the whole capture.

**How to work:** start the chat in **Plan** mode. Bob studies the code, asks you a few design questions and writes a plan. Read it, ask for changes if needed, then approve it: Bob switches to Agent mode and builds it.

**Done means:**
- Dragging over the tall spike (around 3:20) shows a graph dominated by one conversation, and the packet list count drops to about 2,000 packets.
- Clear brings back all 5,629 packets.
- The filtering is done by the backend API (not by hiding data in the browser), and it has tests.
- `python -m pytest` passes.

**How to check:** restart the app, open the Office network sample, drag over the spike, look at the graph and the Packets view, then clear the selection.

**Passing tests are not enough here.** In our rehearsal, the first version passed every test and still filtered nothing in the browser. Bob cannot see the browser; you can. If it does not work, tell Bob exactly what you did and what you saw.

<details>
<summary><strong>Stuck? Starter prompt</strong> (try your own first)</summary>

Paste it into a new chat in **Plan** mode:

```text
I want a time-window filter. On the "Traffic over time" chart, let me drag to select a
time range, and highlight the selected range on the chart. The network graph and the
packet list should then show only the packets inside that range, and a Clear button
should return to the whole capture.

Do the filtering in the backend API (new parameters on the graph and packets endpoints)
and make sure the frontend really sends the selected range to them. Add tests for the
backend filter, written before the code. Keep the existing UI style.

Plan it first; after I approve, implement it and run the whole test suite.
At the end, tell me exactly what to click in the browser and what I should see.
```

</details>
