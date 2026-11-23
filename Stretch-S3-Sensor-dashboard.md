# Stretch S3 · Sensor dashboard

**Points:** 15. **Target time:** about 25 minutes. **Bob mode:** Agent. **Needs:** task 5 working on this laptop.

**The feature.** The sensor gateway does not only send a message: it reports temperature and battery voltage all through the capture. Show them.

- A new API endpoint returns the sensor's readings with their time: temperature in °C and battery in mV. Frames with a bad CRC are left out.
- The overview panel shows a small **Sensor** chart: temperature over time, and the battery readings. Keep the existing UI style; no new browser libraries.
- Hovering a point or reading its label shows the time and the value.

**Done means:**
- The chart shows every temperature reading in the capture and every battery reading.
- The first temperature point is the one in the worked example in `docs/sensor-link-notes.md`.
- The endpoint has tests, including one where a reading frame with a bad CRC is left out. The sample has no damaged reading frame, so this test is the only way to show it.
- `python -m pytest` passes.

**How to check:** restart the app, open the Office network sample and look at the overview panel. Ask Bob how many readings of each kind there are and compare with the chart.
