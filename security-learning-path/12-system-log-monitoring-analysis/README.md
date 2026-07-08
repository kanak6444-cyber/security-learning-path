# 12 - System Log Monitoring and Analysis

## Objective
Locate, read, and analyze system logs to spot anomalies and security-relevant events.

## Key Log Locations (Linux)
| Log | Contents |
|---|---|
| /var/log/auth.log (Debian) or /var/log/secure (RHEL) | Login/auth events, sudo use |
| /var/log/syslog | General system messages |
| /var/log/kern.log | Kernel messages |
| journalctl | systemd unified log |

## Common Commands
```bash
sudo tail -f /var/log/auth.log                       # live tail
grep "Failed password" /var/log/auth.log              # failed SSH logins
grep "sudo:" /var/log/auth.log                         # sudo usage
journalctl -u ssh --since "1 hour ago"
journalctl -p err -b                                    # errors since last boot
last -a                                                  # login history
lastb                                                    # failed login attempts (needs btmp)
```

## Script: auth_log_analyzer.py
Summarizes failed login attempts by source IP from an auth log file.
```python
#!/usr/bin/env python3
"""auth_log_analyzer.py - summarize failed SSH login attempts by IP."""
import re
import sys
from collections import Counter

PATTERN = re.compile(r"Failed password.*from (\d+\.\d+\.\d+\.\d+)")

def analyze(path):
    counts = Counter()
    with open(path, "r", errors="ignore") as f:
        for line in f:
            match = PATTERN.search(line)
            if match:
                counts[match.group(1)] += 1

    if not counts:
        print("No failed login attempts found.")
        return

    print("Failed login attempts by source IP:")
    for ip, count in counts.most_common(20):
        flag = "  <-- possible brute force" if count > 10 else ""
        print(f"  {ip}: {count}{flag}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python3 auth_log_analyzer.py /var/log/auth.log")
        sys.exit(1)
    analyze(sys.argv[1])
```

## What to Watch For
- Repeated failed logins from one IP (brute force).
- Successful login immediately after many failures.
- Sudo usage by unexpected accounts.
- Log gaps (possible tampering — check `journalctl --verify`).

## Checklist
- [ ] Located and tailed the auth log on a lab VM
- [ ] Ran auth_log_analyzer.py against a sample log
- [ ] Used journalctl filters (`-u`, `-p`, `--since`)
