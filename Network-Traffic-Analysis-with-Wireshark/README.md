# Network Traffic Analysis with Wireshark: Attack Simulation in an Isolated Lab

Controlled attack and traffic tests between two VirtualBox VMs, captured with `tcpdump` and analysed in Wireshark. The goal is to learn what reconnaissance and cleartext protocols look like on the wire, and to turn what I see into defensive recommendations.

> **Scope and safety:** everything ran on my own isolated host-only network with a deliberately vulnerable target (Metasploitable2). No real systems were involved and nothing was exploited. All credentials shown are public defaults. Never expose Metasploitable2 to an untrusted network.

## Result at a glance

| Scenario | What I did | What the packets showed |
|---|---|---|
| **Baseline** | Ping and HTTP requests between the VMs | 83 packets over about four minutes of ordinary traffic |
| **Nmap SYN and service scan** | `nmap -sS -sV` from Kali against the target | **1,000 ports probed**, 22 open, 978 closed. SYN probes from one fixed source port, `Win=1024`, half-open resets, then service-detection connections and the `Nmap Scripting Engine` user-agent |
| **Cleartext protocols** | Telnet, FTP and HTTP logins with default credentials | Telnet and FTP usernames and passwords readable with Follow TCP Stream. HTTP login and session cookie sent unencrypted |

Full write-up with all 33 screenshots: **[docs/packet-analysis.md](docs/packet-analysis.md)**

## Lab topology

```
        VirtualBox host-only network 192.168.56.0/24 (no internet)

   Kali Linux (attacker + capture)          Metasploitable2 (target)
   192.168.56.101  ───────────────────────  192.168.56.102
   tcpdump / Nmap / Wireshark               Telnet, FTP (2121), HTTP, ...
```

- Both VMs have only a host-only adapter. Metasploitable2's attempt to ping `8.8.8.8` fails, confirming isolation.
- Snapshots were taken before testing (`pre-network-test`).

## Captures

| File | Scenario | Packets | Duration |
|---|---|---|---|
| `01-baseline.pcap` | Baseline | 83 | 251 s |
| `02-nmap-scan.pcap` | Nmap `-sS -sV` | 2,561 | 34 s |
| `03-cleartext.pcap` | HTTP login, refused FTP on port 21, Telnet login | 440 | about 1 h 56 min (left running) |
| `04-ftp.pcap` | FTP login on port 2121 | 66 | 49 s |

SHA-256 hashes are in [`captures/README.md`](captures/README.md).

## Key findings

- **Scan signature:** 1,055 SYN packets from `192.168.56.101` covering 1,000 distinct ports, all with the same source port (38993), 58 bytes, `Win=1024`, `MSS=1460`. Open ports replied SYN/ACK and Kali then reset them (half-open); closed ports replied RST.
- **Scan tooling leaves its name:** service detection sent HTTP probes such as `/nmaplowercheck...`, `/nice ports,/Trinity.txt.bak`, `POST /sdk` and `/HNAP1`, with the user-agent `Nmap Scripting Engine`.
- **Large attack surface:** 22 open ports, including Telnet, rexec/rlogin/rsh, FTP, HTTP and a backdoor shell on 1524 (observed only, never connected to).
- **Cleartext credentials:** Telnet and FTP logins were fully readable in the captures. The server even declined Telnet encryption negotiation.
- **FTP lesson:** FTP was not on port 21 (closed, RST) but on 2121, found from the Nmap results.

## Defensive recommendations (summary)

1. Disable Telnet, rsh/rlogin/rexec and plain FTP. Use SSH and SFTP.
2. Serve logins over HTTPS only and set `Secure`, `HttpOnly` and `SameSite` on session cookies.
3. Default-deny firewall; expose only required ports, and restrict scan sources.
4. Alert on many-port SYN bursts, the `Nmap Scripting Engine` user-agent and cleartext logins.
5. Patch old services and change default credentials.

Details and untested IDS rule sketches are in the [write-up](docs/packet-analysis.md#8-defensive-recommendations).

## Repository structure

```
network-traffic-analysis-wireshark/
├── README.md
├── docs/
│   ├── packet-analysis.md      # full analysis, timeline, recommendations, limitations
│   ├── resume-bullets.md
│   ├── capture-hashes.txt      # SHA-256 of each capture
│   └── notes.txt               # capture start times (UTC)
├── captures/                   # .pcap files, Nmap output, hashes
└── screenshots/                # 33 numbered screenshots used in the write-up
```

## Tools

Kali Linux · Metasploitable2 · VirtualBox · Nmap 7.99 · tcpdump · Wireshark · tshark · capinfos

## Reproducing

The commands for each scenario and for the packet counts are in [Section 10 of the analysis](docs/packet-analysis.md#10-reproducing-the-work).

## Limitations

Controlled lab with no firewall or IDS on the path, a single scan type, default credentials, a small synthetic baseline, and no encrypted-traffic comparison. The full list is in [Section 9](docs/packet-analysis.md#9-limitations).

## Notes on the published files

- Captures contain only lab traffic between the two VMs plus background multicast noise from the VirtualBox host adapter. Do not commit captures from any real network.
- The screenshots show private lab IPs and Metasploitable2's public default credentials only
