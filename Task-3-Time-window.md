# Task 3 · Time window

**Points:** 20. **Target time:** about 30 minutes. **Bob mode:** start in Plan, then Agent.

**The feature.** The **Traffic over time** chart shows when things happen, but you cannot zoom in on a moment. Add a time window:

- Drag across the Traffic over time chart to select a time range. The selected range is visibly highlighted on the chart.
- The **network graph** and the **packet list** then show only packets inside that range.
- A **Clear** control returns to the whole capture.

**How to work:** start the chat in **Plan** mode. Bob studies the code, asks you a few design questions and writes a plan. Read it, ask for changes if needed, then approve it: Bob switches to Agent mode and builds it.

**Done means:**
- Dragging over the tall spike (around 3:20) shows a graph dominated by one conversation, and the packet list count drops to a few thousand packets.
- Clear brings back all 5,629 packets.
- The filtering is done by the backend API (not by hiding data in the browser), and it has tests.
- `python -m pytest` passes.

**How to check:** restart the app, open the Office network sample, drag over the spike, look at the graph and the Packets view, then clear the selection.
