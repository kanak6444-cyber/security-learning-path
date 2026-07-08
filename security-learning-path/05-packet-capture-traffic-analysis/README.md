# 05 - Packet Capture and Traffic Analysis

## Objective
Capture and analyze network traffic on systems/networks you own or are authorized to monitor.

## Capturing with tcpdump
```bash
sudo tcpdump -i eth0                             # live capture, all traffic
sudo tcpdump -i eth0 -w capture.pcap             # save to file
sudo tcpdump -i eth0 host 192.168.56.10          # filter by host
sudo tcpdump -i eth0 port 80                     # filter by port
sudo tcpdump -i eth0 -c 100 -n tcp               # first 100 TCP packets, no DNS resolve
sudo tcpdump -r capture.pcap -n                  # read a saved capture
```

## Capturing with Wireshark (GUI)
1. Select the interface, click the shark-fin to start.
2. Use display filters, e.g.:
   - `http` — HTTP traffic only
   - `ip.addr == 192.168.56.10` — traffic to/from a host
   - `tcp.port == 443` — TLS traffic
   - `dns` — DNS queries/responses
3. `Follow > TCP Stream` to reconstruct a conversation.
4. `Statistics > Conversations` for a traffic summary.

## Script: pcap_summary.py
Basic pcap summarizer using `scapy` (install with `pip install scapy`).
```python
#!/usr/bin/env python3
"""pcap_summary.py - summarize protocols and top talkers in a pcap file."""
import sys
from collections import Counter
from scapy.all import rdpcap, IP, TCP, UDP

def summarize(path):
    packets = rdpcap(path)
    protocols = Counter()
    talkers = Counter()

    for pkt in packets:
        if IP in pkt:
            talkers[pkt[IP].src] += 1
            if TCP in pkt:
                protocols["TCP"] += 1
            elif UDP in pkt:
                protocols["UDP"] += 1
            else:
                protocols["Other IP"] += 1

    print(f"Total packets: {len(packets)}")
    print("\nProtocol breakdown:")
    for proto, count in protocols.most_common():
        print(f"  {proto}: {count}")

    print("\nTop talkers (by source IP):")
    for ip, count in talkers.most_common(10):
        print(f"  {ip}: {count} packets")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python3 pcap_summary.py <file.pcap>")
        sys.exit(1)
    summarize(sys.argv[1])
```

## Checklist
- [ ] Captured live traffic with tcpdump and saved to a pcap
- [ ] Used Wireshark display filters and Follow TCP Stream
- [ ] Ran pcap_summary.py against a saved capture
