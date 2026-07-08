# 15 - Security Audit and Best Practices

## Objective
Conduct a structured security audit and apply hardening best practices across a system.

## Audit Areas
1. **Access control** — who has access to what, and why
2. **Patch management** — are systems up to date
3. **Configuration** — services, ports, defaults
4. **Logging & monitoring** — is anything being watched
5. **Backup & recovery** — tested restore process exists

## Quick System Hardening Checklist (Linux)
```bash
sudo apt update && sudo apt full-upgrade -y        # patch everything
sudo apt autoremove --purge -y                      # remove unused packages

# Disable root SSH login
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart ssh

# Disable unused services
systemctl list-unit-files --state=enabled
sudo systemctl disable <unused-service>

# Enforce firewall default-deny (see module 11)
sudo ufw default deny incoming && sudo ufw enable
```

## Script: security_audit.sh
Runs a lightweight local audit and writes a summary report.
```bash
#!/bin/bash
# security_audit.sh - lightweight local security audit
REPORT="audit_$(date +%Y%m%d_%H%M%S).txt"

{
  echo "Security Audit Report - $(date)"
  echo "========================================"

  echo -e "\n[Users with UID 0 (root-equivalent)]"
  awk -F: '$3 == 0 {print $1}' /etc/passwd

  echo -e "\n[Accounts with empty passwords]"
  sudo awk -F: '($2 == "") {print $1}' /etc/shadow 2>/dev/null

  echo -e "\n[Listening services]"
  ss -tulnp

  echo -e "\n[SSH root login setting]"
  grep -i "^PermitRootLogin" /etc/ssh/sshd_config

  echo -e "\n[Pending updates]"
  apt list --upgradable 2>/dev/null | tail -n +2

  echo -e "\n[Firewall status]"
  sudo ufw status verbose 2>/dev/null || sudo iptables -L -n

} > "$REPORT"

echo "[*] Audit report saved to $REPORT"
```

## CIS Benchmarks
For a thorough, industry-standard checklist, reference the CIS Benchmarks for your specific OS/distro (free to download from cisecurity.org) and consider automated compliance tools like `lynis`:
```bash
sudo apt install lynis -y
sudo lynis audit system
```

## Final Checklist
- [ ] Ran security_audit.sh and reviewed findings
- [ ] Applied hardening steps (disable root SSH login, firewall default-deny)
- [ ] Ran `lynis audit system` and addressed high-priority warnings
- [ ] Documented findings in a report using the module 14 template
