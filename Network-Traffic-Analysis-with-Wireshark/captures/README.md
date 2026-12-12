# Captures

Packet captures from the isolated lab (Kali `192.168.56.101` and Metasploitable2 `192.168.56.102`). Open them in Wireshark or read them with `tshark` / `capinfos`.

| File | Scenario | Packets | Duration | SHA-256 |
|---|---|---|---|---|
| `01-baseline.pcap` | Baseline (ping, HTTP) | 83 | 251.05 s | `713016f124674ee640cfb30f8e6e2fa92a395d72f658ee58c2ea276b0814b125` |
| `02-nmap-scan.pcap` | Nmap `-sS -sV` | 2,561 | 34.09 s | `d6f6bbd347b61b0a392979520349c892f9935571e0cdb82f0eeeff83ae276175` |
| `03-cleartext.pcap` | HTTP login, refused FTP on 21, Telnet login | 440 | 6,959.31 s | `49f47fc090e110be3e5d2ee78fb12e9170ed4aea5435eb5b0e80a2160d94679d` |
| `04-ftp.pcap` | FTP login on port 2121 | 66 | 48.80 s | `c70ad173e80df058f9eba42eaf5d288050b18e555955b26865bd3e634ed43db9` |

`nmap-sS-sV.txt` is the Nmap output for the scan in `02-nmap-scan.pcap`.

Verify integrity from the repository root with:

```bash
sha256sum -c docs/capture-hashes.txt
```

These files contain only lab traffic and Metasploitable2's public default credentials. Do not add captures from any real network.
