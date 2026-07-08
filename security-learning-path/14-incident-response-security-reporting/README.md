# 14 - Incident Response and Security Reporting

## Objective
Follow a structured process to detect, contain, and report a security incident.

## Incident Response Lifecycle (NIST-based)
1. **Preparation** — tooling, playbooks, contacts ready before an incident happens.
2. **Detection & Analysis** — confirm it's a real incident, scope the impact.
3. **Containment** — short-term (isolate host) and long-term (patch, rotate creds).
4. **Eradication** — remove the root cause (malware, backdoor, bad config).
5. **Recovery** — restore systems, monitor closely for recurrence.
6. **Lessons Learned** — post-incident review, update playbooks.

## Immediate Containment Commands (example: isolate a compromised host)
```bash
sudo ufw deny out to any                    # block outbound traffic
sudo ip link set eth0 down                   # take interface offline (last resort)
sudo iptables -A INPUT -j DROP               # if full isolation while preserving state is needed
```
Prefer network-level isolation (switch port / firewall) over destructive local changes when possible, to preserve evidence.

## Evidence Preservation
```bash
sudo dd if=/dev/sda of=/mnt/evidence/disk.img bs=4M status=progress   # disk image (to external/isolated storage)
ps auxww > running_processes.txt
ss -tulnp > network_connections.txt
sha256sum disk.img > disk.img.sha256          # hash the evidence immediately
```
Always hash evidence immediately after capture and preserve chain of custody (who accessed what, when).

## Incident Report Template
```markdown
# Incident Report: <short title>

## Summary
Brief description of what happened.

## Timeline
| Time (UTC) | Event |
|---|---|
| | Initial detection |
| | Containment actions taken |
| | Eradication/recovery |

## Scope & Impact
Systems, data, and users affected.

## Root Cause
What allowed the incident to occur.

## Actions Taken
Step-by-step response actions.

## Recommendations
Preventive measures to avoid recurrence.

## Appendix
Logs, hashes, screenshots, IOCs.
```

## Checklist
- [ ] Know the 6 IR lifecycle phases
- [ ] Practiced isolating a lab VM without destroying evidence
- [ ] Filled out the incident report template for a simulated scenario
