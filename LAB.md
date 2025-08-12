# Project: Cybersecurity Defensive Lab

## 1. Mission Objective (ภารกิจหลัก)

- **Primary Goal:** To establish a secure, isolated environment (sandbox) for the analysis of malware, the study of attack vectors, and the development of defensive security postures.
- **Ethical Guideline:** All activities within this lab are for educational and defensive research purposes only. No interaction with live, production systems is permitted.

---

## 2. Lab Architecture (สถาปัตยกรรมของแล็บ)

This lab is comprised of several key virtualized components designed to simulate a small corporate network while maintaining complete isolation.

- **Component 1: The Honeypot Server**
  - **OS:** Debian Linux (Low-interaction Honeypot)
  - **Purpose:** Deployed in a DMZ (Demilitarized Zone) to attract and log initial attack attempts (e.g., port scanning, brute-force login attempts).
  - **Key Software:** `Cowrie` (SSH/Telnet honeypot), `Dionaea` (Malware-capturing honeypot).

- **Component 2: The Analysis Virtual Machine (VM)**
  - **OS:** Windows 10 with no network access (Air-gapped).
  - **Purpose:** A safe environment for static and dynamic analysis of captured malware samples.
  - **Key Software:**
    - **Debuggers:** `x64dbg`
    - **Disassemblers:** `IDA Free`
    - **Network Simulators:** `Fakenet-NG`
    - **Process Monitoring:** `Process Hacker`, `ProcMon`

- **Component 3: Security Information and Event Management (SIEM)**
  - **OS:** Ubuntu Server
  - **Purpose:** To aggregate, correlate, and visualize logs from all components within the lab.
  - **Key Software:** `Wazuh` or `Elasticsearch/Logstash/Kibana (ELK) Stack`.

- **Component 4: Firewall & Intrusion Detection System (IDS)**
  - **Purpose:** Acts as the lab's perimeter defense.
  - **Key Software:** `pfSense` (Firewall) with `Snort` (IDS/IPS package).

![Lab Diagram](https://i.imgur.com/example-diagram.png)  *(คุณสามารถสร้าง Diagram ของคุณเองแล้วใส่ลิงก์รูปภาพที่นี่)*

---

## 3. Standard Operating Procedures (SOPs)

- **SOP-01: Malware Sample Handling**
  1.  Any potential malware sample acquired from the honeypot must first be scanned on `VirusTotal`.
  2.  The sample's hash (SHA256) must be logged.
  3.  Transfer the sample to the Analysis VM using a secure, isolated host-only file share. **NEVER** use direct network connections.
  4.  Begin static analysis before attempting to execute the sample.

- **SOP-02: Incident Response Drill (Port Scan Detected)**
  1.  The `Snort` sensor on `pfSense` triggers an alert for a coordinated port scan against the Honeypot.
  2.  The alert is forwarded to the `SIEM`.
  3.  **Action:** Log the source IP address. Check the IP against threat intelligence feeds like `AbuseIPDB`. Do not block the IP immediately; monitor for further action to understand the attacker's intent.

---

## 4. Threat Intelligence Feeds (แหล่งข้อมูลอ้างอิง)

- [VirusTotal](https://www.virustotal.com/)
- [AbuseIPDB](https://www.abuseipdb.com/)
- [ANY.RUN](https://any.run/) (Public malware analysis sandbox)
