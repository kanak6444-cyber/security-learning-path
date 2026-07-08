# 06 - Network Scanning and Enumeration

## Objective
Discover live hosts, open ports, and running services on networks you are authorized to test.

## Nmap Basics
```bash
nmap -sn 192.168.56.0/24              # host discovery (ping scan), no port scan
nmap -sS -p- 192.168.56.10             # SYN scan, all 65535 ports
nmap -sV 192.168.56.10                 # service/version detection
nmap -O 192.168.56.10                  # OS detection
nmap -sC -sV 192.168.56.10             # default scripts + version detection
nmap -A 192.168.56.10                  # aggressive: OS, version, scripts, traceroute
nmap -oA scan_results 192.168.56.10    # save output in all formats
```

## Enumeration by Service
```bash
# SMB
smbclient -L //192.168.56.10 -N
enum4linux -a 192.168.56.10

# DNS
dig axfr example.com @ns1.example.com   # zone transfer attempt (own domain only)

# Web
whatweb http://192.168.56.10
nikto -h http://192.168.56.10
```

## Script: quick_scan.sh
```bash
#!/bin/bash
# quick_scan.sh - authorized-target discovery + service scan
TARGET=$1
if [ -z "$TARGET" ]; then
  echo "Usage: $0 <target-ip-or-subnet>"
  exit 1
fi

echo "[*] Host discovery..."
nmap -sn "$TARGET" -oG - | awk '/Up$/{print $2}'

echo "[*] Full port + service scan on $TARGET..."
nmap -sS -sV -p- --min-rate 1000 -oN "scan_$(date +%Y%m%d_%H%M%S).txt" "$TARGET"
```

## Legal Reminder
Scanning networks or hosts without explicit authorization is illegal in most jurisdictions (e.g. under the U.S. Computer Fraud and Abuse Act). Only run these tools against your own lab or systems covered by a signed authorization/scope document.

## Checklist
- [ ] Performed host discovery on a lab subnet
- [ ] Ran a full port + version scan against a lab VM
- [ ] Documented findings in a scan report file
