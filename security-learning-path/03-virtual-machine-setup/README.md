# 03 - Virtual Machine Setup and Management

## Objective
Manage multiple lab VMs efficiently and reproducibly, including automated provisioning.

## Manual VirtualBox CLI Management
```bash
VBoxManage list vms                              # list all VMs
VBoxManage startvm "Kali" --type headless         # start without GUI
VBoxManage controlvm "Kali" poweroff              # force stop
VBoxManage snapshot "Kali" take "before-test-1"
VBoxManage snapshot "Kali" restore "clean-install" # roll back
```

## Networking Modes (know these before connecting VMs)
| Mode | Use case |
|---|---|
| NAT | VM can reach internet, isolated from LAN |
| Host-only | VM can talk to host + other host-only VMs, no internet |
| Internal Network | VMs talk to each other only, fully isolated |
| Bridged | VM appears as its own device on the LAN — avoid for testing VMs |

## Automated Provisioning with Vagrant
`Vagrantfile` example for a reproducible lab target:
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "lab-target"
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "2048"
    vb.cpus = 2
  end
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y openssh-server apache2
  SHELL
end
```
```bash
vagrant up          # provision and boot
vagrant ssh          # connect
vagrant snapshot save clean
vagrant snapshot restore clean
vagrant destroy -f   # tear down completely
```

## Best Practices
- Keep attacker and target VMs on the same isolated internal/host-only network.
- Snapshot before every test session; restore after.
- Never expose lab VMs to the public internet.

## Checklist
- [ ] Can start/stop/snapshot VMs from the CLI
- [ ] Understand the difference between NAT, host-only, internal, and bridged networking
- [ ] Have a reproducible Vagrant-based target environment
