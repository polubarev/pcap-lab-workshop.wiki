# Task 5 · Decoder challenge

**Bob mode:** Agent.

**The incident.** A field sensor gateway (`10.20.0.77`) reports to a ground station (`10.20.0.10`) over UDP port 5555, using a protocol nobody documented properly. Somewhere in this traffic the sensor sends a **text message**. Find it.

In PCAP Lab these packets show only as **Data**: raw bytes. All we have are incomplete notes recovered from an old wiki: [`docs/sensor-link-notes.md`](https://github.com/polubarev/pcap-lab-workshop/blob/main/docs/sensor-link-notes.md) in the repository.

**What to build:**

1. **A decoder for the protocol.** Selecting a port-5555 packet in the Packets view shows a decoded layer with every field, the decoded value (temperature, battery voltage or text), and whether the CRC is valid. Hovering a field highlights its bytes. The app already has a plugin mechanism for application protocols: find out how DNS is decoded.
2. **The hidden message.** Reconstruct the text message from the traffic and show it in the app, or print it with a script in the repository. It must come out of your code, not be put together by hand.

**Done means:**
- The decoded fields appear for every port-5555 packet.
- Your code reveals the message, and it reads as a sentence.
- The parser has tests. `python -m pytest` passes.
