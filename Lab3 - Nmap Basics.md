# Lab 3 — Nmap Basics

## 🎯 Objective
My purpose of this lab was to learn the basics of port scanning using Nmap and understand how to identify listening services on a local machine.

---

## 🖥️ Environment
- macOS
- Terminal (zsh)
- Nmap 7.99

---

## Commands & Results

### 1. Initial scan
```bash
nmap localhost
nmap 127.0.0.1

```
#### 🔍 Analysis & Findings:
 - Both scans dropped identical results. Confirms that localhost points straight to the standard IPv4 loopback address (127.0.0.1) out of the box.
 - Found three open TCP ports:
 - 5000/tcp — AirPlay Receiver (default service on modern macOS).
 - 7000/tcp — Apple AirPlay stream.
 - 8021/tcp — Some local background app agent.
 - Nmap automatically scanned the top 1,000 most common ports because we didn't specify any flags.

---
### 2. Service detection
```bash
nmap -sV localhost

```
#### 🔍 Analysis & Findings:
 - The -sV flag forced Nmap to knock on ports (5000, 7000, 8021) to grab protocol banners and fingerprints the exact service version.
 - Result: Nmap successfully recognized them as native Apple daemons. Everything is clean. These are legitimate OS processes, not rogue maleware.
 ---
### 3. Port range scan
```bash
nmap -p 1-100 localhost
nmap -p 22 localhost
nmap -p 53 localhost
nmap -p 443 localhost

```
#### 🔍 Analysis & Findings:
 - Scanning the custom range (-p 1-100): Showed that all 100 baseline ports are closed. 
 - Double-checked infrastructure: Port 22 (SSH), Port 53 (DNS), and Port 443 (HTTPS) are not responding. There are no dagerouse or default management interfaces are exposed.
 ---
### 4. Verifying Processes
```bash
lsof -iTCP -sTCP:LISTEN

```
#### 🔍 Analysis & Findings:
 - While Nmap checks ports from "outside" (network view), lsof inspects what's going on under the hood directly from the kernal.
 - The lsof output matched Nmap's scan 1-to-1. It pinpointed the exact Process IDs (PIDs) running on macOS that are bound to ports 5000, 7000, and 8021. Doing this cross-verification is a fundamental skill for a SOC analyst when validation network anomalies.
---
## 📝 Key Learnings & Takeaways
 - Learned how to pair network-level scanning (Nmap) with local host diagnostics (lsof) for a full 360-degree view of system ports.
 - Understood how narrowing down ports with the -p flag cuts scan times and changes the reconnaissance scope.
 - Got hands-on experience with banner grabbing and service version detection (-sV).
```
