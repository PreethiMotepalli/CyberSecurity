# Preethi Motepalli

**Location:** Vijayawada, India | **Email:** preethim12202@gmail.com | **Phone:** +91-9502800633  
**TryHackMe:** [preethim12202](https://tryhackme.com/p/preethim12202) | **GitHub:** [CyberSecurity-Portfolio](https://github.com/PreethiMotepalli/CyberSecurity) | **Medium:** [@preethim12202](https://medium.com/@preethim12202/management-wants-a-word-1a603c505ffd)

---

## Professional Summary

Cybersecurity student with hands-on lab experience in SOC operations, network analysis, attack simulation, and digital forensics. Actively building practical skills through security labs and projects. Seeking an entry-level **SOC Analyst / VAPT** role.

---

## Technical Skills

* **Domains:** SOC Operations, Incident Response, Vulnerability Assessment, Digital Forensics
* **Security Tools:** SIEM, EDR, IDS, Packet Analysis Tools, Vulnerability Scanners
* **Networking:** TCP/IP, DNS, HTTP/HTTPS, Firewalls
* **Frameworks:** MITRE ATT&CK, OWASP Top 10
* **Programming/Scripting:** Python, Bash

---

## Academic Projects & Labs

### Virtual SOC Deployment & Threat Monitoring (Splunk & Wazuh)
* Architected a virtual Security Operations Center using **Splunk** for log aggregation and **Wazuh** for endpoint detection and response (EDR).
* Ingested multi-source logs, built custom correlation dashboards, and analyzed the Splunk BOT dataset to reconstruct multi-stage cyber attack scenarios.

### Comprehensive Cyber Attack Simulation
* Enumerated, exploited, and mitigated a deliberately vulnerable FTP service in a Kali Linux–Metasploitable2 lab; documented evidence and re-tested the exposed path.
* Investigated a lab FTP exposure using Nmap, Metasploit, Linux process and listener tools, and xinetd configuration review.

### Memory Forensics & Digital Investigation
* Acquired a 4.5 GB RAM image from a Windows 10 VM using Magnet RAM Capture and verified evidence integrity with matching SHA-256 hashes on the source and the Kali analysis machine.
* Analysed the image with Volatility 3 across 12 plugins (pslist, pstree, psscan, cmdline, netscan, svcscan, malfind, dlllist, handles and others) to review 145 processes, parent-child relationships, services and network connections.
* Cross-checked pslist against psscan to rule out hidden processes, and triaged 8 malfind hits, assessing them as Windows Defender engine behaviour because none had PE headers.
* Documented the investigation in a GitHub write-up with a UTC timeline, mapped network connections to PIDs, recorded one unusual parent-child relationship (the capture tool itself) as expected and benign, and stated the lab's limitations.

### Network Traffic Analysis with WireShark
* Built an isolated VirtualBox lab (Kali attacker, Metasploitable2 target, host-only network, snapshots) and verified containment by confirming the target could not reach the internet.
* Captured 4 packet traces (3,150 packets) with tcpdump covering baseline traffic, an Nmap SYN and service scan, and Telnet, FTP and HTTP logins, with SHA-256 hashes recorded for each capture.
* Identified the Nmap scan in Wireshark and tshark from 1,055 SYN packets across 1,000 distinct ports, a fixed source port, a Win=1024 SYN fingerprint, half-open RST teardown, and the Nmap Scripting Engine user-agent and probe URLs; mapped 22 open services on the target.
* Demonstrated cleartext exposure by recovering Telnet and FTP credentials with Follow TCP Stream, and wrote defensive recommendations (retire cleartext protocols, HTTPS and cookie flags, default-deny firewall, SYN-burst and scanner-signature alerts) in a documented GitHub write-up with explicit limitations.

---

## Professional Experience

### AI Trainer & Code Evaluator (RLHF) — Outlier AI
*Nov 2024 – May 2026*
* Evaluated and provided qualitative feedback on AI-generated responses using Reinforcement Learning from Human Feedback (RLHF) to refine model accuracy and alignment.
* Designed and tested complex code-related and technical security prompts, validating AI responses and engineering detailed solutions to address model vulnerabilities.
* Labeled complex datasets and conducted gap analysis to improve model comprehension in technical domains.

---

## Education

* **Master of Science in Computer Science** — University of Maryland, Baltimore County, USA *(Jan 2022 – Dec 2023)*
* **Bachelor of Technology in Information Technology** — Velagapudi Ramakrishna Siddhartha Engineering College *(June 2017 – July 2021)*

---

## Certifications

* **AWS Certified Cloud Practitioner** — Credential ID: `65a4fa0214c94cdbb9e7f0de73c7a789`
* **Google Cybersecurity Professional** — [View Credential](https://www.coursera.org/account/accomplishments/professional-cert/G7WKJ0ALRL6R)
* **Tutedude Cyber Security** — Certificate ID: `TD-PREE-CS-1259`

---

## Additional Links & Write-Ups

* **TryHackMe Profile:** [https://tryhackme.com/p/preethim12202](https://tryhackme.com/p/preethim12202)
* **CTF Write-Ups:** [GitHub TryHackMe Solutions](https://github.com/PreethiMotepalli/CyberSecurity-Portfolio/tree/main/CTF_Scripts/TryHackMe_Solutions)
* **Technical Writing (Medium):** [Management Wants a Word](https://medium.com/@preethim12202/management-wants-a-word-1a603c505ffd)
```
