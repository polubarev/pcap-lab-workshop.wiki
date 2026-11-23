# Stretch S4 · pcapng support

**Points:** 20. **Target time:** about 30 minutes. **Bob mode:** Agent.

**The problem.** Wireshark saves captures as **pcapng** by default, and PCAP Lab only reads the older pcap format. Opening a pcapng file today shows "This is a pcapng file. Save it as…". The repository has the same office traffic in both formats: `samples/office-network.pcap` and `samples/office-network.pcapng`.

**The feature.**
- PCAP Lab opens pcapng files, from the start screen and by upload.
- The start screen lists `office-network.pcapng` as a sample. `samples/catalog.json` already has its title and description.
- The upload box accepts pcapng files and says so (today it says ".pcap" only).
- Packet details and the hex view work as before.

pcapng is a public format: Bob can work from its specification (IETF draft *PCAP Now Generic (pcapng) Capture File Format*). No new libraries: read it in plain Python like the existing pcap reader.

**One test changes meaning.** `test_rejects_pcapng` in `tests/test_pcap_reader.py` checks today's behaviour, that pcapng is refused. Bob's project rules forbid deleting tests, so tell Bob it may replace this one with a test that pcapng now opens.

**Done means:**
- The pcapng sample shows exactly the same summary as the pcap sample: packets, hosts, conversations, data, **duration**, and the same Traffic over time chart.
- Uploading the pcapng file gives the same result, and the upload box mentions pcapng.
- Tests for the pcapng reader, including one that compares the two samples.
- `python -m pytest` passes.

**How to check:** restart the app, open both samples one after the other and compare the summary row and the chart.
