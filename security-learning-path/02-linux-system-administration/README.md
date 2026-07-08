# 02 - Linux System Administration Basics

## Objective
Build the Linux fluency needed for every later module: users, permissions, processes, services, and package management.

## User & Group Management
```bash
sudo useradd -m -s /bin/bash analyst        # create user with home dir
sudo passwd analyst                          # set password
sudo usermod -aG sudo analyst                # add to sudo group
sudo groupadd secteam
sudo deluser analyst secteam                 # remove from group
```

## File Permissions
```bash
ls -l file.txt              # view permissions
chmod 640 file.txt          # rw-r-----
chmod u+x script.sh         # add execute for owner
chown analyst:secteam file.txt
```
Permission digits: read=4, write=2, execute=1 (sum per owner/group/other).

## Process & Service Management
```bash
ps aux | grep sshd          # find a process
top                          # live process viewer
kill -15 <PID>               # graceful stop
systemctl status ssh
systemctl restart ssh
systemctl enable ssh         # start on boot
```

## Package Management (Debian/Kali)
```bash
sudo apt update
sudo apt install <package>
sudo apt remove <package>
apt list --installed | grep <package>
```

## Disk & Filesystem
```bash
df -h                # disk usage per mount
du -sh /var/log       # size of a directory
mount | column -t     # mounted filesystems
```

## Script: system_snapshot.sh
Captures a quick baseline of a system's state (users, listening ports, running services).
```bash
#!/bin/bash
# system_snapshot.sh - baseline snapshot for later comparison
OUT="snapshot_$(date +%Y%m%d_%H%M%S).txt"
{
  echo "== Users =="; cut -d: -f1 /etc/passwd
  echo "== Sudoers =="; getent group sudo
  echo "== Listening Ports =="; ss -tulnp
  echo "== Running Services =="; systemctl list-units --type=service --state=running
} > "$OUT"
echo "Snapshot saved to $OUT"
```

## Checklist
- [ ] Comfortable creating/managing users and groups
- [ ] Can read and modify permissions with chmod/chown
- [ ] Can start/stop/enable services with systemctl
