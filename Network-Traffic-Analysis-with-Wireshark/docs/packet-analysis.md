# Packet Analysis: Nmap Scan and Cleartext Protocols in Wireshark

**Project: Full Attack Simulation & Network Traffic Analysis**

| | |
|---|---|
| **Attacker / capture host** | Kali Linux, `192.168.56.101` |
| **Target** | Metasploitable2, `192.168.56.102` (deliberately vulnerable) |
| **Network** | VirtualBox host-only, `192.168.56.0/24`, no route to the internet |
| **Tools** | Nmap 7.99, tcpdump, Wireshark, tshark, capinfos |
| **Captures** | 4 `.pcap` files, 3,150 packets in total |
| **Result** | An Nmap SYN and service scan, a Telnet login, an FTP login and an HTTP login were each captured, identified and mapped to specific IPs, ports and packet patterns. Telnet and FTP credentials were readable in plain text with Follow TCP Stream. |

---

## 1. Objective and Scope

Generate three distinct kinds of traffic between two lab VMs, capture them, and learn to tell them apart in Wireshark:

1. **Baseline:** ordinary activity (ping, HTTP requests).
2. **Reconnaissance:** an Nmap SYN scan with service detection (`-sS -sV`).
3. **Cleartext protocols:** HTTP, Telnet and FTP logins, to see what an eavesdropper would see.

For each, I recorded the source and destination IPs, ports, protocols and packet patterns, and turned them into defensive recommendations.

