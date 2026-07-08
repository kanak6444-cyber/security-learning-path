# 04 - Network Configuration and Diagnostics

## Objective
Configure interfaces and diagnose connectivity issues at each layer of the stack.

## Interface Configuration
```bash
ip addr show                          # view interfaces/IPs
sudo ip addr add 192.168.56.20/24 dev eth1
sudo ip link set eth1 up
sudo ip route add default via 192.168.56.1
cat /etc/resolv.conf                  # DNS servers
```

## Diagnostic Commands
```bash
ping -c 4 8.8.8.8            # basic reachability
traceroute 8.8.8.8            # path/hop analysis
mtr 8.8.8.8                   # combined ping+traceroute, live
ss -tulnp                     # listening ports & owning process
dig example.com                # DNS lookup
dig -x 8.8.8.8                 # reverse DNS
arp -a                         # ARP cache
netstat -rn                    # routing table (legacy, still common)
```

## Script: net_diagnostics.sh
```bash
#!/bin/bash
# net_diagnostics.sh - quick connectivity + config report
TARGET=${1:-8.8.8.8}
echo "== Interfaces =="; ip -brief addr
echo "== Routing Table =="; ip route
echo "== DNS =="; cat /etc/resolv.conf
echo "== Ping $TARGET =="; ping -c 3 "$TARGET"
echo "== Traceroute $TARGET =="; traceroute -m 15 "$TARGET" 2>/dev/null || echo "traceroute not installed"
echo "== Listening Sockets =="; ss -tulnp
```
Usage:
```bash
chmod +x net_diagnostics.sh
./net_diagnostics.sh 192.168.56.10
```

## Common Issues & Checks
| Symptom | Check |
|---|---|
| No internet | `ip route`, gateway reachable? |
| DNS fails but IP works | `/etc/resolv.conf`, try `dig` |
| Port unreachable | `ss -tulnp` on target, firewall rules |
| Intermittent loss | `mtr` for hop-by-hop packet loss |

## Checklist
- [ ] Can manually configure an interface and static route
- [ ] Comfortable with ping/traceroute/dig/ss for diagnosis
- [ ] Ran net_diagnostics.sh against a lab target
