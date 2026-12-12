# Resume Bullets: Network Traffic Analysis

**Project heading**
Full Attack Simulation & Network Traffic Analysis | Wireshark, tcpdump, Nmap, Kali Linux, Metasploitable2, VirtualBox | [GitHub link]

**Main version (4 bullets)**
- Built an isolated VirtualBox lab (Kali attacker, Metasploitable2 target, host-only network, snapshots) and verified containment by confirming the target could not reach the internet.
- Captured 4 packet traces (3,150 packets) with tcpdump covering baseline traffic, an Nmap SYN and service scan, and Telnet, FTP and HTTP logins, with SHA-256 hashes recorded for each capture.
- Identified the Nmap scan in Wireshark and tshark from 1,055 SYN packets across 1,000 distinct ports, a fixed source port, a `Win=1024` SYN fingerprint, half-open RST teardown, and the `Nmap Scripting Engine` user-agent and probe URLs; mapped 22 open services on the target.
- Demonstrated cleartext exposure by recovering Telnet and FTP credentials with Follow TCP Stream, and wrote defensive recommendations (retire cleartext protocols, HTTPS and cookie flags, default-deny firewall, SYN-burst and scanner-signature alerts) in a documented GitHub write-up with explicit limitations.

**Shorter version (2 bullets)**
- Captured and analysed 3,150 packets in Wireshark across baseline, Nmap scan and cleartext-login scenarios in an isolated lab, identifying scan signatures (1,000 ports probed, fixed source port, half-open resets, Nmap NSE user-agent) and mapping 22 open services.
- Showed Telnet and FTP credentials are recoverable from packet captures, and documented firewall, IDS and protocol-hardening recommendations with screenshots and stated limitations.

**Skills line**
Wireshark · tcpdump · tshark · Nmap · packet analysis · network reconnaissance detection · cleartext protocol risks · IDS detection ideas · lab isolation · DFIR documentation

**Interview notes**
- Be ready to explain a SYN scan: why open ports reply SYN/ACK and get reset by the scanner, and why closed ports reply RST.
- Be ready to explain why `-sV` creates extra full connections and where the extra 55 SYN packets come from (this is an inference from the counts, so say so).
- The IDS rules in the write-up are untested sketches. Say "drafted", not "deployed".
- All credentials were public defaults on a deliberately vulnerable VM. Do not describe it as a real compromise.