**Scope and safety.** Everything ran between my own VMs on an isolated host-only network. The target is Metasploitable2, which is deliberately vulnerable and must never be exposed to a real network. All credentials shown are its public defaults (`msfadmin` / `msfadmin`, and DVWA's `admin` / `password`). No exploitation was performed. Port 1524 (a planted backdoor shell) was observed in the scan but never connected to.

---

## 2. Lab Setup and Isolation

### 2.1 Repository

![Repository created with git init](../screenshots/01-repo-init.png)

*Figure 1. Project folders (`docs`, `captures`, `screenshots`) created and `git init` run on Kali.*

### 2.2 Network configuration

The VirtualBox host-only network has the host adapter at `192.168.56.1/24` with a DHCP server (`192.168.56.100`, leasing `.101` to `.254`).

![VirtualBox host-only network and DHCP server](../screenshots/02-vbox-hostonly-network.png)

*Figure 2. VirtualBox Network Manager: host-only network `192.168.56.1/24`, DHCP enabled.*

Both VMs have **only** a host-only adapter (no NAT, no bridged), so neither can reach the internet or the home network.

![Metasploitable2 adapter settings](../screenshots/03-metasploitable-adapter.png)

*Figure 3. Metasploitable2, Adapter 1: Host-only Adapter, Intel PRO/1000 MT, MAC `08:00:27:8A:37:78`, promiscuous mode Deny.*

![Kali adapter settings](../screenshots/04-kali-adapter.png)

*Figure 4. Kali, Adapter 1: Host-only Adapter, Intel PRO/1000 MT, MAC `08:00:27:8A:5E:8C`, promiscuous mode Deny.*

![IP addresses of both VMs](../screenshots/05-ip-addresses.png)

*Figure 5. `ip a` on Kali (`eth0`, 192.168.56.101/24) and `ifconfig` on Metasploitable2 (`eth0`, 192.168.56.102). Both VM titles show the `pre-network-test` snapshot.*

| Host | Interface | IP | MAC |
|---|---|---|---|
| Kali (attacker, capture point) | `eth0` | 192.168.56.101 | 08:00:27:8a:5e:8c |
| Metasploitable2 (target) | `eth0` | 192.168.56.102 | 08:00:27:8a:37:78 |
| VirtualBox host adapter | n/a | 192.168.56.1 | n/a |

### 2.3 Connectivity and isolation checks

![Ping in both directions](../screenshots/06-ping-connectivity.png)

*Figure 6. Ping works both ways with 0% loss. (The first attempt, to `192.168.156.102`, was a typo and failed with "Network is unreachable".)*

![Metasploitable2 cannot reach the internet](../screenshots/07-isolation-check.png)

*Figure 7. `ping -c 2 8.8.8.8` from Metasploitable2 fails with "Network is unreachable", confirming the vulnerable VM is isolated.*

---

## 3. Capture Method and Files

Each scenario was captured separately on Kali's host-only interface so every file stays clean and easy to analyse:

```bash
sudo tcpdump -i eth0 -w captures/<name>.pcap
```

![Baseline tcpdump started](../screenshots/08-baseline-tcpdump-start.png)

*Figure 8. Baseline capture started at 09:46:11 UTC (`date -u` recorded in `docs/notes.txt`).*

![Nmap tcpdump started](../screenshots/12-nmap-tcpdump-start.png)

*Figure 12. Scan capture started at 09:53:40 UTC.*

![Listing of capture files](../screenshots/16-captures-listing.png)

*Figure 16. Capture files after the first three scenarios, with the Nmap output file.*

![SHA-256 hashes of the captures](../screenshots/17-capture-sha256.png)

*Figure 17. SHA-256 of every capture, saved to `docs/capture-hashes.txt`.*

![tshark and capinfos results](../screenshots/33-tshark-counts-capinfos.png)

*Figure 33. Exact packet counts and capture durations from `tshark` and `capinfos`.*

| File | Scenario | Packets | Duration | First to last packet (UTC) | SHA-256 |
|---|---|---|---|---|---|
| `01-baseline.pcap` | Baseline | 83 | 251.05 s | 09:46:26 to 09:50:37 | `713016f124674ee640cfb30f8e6e2fa92a395d72f658ee58c2ea276b0814b125` |
| `02-nmap-scan.pcap` | Nmap `-sS -sV` | 2,561 | 34.09 s | 09:54:06 to 09:54:40 | `d6f6bbd347b61b0a392979520349c892f9935571e0cdb82f0eeeff83ae276175` |
| `03-cleartext.pcap` | HTTP login, refused FTP on 21, Telnet login | 440 | 6,959.31 s | 10:01:26 to 11:57:25 | `49f47fc090e110be3e5d2ee78fb12e9170ed4aea5435eb5b0e80a2160d94679d` |
| `04-ftp.pcap` | FTP login on port 2121 | 66 | 48.80 s | 11:59:18 to 12:00:07 | `c70ad173e80df058f9eba42eaf5d288050b18e555955b26865bd3e634ed43db9` |

**Time zones.** Wireshark, `ls` and `capinfos` show Kali's local time, which is **EST (UTC-5)**; `date -u` shows UTC. The table above is converted to UTC so it matches the `date -u` stamps. For example, `02-nmap-scan.pcap` is shown as 04:54:06 to 04:54:40 in Figure 33.

**Why `03-cleartext.pcap` is so long.** The capture was left running while I troubleshot why FTP on port 21 refused connections (Section 6.3). The 440 packets are mostly idle background traffic around the actual tests.

---

## 4. Scenario 1: Baseline Traffic

Ordinary, low-volume activity from both directions:

```bash
ping -c 5 192.168.56.102                          # from Kali
curl -s http://192.168.56.102/ > /dev/null        # from Kali
curl -s http://192.168.56.102/dvwa/ > /dev/null   # from Kali
ping -c 5 192.168.56.101                          # from Metasploitable2
```

![curl requests to the target web server](../screenshots/09-baseline-curl.png)

*Figure 9. Two `curl` requests to the target's web server (`/` and `/dvwa/`).*

![Ping from Metasploitable2 to Kali](../screenshots/10-baseline-ping-from-target.png)

*Figure 10. Five pings from Metasploitable2 to Kali: 0% loss, round-trip average about 6.3 ms.*

![Baseline capture saved](../screenshots/11-baseline-capture-saved.png)

*Figure 11. `01-baseline.pcap` saved (12 KB).*

The baseline file holds **83 packets over 251 seconds**, roughly one packet every three seconds. Its content (ARP, ICMP and a few HTTP requests, plus background broadcast and multicast chatter) is generated by the commands above. The scan capture also contains the same kind of background noise before the scan starts (Section 5.2), and it is the quiet contrast to what follows.

---

## 5. Scenario 2: Nmap SYN and Service Scan

### 5.1 Command and result

```bash
sudo nmap -sS -sV 192.168.56.102 -oN captures/nmap-sS-sV.txt
```

![Nmap output](../screenshots/13-nmap-scan-output.png)

*Figure 13. Nmap result: 22 open ports and 978 closed ports (they answered with a reset), scanned in 12.41 seconds. The MAC address confirms the target is a VirtualBox NIC.*

| Port | Service | Version reported | Sent in cleartext? |
|---|---|---|---|
| 22 | ssh | OpenSSH 4.7p1 | No (encrypted, but very old) |
| 23 | telnet | Linux telnetd | **Yes** |
| 25 | smtp | Postfix smtpd | Yes (unless STARTTLS is used) |
| 53 | domain | ISC BIND 9.4.2 | Yes |
| 80 | http | Apache httpd 2.2.8 | **Yes** |
| 111 | rpcbind | RPC #100000 | Yes |
| 139, 445 | netbios-ssn | Samba smbd 3.X to 4.X | Partly |
| 512 | exec | netkit-rsh rexecd | **Yes** |
| 513 | login | rlogind | **Yes** |
| 514 | shell | Netkit rshd | **Yes** |
| 1099 | java-rmi | GNU Classpath grmiregistry | Yes |
| 1524 | bindshell | "Metasploitable root shell" | **Yes, and unauthenticated by design** |
| 2049 | nfs | RPC #100003 | Yes |
| 2121 | ftp | ProFTPD 1.3.1 | **Yes** |
| 3306 | mysql | MySQL 5.0.51a | Yes (unless TLS is enabled) |
| 5432 | postgresql | PostgreSQL 8.3.0 to 8.3.7 | Yes (unless TLS is enabled) |
| 5900 | vnc | VNC protocol 3.3 | Yes (session unencrypted) |
| 6000 | X11 | access denied | Yes |
| 6667 | irc | UnrealIRCd | Yes |
| 8009 | ajp13 | Apache Jserv 1.3 | Yes |
| 8180 | http | Apache Tomcat/Coyote 1.1 | **Yes** |

Many of the services that are open here send credentials or data unencrypted. That is what drives the recommendations in Section 8.

### 5.2 What the scan looks like in Wireshark

I opened `02-nmap-scan.pcap` (2,561 packets) and worked through it with display filters.

![Overview of the scan capture](../screenshots/18-nmap-capture-overview.png)

*Figure 18. The unfiltered capture. Before the scan, packets 1 to 10 are background noise: multicast DNS queries (a Chromecast lookup) from the VirtualBox host adapter `192.168.56.1`, a NetBIOS "Local Master Announcement" from the target (packets 7 and 8), and ARP (packets 9 and 10: Kali asks "Who has 192.168.56.102?"). At 22.001 s the scan begins with a burst of SYN packets from `192.168.56.101`.*

![Filter: target IP](../screenshots/19-filter-target-ip.png)

*Figure 19. `ip.addr == 192.168.56.102`. The multicast noise is gone and the SYN probes (grey) and the target's immediate RST replies (red) are paired up.*

**SYN probes.**

![SYN probes](../screenshots/20-syn-probes.png)

*Figure 20. `tcp.flags.syn == 1 && tcp.flags.ack == 0`. Every probe comes from the same source port (**38993**) and goes to a different destination port in no obvious order (993, 8080, 3389, 587, 110, 1720, 995, 1723, 8888, 21 ...). Each is a 58-byte packet with `Win=1024` and `MSS=1460` as its only option, and the first ten arrive within about one millisecond.*

**Open ports answer SYN/ACK.**

![SYN/ACK replies](../screenshots/21-syn-ack-open-ports.png)

*Figure 21. `tcp.flags.syn == 1 && tcp.flags.ack == 1`. Only the open ports answer, from `192.168.56.102` with `Win=5840` and `MSS=1460`. The 22 replies visible here come from ports 111, 5900, 23, 22, 25, 139, 445, 3306, 53, 80, 6667, 8009, 2121, 1099, 6000, 513, 514, 5432, 8180, 512, 2049 and 1524, which matches Nmap's list of 22 open ports exactly.*

**Closed ports answer RST.**

![RST replies](../screenshots/22-rst-closed-ports.png)

*Figure 22. `tcp.flags.reset == 1`. Closed ports reply `[RST, ACK]` with `Win=0` (for example 993, 8080, 3389, 587, 110, 21). The RSTs sent **from Kali** (`192.168.56.101` to ports 111, 5900, 23, 22, 25) are the other half of the SYN-scan signature: Kali never completes the handshake for open ports, it tears the connection down with a reset. That "half-open" behaviour is why a SYN scan is also called a stealth scan.*

![Port 21 refused](../screenshots/28-port21-rst.png)

*Figure 28. `tcp.port == 21 && tcp.flags.reset == 1`. Port 21 answers with `[RST, ACK]` at 22.0088 s. Nothing is listening on the standard FTP port (see Section 6.3).*

**Exact counts (from `tshark`, Figure 33):**

| Measurement | Count |
|---|---|
| SYN packets (SYN set, ACK not set) | 1,055 |
| SYN/ACK packets (open-port replies) | 77 |
| RST packets (both directions) | 1,009 |
| Distinct destination ports probed | **1,000** |

The 1,000 distinct ports match Nmap's default scan of the top 1,000 TCP ports (22 open + 978 closed, as Nmap reported). The 55 SYN packets beyond the 1,000 probes, and the 55 SYN/ACKs beyond the 22 from the sweep (77 = 22 + 55), fit the extra full connections that service detection (`-sV`) opens. That reading is my inference from the numbers and the next section.

### 5.3 Service detection (`-sV`)

After the sweep, Nmap opens **full** connections to open ports to read banners and probe services. They are easy to tell apart from the sweep: each uses a new source port, a different TCP window (`Win=64240`) and TCP options (SACK, timestamps, window scale 1024).

![HTTP ports 80 and 8180](../screenshots/23-http-ports-80-8180.png)

*Figure 23. `tcp.port == 80 || tcp.port == 8180`. For port 80: the half-open sweep probe at 22.009 s (packets 47, 76, 77: SYN, SYN/ACK, RST) is followed at 22.33 s by a complete handshake from a new source port (60452), then `GET / HTTP/1.0` and `200 OK` at 28.33 s. Port 8180 gets the same treatment (source ports 38993 for the sweep, 59806 for detection).*

![TCP conversations](../screenshots/24-tcp-conversations.png)

*Figure 24. Statistics, Conversations, TCP tab, limited to the display filter above: 20 conversations to ports 80 and 8180. Two are the 3-packet half-open sweep probes (source port 38993). The other 18 are service-detection connections from different source ports, each exchanging 6 to 16 packets.*

![HTTP requests Nmap sent](../screenshots/25-nmap-http-probes.png)

*Figure 25. `arp || icmp || http` on the scan capture. Between 28 s and 34 s Nmap sends a series of unusual HTTP requests, which are strong scan indicators: `GET /nice%20ports%2C/Tri%6Eity.txt%2ebak`, `GET /nmaplowercheck<number>`, `POST /sdk`, and `GET /HNAP1`. The server answers most with `404 Not Found`.*

![POST /sdk requests](../screenshots/26-nmap-post-sdk.png)

*Figure 26. `http.request.method == "POST"` on the scan capture: two `POST /sdk` requests (packets 2368 and 2370). These are Nmap probes, not user logins.*

![Follow HTTP stream of the Nmap probe](../screenshots/27-nmap-nse-follow-http.png)

*Figure 27. Follow HTTP Stream on `POST /sdk`. The request carries the User-Agent `Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)` and a SOAP body probing for a VMware management interface. Apache replies `404 Not Found`. The tool announces itself in its own User-Agent.*

### 5.4 Indicators of an Nmap scan

| Indicator | Where | Value observed |
|---|---|---|
| One source IP sweeping many ports | Fig. 20, Fig. 33 | `192.168.56.101` to 1,000 distinct ports on `192.168.56.102` |
| Fixed source port during the sweep | Fig. 20 | `38993` for every SYN probe |
| Very fast, randomised order | Fig. 20 | Port order scrambled; first 10 SYNs within about 1 ms |
| Distinct SYN fingerprint | Fig. 18, 20 | 58-byte packet, `Win=1024`, `MSS=1460` only |
| Half-open teardown | Fig. 22 | Open port: SYN, SYN/ACK, **RST** from the scanner |
| Closed-port replies | Fig. 22 | `[RST, ACK]`, `Win=0` |
| Burst of new connections for banners | Fig. 23, 24 | 18 extra conversations on ports 80 and 8180 alone |
| Scripting Engine user-agent | Fig. 27 | `Nmap Scripting Engine` |
| Characteristic probe URLs | Fig. 25 | `/nmaplowercheck...`, `/nice ports,/Trinity.txt.bak`, `POST /sdk`, `/HNAP1` |

The whole sweep takes a fraction of a second (the 22 open-port replies in Fig. 21 all arrive between 22.01 s and 22.20 s); the rest of the roughly 12-second scan is service detection.

---

## 6. Scenario 3: Cleartext Protocols

### 6.1 HTTP login (DVWA)

```bash
curl -s -i -d "username=admin&password=password&Login=Login" http://192.168.56.102/dvwa/login.php
```

The terminal output showed a successful login redirect and a session cookie:

```
HTTP/1.1 302 Found
Server: Apache/2.2.8 (Ubuntu) DAV/2
X-Powered-By: PHP/5.2.4-2ubuntu5.10
Set-Cookie: PHPSESSID=<session id>; path=/
Set-Cookie: security=high
Location: index.php
```

Observations: the credentials travel in the body of an unencrypted POST, the `302` to `index.php` is DVWA's success response, and the session cookie is set with no `Secure` or `HttpOnly` flag, so anyone on the network could read and reuse it. This request is in `03-cleartext.pcap`. I did not take a Wireshark screenshot of this stream, so the evidence for this scenario is the terminal output above plus the capture file (see Limitations).

### 6.2 Telnet login

```bash
telnet 192.168.56.102      # login msfadmin / msfadmin, then: whoami, exit
```

![Telnet session in the terminal](../screenshots/15-telnet-session-terminal.png)

*Figure 15. Telnet session from Kali: the target's banner ("Login with msfadmin/msfadmin to get started"), login as `msfadmin`, `whoami` returns `msfadmin`, then `exit`.*

![Telnet in Wireshark](../screenshots/29-telnet-overview.png)

*Figure 29. `03-cleartext.pcap`. The TCP handshake from `192.168.56.101:48204` to `192.168.56.102:23` starts at 157.85 s. The Telnet option negotiation follows (Do/Will Terminal Type, Window Size, Echo ...). In packet 34 the server answers **"Won't Encryption Option, Don't Encryption Option"**: the client asked about encryption and the server declined, so the session stays in cleartext.*

![Follow TCP stream of the Telnet session](../screenshots/30-telnet-follow-stream.png)

*Figure 30. Follow TCP Stream (`tcp.stream eq 2`; 38 client packets, 39 server packets, 1,455 bytes). The banner, the username `msfadmin` and the password `msfadmin` are all readable. The username appears one character per line because Telnet sends each keystroke in its own packet and the server echoes it back; the password is not echoed and appears as a single run of client data.*

### 6.3 FTP login

FTP on the standard port refused connections, and Nmap explains why: **port 21 is closed and ProFTPD is listening on 2121** (Fig. 13 and Fig. 28). My first attempt on port 21 got `Connection refused`, which is a normal closed-port reply (SYN, then RST), and I then connected to the correct port.

```bash
ftp 192.168.56.102 2121     # msfadmin / msfadmin, then: ls, ls -la, bye
```

![FTP session in the terminal](../screenshots/14-ftp-session-terminal.png)

*Figure 14. FTP session from Kali (run from a root shell) against ProFTPD 1.3.1 on port 2121. Login as `msfadmin` succeeds (`230 User msfadmin logged in`), `ls` and `ls -la` list the home directory, then `bye`. (`whoami` is not an FTP command and returns "Invalid command".)*

![FTP capture overview](../screenshots/31-ftp-capture-overview.png)

*Figure 31. `04-ftp.pcap`. The handshake from `192.168.56.101:60762` to `192.168.56.102:2121` is packets 3 to 5. Wireshark labels it plain TCP because 2121 is not a standard FTP port, so the `ftp` display filter does not match and I used Follow TCP Stream. Packets 6 and 7 are the **target** connecting back to port 113 (ident) on Kali, which Kali rejects with a RST: the FTP server tried an ident lookup on the client.*

![Follow TCP stream of the FTP session](../screenshots/32-ftp-follow-stream.png)

*Figure 32. Follow TCP Stream (`tcp.stream eq 0`; 8 client packets, 12 server packets, 511 bytes). The whole control channel is readable: the `220` banner (ProFTPD 1.3.1), then `USER msfadmin`, `PASS msfadmin`, `230 User msfadmin logged in`, followed by `SYST`, `FEAT`, `EPSV` and `LIST`. Each `LIST` opens a separate passive data connection on port 6173 and port 49439; the directory listings travel there, also unencrypted.*

### 6.4 What an eavesdropper sees

| Protocol | Port | Credentials visible? | How to see it in Wireshark |
|---|---|---|---|
| Telnet | 23 | Yes (username and password, plus everything typed) | `telnet`, then Follow TCP Stream |
| FTP | 2121 here (21 normally) | Yes (`USER` and `PASS`) | Follow TCP Stream (or `ftp` on port 21) |
| HTTP | 80 | Yes (form fields and session cookie) | `http.request.method == "POST"`, then Follow HTTP Stream |

---

## 7. Timeline (UTC, with Kali local time EST for reference)

| UTC | EST (UTC-5) | Event | Source |
|---|---|---|---|
| 09:46:11 | 04:46:11 | Baseline capture started | Fig. 8 |
| 09:46:26 to 09:50:37 | 04:46:26 to 04:50:37 | Baseline packets recorded (83) | Fig. 33 |
| 09:53:40 | 04:53:40 | Scan capture started | Fig. 12 |
| 09:54:06 | 04:54:06 | First packet of `02-nmap-scan.pcap` | Fig. 33 |
| 09:54:27 | 04:54:27 | Nmap started | Nmap output |
| 09:54:28 | 04:54:28 | SYN sweep begins (packet 11, 22.001 s) | Fig. 18 |
| 09:54:34 | 04:54:34 | Service-detection HTTP probes (28 to 34 s) | Fig. 23, 25 |
| 09:54:40 | 04:54:40 | Scan ends (12.41 s) and capture stops | Fig. 13, 33 |
| 10:01:26 | 05:01:26 | First packet of `03-cleartext.pcap` | Fig. 33 |
| about 10:02 | about 05:02 | DVWA login via `curl` (302 and cookie) | terminal output |
| 10:04:04 | 05:04:04 | Telnet connection (packet 28, 157.85 s) | Fig. 29 |
| 11:57:25 | 06:57:25 | Last packet of `03-cleartext.pcap` | Fig. 33 |
| 11:59:18 | 06:59:18 | First packet of `04-ftp.pcap` (FTP on 2121) | Fig. 31, 33 |
| 12:00:07 | 07:00:07 | Last packet of `04-ftp.pcap` | Fig. 33 |

**Clock check.** The target's web server stamped its `404` reply at 09:53:33 GMT (Fig. 27), while Kali captured that same packet at about 09:54:40 UTC, so Metasploitable2's clock runs **about 67 seconds behind** Kali's. All times above come from Kali's capture timestamps.

---

## 8. Defensive Recommendations

| Finding | Risk | Recommendation |
|---|---|---|
| Telnet (23), rexec, rlogin, rsh (512 to 514) accept logins in cleartext | Credentials and commands readable by anyone on the path (Fig. 30) | Disable and remove them. Use SSH for remote access. |
| FTP sends `USER` and `PASS` in cleartext (Fig. 32) | Credential theft, and file listings and contents exposed | Replace with SFTP or FTPS. Disable anonymous and shared accounts. |
| HTTP login over port 80, session cookie without `Secure` or `HttpOnly` (6.1) | Credential and session hijacking on the network | Serve logins over HTTPS only, redirect HTTP to HTTPS, set `Secure`, `HttpOnly` and `SameSite` on cookies. |
| 22 open ports, including a backdoor shell on 1524 | Large attack surface | Default-deny host firewall; allow only required ports. Remove services that are not needed, and never expose a backdoor shell. |
| Any host on the segment can scan the target | Reconnaissance is free | Restrict who can reach services (ACLs, segmentation, management VLAN). Limit scan sources to authorised scanners. |
| Scan is loud and has clear signatures (Section 5.4) | Easily detected if anyone is looking | Alert on one source sending SYNs to many ports within seconds, on the `Nmap Scripting Engine` user-agent, and on the probe URLs. |
| Cleartext logins are visible to a network monitor | Credential exposure goes unnoticed | Alert on Telnet logins and FTP `PASS` commands on the wire, and treat any as a policy violation. |
| Old versions reported (OpenSSH 4.7, Apache 2.2.8, ProFTPD 1.3.1, MySQL 5.0.51a) | Known vulnerabilities | Patch or upgrade to supported versions. |
| Default credentials (`msfadmin`, DVWA `admin`) | Trivial account takeover | Change defaults, use unique credentials, add multi-factor authentication where possible. |

### 8.1 Detection ideas

These are illustrative starting points for an IDS such as Suricata. **I did not run them in this lab**, so treat them as untested sketches.

```
alert http any any -> $HOME_NET any (msg:"Nmap Scripting Engine user-agent"; http.user_agent; content:"Nmap Scripting Engine"; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"Possible SYN port scan"; flags:S; threshold:type threshold, track by_src, count 100, seconds 5; sid:1000002; rev:1;)
```

Display filters used in this project, useful for hunting in other captures:

| Goal | Filter |
|---|---|
| SYN probes | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| Open-port replies | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| Closed-port replies | `tcp.flags.reset == 1` |
| Nmap scripting traffic | `http.user_agent contains "Nmap"` |
| Cleartext logins | `telnet`, `ftp.request.command == "PASS"`, `http.request.method == "POST"` |

---

## 9. Limitations

- **Controlled lab, deliberately vulnerable target.** Real networks are noisier and rarely expose this many cleartext services. No defences (firewall, IDS) were on the path, so I observed how the traffic looks, not whether it would have been blocked or alerted. The recommendations and rule sketches are untested.
- **One scan type.** Only `nmap -sS -sV` at default timing. Other scan types, slower or stealthier timing, and evasion options would look different.
- **Baseline is small and synthetic.** 83 packets over about four minutes, generated by me, so it shows the contrast but not real-world "normal" volumes.
- **Cleartext tests used default credentials**, which are public. The DVWA login is documented from terminal output; I did not capture a Wireshark screenshot of that HTTP stream. The Telnet and FTP streams are fully shown.
- **FTP on a non-standard port.** Wireshark did not decode port 2121 as FTP automatically, so I used Follow TCP Stream; the `ftp` filter would not match without "Decode As".
- **Counts partly inferred.** The link between the extra 55 SYN and SYN/ACK packets and service detection is my reading of the numbers, supported by Figures 23 and 24 but not separately verified.
- **Conversations view is filtered.** The 20 conversations in Figure 24 are limited to the display filter (ports 80 and 8180), not the whole capture.
- **Clocks.** The target's clock is about 67 seconds behind Kali's, and Wireshark shows Kali local time (EST) while `date -u` shows UTC. I used Kali's capture timestamps throughout.
- **Truncated final packets.** `tshark` and `capinfos` warned that each capture ends mid-packet. I stopped `tcpdump` with Ctrl+Z (which suspends a process) instead of Ctrl+C (which ends it cleanly), so its last output buffer was never flushed to disk. Counts cover complete packets, so at most the very last packet of each file is affected, and the SHA-256 hashes describe the files exactly as saved.
- **`03-cleartext.pcap` spans almost two hours** because it was left running during troubleshooting; most of it is idle background traffic.
- **No encrypted comparison.** I did not capture HTTPS or SSH to show the contrast with cleartext.

---

## 10. Reproducing the Work

```bash
# On Kali (host-only network, tools: tcpdump, nmap, wireshark, tshark)
mkdir -p captures docs screenshots

# Scenario 1: baseline
date -u | tee -a docs/notes.txt
sudo tcpdump -i eth0 -w captures/01-baseline.pcap          # terminal A
ping -c 5 192.168.56.102                                    # terminal B
curl -s http://192.168.56.102/ > /dev/null
curl -s http://192.168.56.102/dvwa/ > /dev/null

# Scenario 2: Nmap
sudo tcpdump -i eth0 -w captures/02-nmap-scan.pcap          # terminal A
sudo nmap -sS -sV 192.168.56.102 -oN captures/nmap-sS-sV.txt  # terminal B

# Scenario 3: cleartext
sudo tcpdump -i eth0 -w captures/03-cleartext.pcap          # terminal A
curl -s -i -d "username=admin&password=password&Login=Login" http://192.168.56.102/dvwa/login.php
telnet 192.168.56.102                                       # msfadmin / msfadmin

# FTP (ProFTPD listens on 2121 on this VM)
sudo tcpdump -i eth0 -w captures/04-ftp.pcap
ftp 192.168.56.102 2121                                     # msfadmin / msfadmin

# Integrity and counts
sha256sum captures/*.pcap | tee docs/capture-hashes.txt
tshark -r captures/02-nmap-scan.pcap -Y "tcp.flags.syn==1 && tcp.flags.ack==0" | wc -l
tshark -r captures/02-nmap-scan.pcap -Y "tcp.flags.syn==1 && tcp.flags.ack==1" | wc -l
tshark -r captures/02-nmap-scan.pcap -Y "tcp.flags.reset==1" | wc -l
tshark -r captures/02-nmap-scan.pcap -Y "tcp.flags.syn==1 && tcp.flags.ack==0" -T fields -e tcp.dstport | sort -un | wc -l
for f in captures/*.pcap; do echo "== $f"; capinfos -c -u -a -e "$f"; done
```

---

## Appendix: Screenshot Index

| # | File | Shows |
|---|---|---|
| 01 | `01-repo-init.png` | Repo folders created, `git init` |
| 02 | `02-vbox-hostonly-network.png` | VirtualBox host-only network and DHCP |
| 03 | `03-metasploitable-adapter.png` | Metasploitable2 network adapter |
| 04 | `04-kali-adapter.png` | Kali network adapter |
| 05 | `05-ip-addresses.png` | IPs of both VMs |
| 06 | `06-ping-connectivity.png` | Ping both ways |
| 07 | `07-isolation-check.png` | Target cannot reach the internet |
| 08 | `08-baseline-tcpdump-start.png` | Baseline capture started |
| 09 | `09-baseline-curl.png` | Baseline HTTP requests |
| 10 | `10-baseline-ping-from-target.png` | Ping from the target |
| 11 | `11-baseline-capture-saved.png` | Baseline file saved |
| 12 | `12-nmap-tcpdump-start.png` | Scan capture started |
| 13 | `13-nmap-scan-output.png` | Nmap results |
| 14 | `14-ftp-session-terminal.png` | FTP session |
| 15 | `15-telnet-session-terminal.png` | Telnet session |
| 16 | `16-captures-listing.png` | Capture files listing |
| 17 | `17-capture-sha256.png` | SHA-256 of captures |
| 18 | `18-nmap-capture-overview.png` | Scan capture, unfiltered |
| 19 | `19-filter-target-ip.png` | Filter on the target IP |
| 20 | `20-syn-probes.png` | SYN probes |
| 21 | `21-syn-ack-open-ports.png` | SYN/ACK from open ports |
| 22 | `22-rst-closed-ports.png` | RST packets |
| 23 | `23-http-ports-80-8180.png` | Service detection on web ports |
| 24 | `24-tcp-conversations.png` | TCP conversations (filtered) |
| 25 | `25-nmap-http-probes.png` | Nmap HTTP probe requests |
| 26 | `26-nmap-post-sdk.png` | `POST /sdk` probes |
| 27 | `27-nmap-nse-follow-http.png` | Follow HTTP stream of a probe |
| 28 | `28-port21-rst.png` | RST from port 21 |
| 29 | `29-telnet-overview.png` | Telnet in Wireshark |
| 30 | `30-telnet-follow-stream.png` | Telnet Follow TCP Stream |
| 31 | `31-ftp-capture-overview.png` | FTP capture |
| 32 | `32-ftp-follow-stream.png` | FTP Follow TCP Stream |
| 33 | `33-tshark-counts-capinfos.png` | tshark and capinfos results |
