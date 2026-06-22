# 🛡️ Cybersecurity Notes

Personal notes and hands-on lab write-ups for SOC analysis and networking.

## 🛠️ Skills & Tools Verified 

### Wireshark
* **DNS traffic analysis:** Captured live traffic and identified standard queries/responses structures.
* **HTTPS traffic analysis:** Observed encrypted HTTPS traffic and analyzed active TLS connections.
* **TCP session analysis:** Investigated TCP flags and connection flows during session states. 
    > *Note:* Discovered that if a capture starts inside an already active session, filters like `tcp.flags.syn == 1` will return 0 results since initialization packets are missing.
* **Packet filtering:** Applied targeted display filters (`tcp.flags`, `tcp.flags.syn`) for traffic isolation.

### Networking & Tools
* **Protocols:** TCP/IP fundamentals, DNS resolution architeture.
* **CLI Tools:** macOS Terminal navigation, `ifconfig`, `netstat`, `lsof`.

---

## 🔬 Hands-on Labs

### Lab 1: DNS Analysis
Filtered and inspected live network traffic to analyze how domain names are resolved and verify DNS resource records.

### Lab 2: HTTPS & TCP Analysis
Analyzed encrypted web data streams, troubleshooted missing flags, and verified connection states.
