# Stretch S1 · Window everywhere

**Points:** 15. **Target time:** about 25 minutes. **Bob mode:** Agent. **Needs:** task 3 working on this laptop.

**The problem.** After task 3, the graph and the packet list follow the selected time window, but the rest of the screen still describes the whole capture. A user who selects ten seconds still reads "5,629 packets" in the summary row.

**The feature.**
- The summary row (**Packets**, **Hosts**, **Conversations**, **Data**, **Duration**) and the overview panel (**Protocols**, **Top talkers**, **Top ports**) show only the selected window.
- In the **Packets** view, the window works **together** with the host, protocol and port filters instead of replacing them.
- **Clear** brings every number back to the whole capture.

**Done means:**
- With a window selected, the Packets number in the summary row matches the packet count in the Packets view.
- In the Packets view, filtering to one host and TCP inside the window gives fewer packets than the window alone. Clearing the window keeps the host and TCP filters.
- Clear: every number is back to the whole capture, for example **5,629 packets, 24 hosts and 107 conversations** in the summary row.
- The windowed summary is computed by the backend, and it has tests, including a combined window + filter test.
- `python -m pytest` passes.

**How to check:** restart the app, drag over the spike around 3:20, compare the summary row with the Packets view, add a host filter, then clear the window and check every number in the summary row again. Passing tests are not enough: check it in the browser.
