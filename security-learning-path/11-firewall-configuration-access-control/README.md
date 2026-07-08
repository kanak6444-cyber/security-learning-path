# 11 - Firewall Configuration and Access Control

## Objective
Configure host and network firewalls to enforce least-privilege access.

## UFW (Uncomplicated Firewall) — beginner friendly
```bash
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp                  # SSH
sudo ufw allow from 192.168.56.0/24 to any port 3389   # RDP, LAN only
sudo ufw deny 23                        # explicitly block telnet
sudo ufw enable
sudo ufw delete allow 22/tcp            # remove a rule
```

## iptables (lower level, more control)
```bash
sudo iptables -L -v -n                          # list current rules
sudo iptables -P INPUT DROP                     # default deny inbound
sudo iptables -A INPUT -i lo -j ACCEPT           # allow loopback
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -s 192.168.56.0/24 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables-save > /etc/iptables/rules.v4      # persist rules (Debian/Kali)
```

## Script: firewall_baseline.sh
Applies a minimal deny-by-default baseline with SSH allowed from a management subnet.
```bash
#!/bin/bash
# firewall_baseline.sh - deny-by-default baseline via ufw
MGMT_SUBNET="192.168.56.0/24"

sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from "$MGMT_SUBNET" to any port 22 proto tcp
sudo ufw logging on
sudo ufw --force enable
sudo ufw status verbose
```

## Access Control Concepts
- **Least privilege**: only open the ports/services actually needed.
- **Network segmentation**: separate management, user, and server traffic into different subnets/VLANs.
- **Default deny**: block everything, then explicitly allow what's required.

## Checklist
- [ ] Configured UFW with a default-deny inbound policy
- [ ] Wrote and tested an equivalent iptables ruleset
- [ ] Restricted an admin service (SSH/RDP) to a management subnet only
