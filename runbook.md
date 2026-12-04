TECHNICAL PORTFOLIO  /  PROJECT 03

# Phase 2 all-in-one runbook

Enterprise Windows Desktop Support & Help Desk Operations

Ariz Nadeem  |  December 4, 2026

Rebuild from the existing physical lab through the Phase 1 baseline and the completed Phase 2 onboarding ticket. Part I preserves the prior deployment runbook for full reproducibility; Part II records the Phase 2 commands, GUI clicks, failure diagnosis and final validation. Do not rerun creation steps on the live lab.

### Scope and safety gates

- For a full rebuild, begin with the existing physical LAN, no new physical VLANs, no router or switch changes, and an empty Proxmox guest inventory. On the existing working lab skip Part I. The seven project devices are the T480, Fedora, Ubuntu, Debian, Proxmox, SG220 and Airlink.

- Use Administrator PowerShell inside Windows guests, root on pve1, and sudo on Fedora/Ubuntu where indicated. Do not paste Linux commands into Windows.

- Keep Fedora awake and online whenever VM 301 runs. Avoid modifying Ubuntu Project 2 applications or existing disabled ubuntu-nfs storage.

- VM creation, AD object creation and share creation are one-time steps. Inspect before rerunning. Use secure interactive passwords; no credentials embedded here.

- All evaluation licenses are temporary. Do not treat snapshots or same-disk copies as independent backups.

### Runbook index

| Step | Workstream |
| --- | --- |
| 1 | Baseline checks on all devices |
| 2 | Create isolated vmbr3 |
| 3 | Fedora NFS and installation media |
| 4 | Create VMs and repair KVM |
| 5 | Install and promote Windows Server |
| 6 | Install and configure Windows 11 |
| 7 | Controlled Internet, activation and persistence |
| 8 | noVNC clipboard troubleshooting |
| 9 | Corporate AD, security groups and shares |
| 10 | Group Policy drive maps |
| 11 | Recovery files and final validation |
| 12 | Cold snapshots and Phase 2 handoff |
| 13–18 | Part II: Phase 2 onboarding, domain join, drive map repair and closure |

## Part I | Reproduce the Phase 1 baseline

Historical setup retained for the requested all-in-one replay. If your P3-Baseline snapshots and current VMs already exist, skip directly to Part II. The original GPO targeting defect is deliberately identified in Part II; use the resolved object picker on a fresh build rather than intentionally reproducing the fault.

## 1 | Baseline checks on all devices

Read-only. Record the starting state before creating any guest. Source: CLEAN export lines 42–825; FULL export includes the Ubuntu and Cisco terminal attachments.

### ThinkPad T480 — PowerShell

```text
ipconfig
```

```text
$devices = [ordered]@{
    Airlink = "192.168.10.1"
    Cisco   = "192.168.10.2"
    Fedora  = "192.168.10.10"
    Ubuntu  = "192.168.10.11"
    Debian  = "192.168.10.12"
    Proxmox = "192.168.10.13"
    Internet = "1.1.1.1"
}

foreach ($device in $devices.GetEnumerator()) {
    [PSCustomObject]@{
        Device = $device.Key
        IP = $device.Value
        Reachable = Test-Connection -ComputerName $device.Value -Count 2 -Quiet
    }
}
```

```text
Resolve-DnsName google.com

Test-NetConnection 192.168.10.13 -Port 8006
```

Expected: all listed devices reachable, external DNS successful, TCP 8006 True. Ethernet 2 is 192.168.10.50/24, gateway 192.168.10.1.

### Fedora and Debian — local terminals

```text
echo "===== HOSTNAME ====="
hostname

echo "===== IP ADDRESSES ====="
ip -br addr

echo "===== ROUTING ====="
ip route

echo "===== INTERNET ROUTE ====="
ip route get 1.1.1.1

echo "===== CONNECTIVITY ====="
for ip in 192.168.10.1 192.168.10.2 192.168.10.11 192.168.10.13 1.1.1.1; do
    ping -c 2 -W 2 "$ip"
done

echo "===== DNS ====="
getent ahostsv4 google.com

echo "===== MEMORY ====="
free -h

echo "===== STORAGE ====="
df -h /

echo "===== FAILED SERVICES ====="
systemctl --failed --no-pager
```

Fedora enp1s0 = .10, Debian ens33 = .12; both /24 via .1. Fedora had 463 GiB free, Debian 639 GiB. Debian openipmi.service was already failed; leave unchanged.

### Ubuntu (dell-server) — read-only checks

```text
echo "===== NETWORK ====="
ip -br addr
ip route

echo "===== MEMORY ====="
free -h

echo "===== STORAGE ====="
df -h /

echo "===== FAILED SERVICES ====="
systemctl --failed --no-pager

echo "===== LISTENING SERVICES ====="
sudo ss -lntup

echo "===== DOCKER CONTAINERS ====="
sudo docker ps -a

echo "===== SYSTEM UPTIME ====="
uptime

echo "===== TAILSCALE ====="
tailscale status
```

Expected: br-lan 192.168.10.11/24; Project 2 listeners present. Docker not installed, OpenIPMI and keyboard-backlight unit failures pre-existing. Do not repair unrelated warnings as part of this project.

### Proxmox (pve1) — root terminal

```text
echo "===== NETWORK ====="
ip -br addr
ip route

echo "===== NETWORK CONFIGURATION ====="
cat /etc/network/interfaces

echo "===== CPU ====="
lscpu

echo "===== MEMORY ====="
free -h

echo "===== STORAGE ====="
df -h
pvesm status

echo "===== EXISTING VIRTUAL MACHINES ====="
qm list

echo "===== EXISTING CONTAINERS ====="
pct list

echo "===== EXISTING INSTALLATION MEDIA ====="
pvesm list local --content iso

echo "===== FAILED SERVICES ====="
systemctl --failed --no-pager

echo "===== PROXMOX STATUS ====="
pveversion
```

Baseline: vmbr0 on nic0, 192.168.10.13/24, default route .1, Proxmox VE 9.2.32; Ryzen 5 3500U 4 cores/8 threads, 13 GiB usable RAM, 11 GiB available, 30 GiB root and ~78 GiB thin pool. No existing VMs/LXCs/ISOs; ubuntu-nfs disabled.

### Cisco SG220 — SSH/console

```text
ssh cisco-sw1
```

```text
show running-config
show interfaces status GigabitEthernet 1-50
show interfaces status Port-Channel 1-8
show mac address-table
show vlan
```

The bare show interfaces status was incomplete; the interface type and range worked. Gi1–6 connected in VLAN 1; Gi7–11 existing department access ports; Gi3 tagged 10–60. The supplied switch log includes the earlier SIDE-LABS VLAN 200 and Gi20–24 assignment; do not recreate or change them. Redact credential material when sharing output.

### Airlink — browser

- Open http://192.168.10.1 from T480 and authenticate with existing credentials.

- Inspect Internet Connection/WAN status, then LAN and DHCP configuration/clients, DNS and gateway. Do not save or reset settings.

- Confirm the physical subnet remains 192.168.10.0/24.

### Ubuntu application health checks

```text
curl -fsS http://127.0.0.1:9090/-/healthy
curl -fsS http://127.0.0.1:3000/api/health
curl -fsS http://127.0.0.1:9093/-/healthy
sudo apache2ctl configtest
sudo mariadb-admin ping
```

Observed: Prometheus Healthy, Grafana database ok, Alertmanager OK, Apache Syntax OK (nonfatal ServerName warning), mysqld is alive. Open the existing GLPI interface and verify tickets if available; direct GLPI login evidence was not supplied. Save these outputs for later regression checks.

## 2 | Create the isolated virtual bridge

- From T480 open https://192.168.10.13:8006 and sign in.

- Select pve1 > System > Network > Create > Linux Bridge.

- Name vmbr3; leave IPv4/CIDR, IPv6/CIDR, both gateways and bridge ports blank. Autostart checked, VLAN aware unchecked. Comment: Project 3 Windows Support Lab.

- Click Create; confirm only vmbr3 is pending; click Apply Configuration. Do not change vmbr0 or nic0.

```text
ip -br addr
bridge link
cat /etc/network/interfaces
```

Expected: vmbr0 unchanged, vmbr3 manual with bridge-ports none, STP off and forwarding delay 0. UNKNOWN with a link-local IPv6 address is normal before guests connect.

## 3 | Fedora NFS and installation media

### Check capacity and NFS prerequisites

```text
rpm -q nfs-utils
systemctl is-active nfs-server
sudo firewall-cmd --get-active-zones
sudo exportfs -v
df -h /
```

Observed nfs-utils installed, nfs-server inactive, FedoraWorkstation zone on enp1s0; no existing export table. The Windows VM disks total 112 GiB virtual size; place server on Fedora and client on local-lvm.

### Configure Fedora NFS (sudo)

```text
sudo mkdir -p /srv/project3-nfs
sudo chmod 755 /srv/project3-nfs
```

```text
echo '/srv/project3-nfs 192.168.10.13(rw,sync,no_subtree_check,no_root_squash)' | sudo tee /etc/exports.d/project3.exports
```

```text
sudo firewall-cmd --permanent --zone=FedoraWorkstation --add-rich-rule='rule family="ipv4" source address="192.168.10.13/32" port port="2049" protocol="tcp" accept'

sudo firewall-cmd --reload
```

```text
sudo systemctl enable --now nfs-server
sudo exportfs -rav
```

```text
sudo exportfs -v
systemctl is-active nfs-server
sudo ss -lnt | grep 2049
```

The export is scoped to 192.168.10.13. no_root_squash permits privileged hypervisor I/O to this dedicated directory; do not broaden the export. Keep the Fedora host powered on.

### Register storage on Proxmox

```text
pvesm add nfs project3-nfs \
  --server 192.168.10.10 \
  --export /srv/project3-nfs \
  --content images \
  --options vers=4.2,hard
```

```text
pvesm status
df -h /mnt/pve/project3-nfs
```

```text
touch /mnt/pve/project3-nfs/.write-test && \
rm /mnt/pve/project3-nfs/.write-test && \
echo "NFS WRITE TEST PASSED"
```

Expected: project3-nfs active, mounted from 192.168.10.10:/srv/project3-nfs, write test passed. Existing ubuntu-nfs remains disabled.

### Download and upload ISOs

- On T480 download English US x64 Windows Server 2025 Evaluation: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025

- Download Windows 11 Enterprise Evaluation: https://www.microsoft.com/en-us/evalcenter/download-windows-11-enterprise

- Download stable VirtIO ISO: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

- The stable VirtIO link failed in the session. Alternative supplied: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.285-1/virtio-win-0.1.285.iso ; official fallback: https://github.com/virtio-win/virtio-win-pkg-scripts#download . Exact final downloaded version not recorded.

- Use the recorded filenames winserv25.iso, win11enterprise.iso and fedora_drivers.iso. In Proxmox select pve1 > local (pve1) > ISO Images > Upload; select one file, Upload, wait for TASK OK, close task viewer with X, and repeat. Check root capacity before each. Do not upload to local-lvm or NFS.

```text
pvesm list local --content iso
pvesm status
df -h /
```

| ISO | Observed size |
| --- | --- |
| winserv25.iso | 7.59 GiB |
| win11enterprise.iso | 7.66 GiB |
| fedora_drivers.iso | 753 MiB |

After upload: 5.8 GiB free on root (df -h / ~80% used). Avoid adding more large files.

## 4 | Create VMs and repair KVM

On pve1 root: first verify both IDs are unused and the storage/ISO names match. The SATA/E1000 choices intentionally avoid installation-time driver dependencies. Run each entire creation block once.

```text
qm create 301 \
  --name P3-DC01 \
  --ostype win11 \
  --machine q35 \
  --bios ovmf \
  --cpu host \
  --sockets 1 \
  --cores 2 \
  --memory 4096 \
  --balloon 0 \
  --efidisk0 project3-nfs:1,format=qcow2,efitype=4m,pre-enrolled-keys=1 \
  --sata0 project3-nfs:48,format=qcow2 \
  --ide2 local:iso/winserv25.iso,media=cdrom \
  --ide0 local:iso/fedora_drivers.iso,media=cdrom \
  --net0 e1000,bridge=vmbr3 \
  --boot 'order=ide2;sata0' \
  --onboot 0
```

```text
qm create 302 \
  --name P3-PC01 \
  --ostype win11 \
  --machine q35 \
  --bios ovmf \
  --cpu host \
  --sockets 1 \
  --cores 4 \
  --memory 6144 \
  --balloon 0 \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1 \
  --tpmstate0 local-lvm:1,version=v2.0 \
  --sata0 local-lvm:64 \
  --ide2 local:iso/win11enterprise.iso,media=cdrom \
  --ide0 local:iso/fedora_drivers.iso,media=cdrom \
  --net0 e1000,bridge=vmbr3 \
  --boot 'order=ide2;sata0' \
  --onboot 0
```

```text
qm list
qm config 301
qm config 302
pvesm status
free -h
```

### Conditional recovery: partial VM 301 creation

Actual incident: command terminated after SATA creation, so disks existed but DVD/network/boot options were missing. qm create returned already exists and qm delete was invalid. Inspect with qm config 301, then run only the missing settings below if the disks already exist. Never destroy a populated guest to fix missing options.

```text
qm set 301 \
  --ide2 local:iso/winserv25.iso,media=cdrom \
  --ide0 local:iso/fedora_drivers.iso,media=cdrom \
  --net0 e1000,bridge=vmbr3 \
  --boot 'order=ide2;sata0' \
  --onboot 0
```

```text
qm config 301
```

qm set edits; qm destroy deletes permanently and was not used.

### Start server and diagnose AMD-V failure

```text
qm start 301
```

Actual error: KVM virtualisation configured, but not available. Use the following diagnostic commands if startup fails.

```text
grep -c svm /proc/cpuinfo
ls -l /dev/kvm
lsmod | grep kvm
modprobe kvm
modprobe kvm_amd
dmesg | grep -Ei 'kvm|svm|virtualization|bios' | tail -40
lscpu | grep -i virtualization
journalctl -k -b --no-pager | grep -Ei 'kvm|svm' | tail -30
```

Observed: svm count 8, no /dev/kvm, kvm_amd Operation not supported, BIOS SVM disabled. CPU capability alone was not enough.

- With guests stopped, reboot pve1 (reboot). This briefly interrupts management access.

- On HP Pavilion 15z-cw100 press Esc during boot, then F10 for BIOS Setup. Locate System Configuration / Configuration > Virtualization Technology (menu name may vary), enable it, and F10 save/exit. Do not change other BIOS settings.

- Reconnect to pve1 and run the verification below.

```text
modprobe kvm_amd
ls -l /dev/kvm
lscpu | grep -i virtualization
lsmod | grep kvm
```

```text
qm start 301
qm list
```

Expected: /dev/kvm character device, AMD-V reported, kvm_amd and kvm loaded, VM 301 running. An explicit modules-load.d file was suggested earlier, but not evidenced as applied; it is not needed to reproduce the confirmed fix.

## 5 | Install and promote Windows Server

- In Proxmox click pve1 > 301 (P3-DC01) > Console. At UEFI boot selection choose UEFI QEMU DVD-ROM QM00003 (if necessary try other DVD and verify ISO), Enter; press Space when asked to boot from DVD.

- Choose English (United States). Keep Install Windows Server selected, check the deletion agreement only for the new guest disk, Next.

- Choose Windows Server 2025 Standard Evaluation (Desktop Experience), accept license, select Disk 0 Unallocated Space 48.0 GB, Next, confirm edition, Install.

- Do not press a key to boot from DVD again during automatic restarts. Keep Fedora on. At Customize settings enter and confirm a strong Administrator password, Finish.

- At lock screen open noVNC toolbar using gray arrow, Send Ctrl+Alt+Delete, sign in. If the Windows security screen appears instead, click Cancel.

- Start > search PowerShell > right-click Windows PowerShell > Run as administrator.

Alternative secure attention sequence from pve1:

```text
qm sendkey 301 ctrl-alt-delete
```

### Inside VM 301 — initial TCP/IP and rename

```text
hostname
Get-NetAdapter
```

Adapter Ethernet, interface 6, operational. Use actual index if different on a rebuilt guest. Initially no gateway.

```text
New-NetIPAddress -InterfaceIndex 6 -IPAddress 10.203.0.10 -PrefixLength 24
```

```text
Set-DnsClientServerAddress -InterfaceIndex 6 -ServerAddresses 10.203.0.10
```

```text
Get-NetIPConfiguration
```

```text
Rename-Computer -NewName "P3-DC01" -Force -Restart
```

After rename and reboot, sign in as Administrator and reopen elevated PowerShell.

### Install the server role and create the forest

```text
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

```text
Get-WindowsFeature AD-Domain-Services
```

```text
Install-ADDSForest -DomainName "p3.test" -DomainNetbiosName "P3" -InstallDNS -Force
```

Enter the DSRM password interactively; securely retain it. After automatic reboot, sign in as P3\Administrator.

```text
hostname
Get-ADDomain
Get-ADForest
Get-Service NTDS,DNS,Netlogon
Get-NetIPConfiguration
dcdiag /test:Advertising /test:Services
```

Expected: p3.test domain/forest; Windows2025Domain and Windows2025Forest; NTDS, DNS, Netlogon Running; connectivity, advertising and services pass. DC DNS switched to 127.0.0.1 and ::1 automatically.

### Return to pve1; boot from installed disk and start client

```text
qm set 301 --boot 'order=sata0'
```

```text
qm start 302
qm list
free -h
```

## 6 | Install and configure Windows 11

- Open pve1 > 302 (P3-PC01) > Console; boot Windows ISO.

- Select English US, Install Windows 11, accept license terms, select Enterprise Evaluation and 64 GB unallocated disk; Next/Install.

- At network screen click I don’t have internet, Continue with limited setup if offered. Create local LabAdmin and a strong password, finish privacy/setup screens. Do not install extra network drivers; E1000 is recognized.

- Open PowerShell as administrator. The initial desktop may show an expired-license watermark; diagnose before changing networking.

```text
Get-NetAdapter
```

```text
$nic = (Get-NetAdapter | Where-Object Status -eq 'Up').ifIndex

New-NetIPAddress -InterfaceIndex $nic -IPAddress 10.203.0.20 -PrefixLength 24

Set-DnsClientServerAddress -InterfaceIndex $nic -ServerAddresses 10.203.0.10
```

```text
Rename-Computer -NewName "P3-PC01" -Force -Restart
```

After reboot verify PC01 is .20/24 and DNS .10; no gateway at this stage.

```text
Get-NetIPConfiguration

Resolve-DnsName P3-DC01.p3.test

Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.p3.test

Test-NetConnection 10.203.0.10 -Port 389

Test-NetConnection 10.203.0.10 -Port 445
```

```text
cscript.exe //Nologo C:\Windows\System32\slmgr.vbs /xpr
```

```text
cscript.exe //Nologo C:\Windows\System32\slmgr.vbs /dlv
```

Expected DC name and SRV records, LDAP 389 and SMB 445 reachable. The recorded -Port389 typo was corrected to -Port 389. Windows 11 was in Notification mode (grace time expired). Windows Server was in initial grace period. Do NOT join p3.test yet: that is part of Ticket 1.

## 7 | Controlled Internet, activation and persistence

### Inspect host state before configuring routing

```text
echo "===== IP FORWARDING ====="
sysctl net.ipv4.ip_forward

echo "===== FIREWALL SERVICES ====="
systemctl is-active pve-firewall
systemctl is-active proxmox-firewall
systemctl is-active nftables

echo "===== IPTABLES ====="
iptables -S
iptables -t nat -S

echo "===== NFTABLES ====="
nft list ruleset

echo "===== NETWORK ====="
ip -br addr
ip route
```

Observed: IPv4 forwarding 0; pve-firewall and proxmox-firewall active, nftables inactive, empty ruleset, vmbr3 no IPv4 address. If different on a rebuilt host, review rule conflicts instead of applying blindly. The following is the one-time script used to add the dedicated table, not a global firewall reset.

```text
bash <<'EOF'
set -e

mkdir -p /etc/project3

cat > /etc/project3/firewall.nft <<'RULES'
table inet project3 {
    chain input {
        type filter hook input priority -10; policy accept;
        iifname "vmbr3" ip daddr 10.203.0.1 icmp type echo-request accept
        iifname "vmbr3" counter drop
    }

    chain forward {
        type filter hook forward priority -10; policy accept;

        iifname "vmbr3" ip daddr {
            10.0.0.0/8,
            172.16.0.0/12,
            192.168.0.0/16,
            100.64.0.0/10,
            169.254.0.0/16
        } counter drop

        iifname "vmbr3" oifname "vmbr0" ip saddr 10.203.0.0/24 counter accept

        iifname "vmbr0" oifname "vmbr3" ct state established,related counter accept

        iifname "vmbr3" counter drop
        oifname "vmbr3" counter drop
    }

    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        oifname "vmbr0" ip saddr 10.203.0.0/24 counter masquerade
    }
}
RULES

nft -c -f /etc/project3/firewall.nft
nft -f /etc/project3/firewall.nft

ip addr replace 10.203.0.1/24 dev vmbr3
sysctl -w net.ipv4.ip_forward=1

echo "===== PROJECT 3 GATEWAY CONFIGURED ====="
ip -br addr
nft list table inet project3
EOF
```

Expected vmbr3 = 10.203.0.1/24, forwarding = 1; dedicated input/forward/NAT chains. The rules allow guest Internet egress via vmbr0, block RFC1918/CGNAT/link-local destinations, block access to host services, and permit established return traffic. They are specific to this lab topology; do not claim exhaustive Internet or IPv6 isolation.

### VM 301 — add gateway, DNS forwarders and activate

```text
New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 10.203.0.1
```

```text
Set-DnsServerForwarder -IPAddress 1.1.1.1,8.8.8.8
```

```text
ping 10.203.0.1

Resolve-DnsName google.com

Test-NetConnection www.microsoft.com -Port 443
```

```text
cscript.exe //Nologo C:\Windows\System32\slmgr.vbs /ato

cscript.exe //Nologo C:\Windows\System32\slmgr.vbs /xpr
```

Correct -Port443 to -Port 443. Expected ping and external DNS work, HTTPS TcpTestSucceeded True, activation successful. Observed expiry 2027-06-01 12:10:56 PM.

### VM 302 — add gateway and activate

```text
New-NetRoute -InterfaceAlias "Ethernet" -DestinationPrefix "0.0.0.0/0" -NextHop 10.203.0.1
```

```text
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.203.0.10
```

```text
ping 10.203.0.1

Resolve-DnsName google.com

Resolve-DnsName P3-DC01.p3.test

Test-NetConnection www.microsoft.com -Port 443
```

```text
cscript.exe //Nologo C:\Windows\System32\slmgr.vbs /ato

cscript.exe //Nologo C:\Windows\System32\slmgr.vbs /xpr
```

Observed expiry 2027-03-03 12:12:58 PM. Keep workstation DNS exclusively pointed at .10.

### VM 302 — verify isolation

```text
Test-NetConnection 192.168.10.11 -Port 8443

Test-NetConnection 192.168.10.13 -Port 8006

ping 192.168.10.1

Test-NetConnection 10.203.0.10 -Port 389

Test-NetConnection 10.203.0.10 -Port 445
```

Expected: TCP 8443 to Ubuntu and 8006 to pve1 False, physical router ping fails. LDAP and SMB True. These validate the tested paths, not every possible route.

### pve1 — persist gateway and firewall

```text
bash <<'EOF'
set -e

cp /etc/network/interfaces /etc/project3/interfaces.backup

cat > /etc/project3/start-network.sh <<'SCRIPT'
#!/bin/bash
set -e

if nft list table inet project3 >/dev/null 2>&1; then
    {
        echo 'delete table inet project3'
        cat /etc/project3/firewall.nft
    } | nft -f -
else
    nft -f /etc/project3/firewall.nft
fi

ip addr replace 10.203.0.1/24 dev vmbr3
sysctl -w net.ipv4.ip_forward=1
SCRIPT

chmod 750 /etc/project3/start-network.sh

cat > /etc/systemd/system/project3-network.service <<'SERVICE'
[Unit]
Description=Project 3 Isolated Lab NAT and Firewall
After=network-online.target pve-firewall.service proxmox-firewall.service
Wants=network-online.target
Before=pve-guests.service

[Service]
Type=oneshot
ExecStart=/etc/project3/start-network.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
SERVICE

systemctl daemon-reload
systemctl enable --now project3-network.service

echo "===== SERVICE STATUS ====="
systemctl status project3-network.service --no-pager

echo "===== GATEWAY ====="
ip -br addr show vmbr3

echo "===== FIREWALL ====="
nft list table inet project3
EOF
```

```text
nft list table inet project3
```

Expected service enabled, active (exited), status 0/SUCCESS. This preserves the dedicated configuration across intended boots; no subsequent reboot test recorded. The service uses a transactional replacement of the project3 table.

### VM 302 — repeat tests; pve1 — final boot order

```text
Test-NetConnection 10.203.0.10 -Port 389
Test-NetConnection 10.203.0.10 -Port 445
Test-NetConnection www.microsoft.com -Port 443
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.p3.test
```

Use _msdcs, not _msdcx. The correct SRV record targets p3-dc01.p3.test port 389 and A record 10.203.0.10.

```text
qm set 302 --boot 'order=sata0'
```

## 8 | noVNC clipboard troubleshooting

Server VM 301: user had enabled VNC clipboard but could not paste. This troubleshooting branch records the actual checks and proposed repair; successful end-to-end paste was not explicitly captured.

- VM 301 > Hardware > Display > Edit: Standard VGA (or existing standard display), Clipboard VNC. Fully shut down and Start the guest to apply virtual hardware changes.

- Inside VM 301 open Edge, visit https://www.spice-space.org/download.html > Windows binaries > Windows SPICE Guest Tools (spice-guest-tools). Download spice-guest-tools-latest.exe, run as administrator and complete installer. Stop/start VM again.

- Open noVNC toolbar > clipboard icon. Paste test text into panel, then in guest Notepad Ctrl+V or right-click Paste. If still broken, run service/process and Device Manager checks.

```text
Write-Host "Clipboard is working"
```

```text
Get-Service *spice*
```

```text
Get-Process *vdagent*,*vdservice* -ErrorAction SilentlyContinue
```

```text
Get-Service *spice* | Start-Service
```

```text
devmgmt.msc
```

On pve1, confirm the virtual hardware and pending settings:

```text
qm config 301
qm pending 301
qm showcmd 301 --pretty | grep -Ei 'vdagent|virtio-serial|virtserialport'
```

Observed vga: clipboard=vnc; virtio-serial and qemu-vdagent, clipboard=on, com.redhat.spice.0. The problem was not missing host virtual hardware.

- In Device Manager > System devices find VirtIO Serial Driver (yellow warning observed). Right-click > Update driver > Browse my computer for drivers > mounted Fedora VirtIO ISO > vioserial\2k25\amd64 (D: if that is the ISO drive) > Next.

- Restart Windows. Open Services (services.msc), locate SPICE VDAgent, confirm Running and Automatic; click Restart the service.

- Reopen console; paste hostname into clipboard panel, then paste into Notepad. Confirm warning triangle gone and vdservice/vdagent processes running.

```text
Restart-Computer
```

```text
Get-Process vdservice,vdagent
```

Repeat on VM 302 if required using its matching OS driver directory; that repetition is not evidenced. Do not alter firewall or AD to fix clipboard.

## 9 | Corporate AD, security groups and shares

VM 301 only: reopen elevated PowerShell. Run the following blocks in the same session so $base, $corp and $departments remain available. Run once on a new domain; use Get-AD* to inspect existing objects before repeating.

### Create organizational units and global groups

```text
Import-Module ActiveDirectory

$base = "DC=p3,DC=test"
$corp = "OU=P3-Corporate,$base"

New-ADOrganizationalUnit -Name "P3-Corporate" -Path $base

$ous = @(
    "IT",
    "Finance",
    "HR",
    "Operations",
    "Sales",
    "Workstations",
    "Security Groups",
    "Disabled Users"
)

foreach ($ou in $ous) {
    New-ADOrganizationalUnit -Name $ou -Path $corp
}
```

```text
$departments = @("IT","Finance","HR","Operations","Sales")

foreach ($dept in $departments) {
    New-ADGroup `
        -Name "GG-$dept" `
        -SamAccountName "GG-$dept" `
        -GroupScope Global `
        -GroupCategory Security `
        -Path "OU=Security Groups,$corp"
}
```

### Create eight simulated employees

```text
$password = Read-Host "Enter temporary lab employee password" -AsSecureString

$employees = @(
    @("James","Wilson","jwilson","IT"),
    @("Sarah","Miller","smiller","IT"),
    @("Michael","Davis","mdavis","Finance"),
    @("Emily","Johnson","ejohnson","Finance"),
    @("Olivia","Brown","obrown","HR"),
    @("Daniel","Taylor","dtaylor","Operations"),
    @("Sophia","Anderson","sanderson","Sales"),
    @("Ethan","Thomas","ethomas","Sales")
)

foreach ($e in $employees) {
    New-ADUser `
        -Name "$($e[0]) $($e[1])" `
        -GivenName $e[0] `
        -Surname $e[1] `
        -SamAccountName $e[2] `
        -UserPrincipalName "$($e[2])@p3.test" `
        -Department $e[3] `
        -Path "OU=$($e[3]),$corp" `
        -AccountPassword $password `
        -Enabled $true `
        -ChangePasswordAtLogon $true

    Add-ADGroupMember -Identity "GG-$($e[3])" -Members $e[2]
}
```

Use a strong temporary lab password at the prompt; all accounts are set to change password at logon. Never use this shared-password pattern for real production onboarding.

### Account lockout policy

```text
Set-ADDefaultDomainPasswordPolicy `
    -Identity "p3.test" `
    -LockoutThreshold 5 `
    -LockoutDuration (New-TimeSpan -Minutes 15) `
    -LockoutObservationWindow (New-TimeSpan -Minutes 15)
```

Observed threshold 5, duration 15 min, observation 15 min. Other default password properties were not changed; minimum length 7, max age 42 days, complexity true, history 24.

### Create department shares and NTFS ACLs

```text
New-Item -ItemType Directory -Path "C:\P3-Shares" -Force

foreach ($dept in $departments) {
    $path = "C:\P3-Shares\$dept"

    New-Item -ItemType Directory -Path $path -Force

    icacls $path /inheritance:r

    icacls $path /grant:r `
        "SYSTEM:(OI)(CI)F" `
        "P3\Domain Admins:(OI)(CI)F" `
        "P3\GG-${dept}:(OI)(CI)M"

    New-SmbShare `
        -Name $dept `
        -Path $path `
        -FullAccess "P3\Domain Admins" `
        -ChangeAccess "P3\GG-$dept"

    Set-Content `
        -Path "$path\Department-Information.txt" `
        -Value "Project 3 - $dept Department - Confidential Test Data"
}
```

The department group receives NTFS Modify and SMB Change; domain admins have full share and NTFS access; SYSTEM has NTFS full control. BUILTIN\Administrators also appeared in final NTFS ACL output. Verify access under employee accounts later.

### Verify AD and open Active Directory Users and Computers

```text
Get-ADOrganizationalUnit -Filter * -SearchBase $corp |
    Select-Object Name, DistinguishedName
```

```text
Get-ADUser -Filter * -SearchBase $corp -Properties Department |
    Format-Table Name, SamAccountName, Department, Enabled
```

```text
Get-ADGroup -Filter 'Name -like "GG-*"' |
    Format-Table Name, GroupScope, GroupCategory
```

```text
Get-SmbShare

Get-ADDefaultDomainPasswordPolicy
```

```text
dsa.msc
```

- In ADUC expand p3.test > P3-Corporate; inspect IT, Finance, HR, Operations, Sales, Workstations, Security Groups and Disabled Users. Confirm correct accounts and group membership; no extra GUI-created objects are documented.

- Expected 9 custom OUs including parent; 8 employee accounts; 5 global security groups and 5 department shares. No domain-joined workstation yet.

Replay note: when configuring security-group item-level targeting, resolve each group using the ... object picker and Check Names; confirm the SID is populated. The historical Phase 1 configuration had blank SIDs, diagnosed and repaired in Part II. Do not intentionally recreate the defect unless practicing on a disposable lab.

## 10 | Group Policy drive maps

### Create and link the GPO using PowerShell on 301

```text
Import-Module GroupPolicy

$corp = "OU=P3-Corporate,DC=p3,DC=test"

New-GPO -Name "P3-Department-Drive-Mapping" |
    New-GPLink -Target $corp
```

```text
gpmc.msc
```

- In Group Policy Management expand Forest: p3.test > Domains > p3.test > P3-Corporate. Right-click P3-Department-Drive-Mapping > Edit.

- Expand User Configuration > Preferences > Windows Settings > Drive Maps. Right-click Drive Maps or blank list area > New > Mapped Drive.

- General tab: set Action Update (initial IT Create was corrected); Location from table below; check Reconnect; enter department label; choose Use: and assigned letter. Leave Connect as blank and Hide/Show No change.

- Common tab: check Remove this item when it is no longer applied (the editor switches Action to Replace); check Item-level targeting > Targeting.

- In Targeting Editor click New Item > Security Group. Use the ... object picker, type GG-<department>, click Check Names > OK, and verify the SID is populated. Select User in group, not Computer in group. Click OK > Apply > OK. Repeat for all five.

| Label | Drive | UNC location | Target |
| --- | --- | --- | --- |
| IT | I: | \\P3-DC01.p3.test\IT | P3\GG-IT |
| Finance | F: | \\P3-DC01.p3.test\Finance | P3\GG-Finance |
| HR | H: | \\P3-DC01.p3.test\HR | P3\GG-HR |
| Operations | O: | \\P3-DC01.p3.test\Operations | P3\GG-Operations |
| Sales | S: | \\P3-DC01.p3.test\Sales | P3\GG-Sales |

Expected: all five entries show Replace. Group targeting is directly visible for Finance; verify other targets and application with employee logins in Phase 2.

## 11 | Recovery files and final validation

### VM 301 — populate and copy files

```text
$departments = @("IT","Finance","HR","Operations","Sales")

foreach ($dept in $departments) {
    1..5 | ForEach-Object {
        Set-Content `
            -Path "C:\P3-Shares\$dept\Document-$_.txt" `
            -Value "Project 3 - $dept - Employee Document $_"
    }
}
```

```text
New-Item -ItemType Directory -Path "C:\P3-Backups" -Force

Copy-Item -Path "C:\P3-Shares\*" `
    -Destination "C:\P3-Backups" `
    -Recurse -Force
```

```text
Get-ChildItem C:\P3-Backups -Recurse -File |
    Where-Object Name -ne "FileHashes.csv" |
    Get-FileHash -Algorithm SHA256 |
    Export-Csv C:\P3-Backups\FileHashes.csv -NoTypeInformation
```

Expected 30 department test files (6 per department) plus FileHashes.csv = 31 files. The final command excludes FileHashes.csv from its own hash manifest. Recovery copies are on the same server virtual disk; no independent backup or restored-file comparison has been performed.

### Check department permissions and GPO state

```text
foreach ($dept in $departments) {
    Write-Host "`n===== $dept ====="

    Get-ADGroupMember "GG-$dept" |
        Select-Object Name,SamAccountName

    Get-SmbShareAccess -Name $dept

    icacls "C:\P3-Shares\$dept"
}
```

```text
Get-GPO -Name "P3-Department-Drive-Mapping"

Get-GPInheritance -Target "OU=P3-Corporate,DC=p3,DC=test"

Get-ChildItem C:\P3-Backups -Recurse -File |
    Measure-Object
```

Expected correct department group memberships and NTFS Modify, enabled GPO linked to P3-Corporate, user AD/SYSVOL 20/20 and computer 0/0, file count 31. If PowerShell mixes output formats, use the supplemental read-only check below to see explicit SMB ACLs. This extra formatting command was not part of the original execution.

```text
foreach ($dept in $departments) {
    Get-SmbShareAccess -Name $dept | Format-Table -AutoSize
}
```

### pve1 — capacity checks

```text
pvesm status
free -h
qm list
lvs -o lv_name,lv_size,data_percent,metadata_percent
```

Recorded while both guests ran: 13 GiB total, 10 GiB used, 2.6 GiB available, 340 MiB swap used. local 75.20%, local-lvm 37.55%, project3-nfs 6.01%; thin metadata 2.49%. Do not add extra guests or snapshots without checking capacity.

## 12 | Cold snapshots and Phase 2 handoff

On pve1 root, close guest applications and shut down both guests.

```text
qm shutdown 302 --timeout 120
qm shutdown 301 --timeout 120
qm list
```

Actual VM 302 shutdown timed out twice. The last qm list eventually showed both stopped. If still running, shut down from within Windows and recheck; avoid forced stop except as a last resort with explicit acceptance of risk. Do not take the cold baseline until both are stopped.

```text
qm snapshot 301 P3-Baseline \
  --description "Configured AD DS, DNS, OUs, employees, security groups, SMB, GPO and recovery files" \
  --vmstate 0
```

```text
qm snapshot 302 P3-Baseline \
  --description "Activated Windows 11 Enterprise, static IP, DNS and internet access before domain join" \
  --vmstate 0
```

```text
qm listsnapshot 301
qm listsnapshot 302
pvesm status
```

Observed both P3-Baseline entries. LVM warning: provisioned thin volumes ~128 GiB exceed 77.99 GiB pool and <118 GiB volume group; automatic extension not configured. Snapshot succeeded, but monitor real data/metadata usage closely. Final storage values 75.20%, 37.58%, 6.01%.

### Exact handoff checkpoint

| Item | Recorded status |
| --- | --- |
| Physical network | Existing 192.168.10.0/24 unchanged; no new physical VLANs for P3 |
| P3-DC01 | Configured and activated, snapshot exists, stopped |
| P3-PC01 | Installed and activated, snapshot exists, stopped, pre-domain join |
| Project 3 network | vmbr3, gateway 10.203.0.1, nftables + enabled systemd service |
| AD | p3.test, 8 employees, 9 custom OUs, 5 global groups, 5 shares, 5 drive maps |
| Recovery | 30 local test files + SHA256 inventory |
| Phase 2 | 0/10 tickets; first is onboarding Alex Morgan (amorgan), Finance |

### Phase 1 handoff — continued in Part II

```text
qm start 301
```

```text
qm start 302
qm list
```

Boot the domain controller first and verify it is ready before starting the client. These startup commands were executed in Phase 2, documented in Part II. Re-run host routing and isolation tests after a future host reboot; repeat Project 2 baseline checks after the ticket phase. Do not roll back the domain controller and workstation independently without planning for domain trust and data consistency.

### Source and replay notes

Sources: sidelabs_from_alr_lets_begin_CLEAN.txt (5,242 lines) and sidelabs_from_alr_lets_begin_FULL.txt (6,655 lines), captured December 3, 2026; original screenshots and attached Ubuntu, switch and Proxmox command outputs. The sequence consolidates repeated instructions while preserving exact commands and successful branches. Windows installation screens not individually captured are described as instructed in the transcript; the final installed editions and health checks are evidenced. No secrets included.

## Part II | Phase 2 — Enterprise help desk operations

Ticket P3-INC-001: new employee onboarding and workstation deployment. Date: December 4, 2026. Original plan: 10 tickets; this runbook covers the one completed ticket only. Medium priority, 45-minute target, not a verified SLA attainment. Employee Alex Morgan (amorgan), Finance, workstation P3-PC01. This part begins at the existing Phase 1 baseline, not at an empty hypervisor.

| Node | Phase 2 role |
| --- | --- |
| ThinkPad T480 | Management workstation: PowerShell SSH to pve1 and browser noVNC consoles |
| Fedora .10 | Keep powered on; project3-nfs hosts VM 301 disks; no export changes |
| Ubuntu .11 / Debian .12 | Existing environment preserved; no Phase 2 changes or post-ticket direct health test recorded |
| Cisco SG220 .2 / Airlink .1 | Existing physical connectivity; no VLAN or router changes |
| pve1 .13 | Start VMs, verify host bridges, NFS, NAT/firewall and capacity |
| VM 301 / VM 302 | AD DS/DNS/SMB/GPO server and Windows 11 employee endpoint |

Execution contexts: root on pve1; Administrator PowerShell on P3-DC01; local LabAdmin elevated PowerShell on P3-PC01 before first employee login; ordinary non-elevated PowerShell as P3\amorgan for policy and authorization tests. Enter passwords interactively; do not record them. Do not change Project 2. The startup logs are the last recorded host capacity values; no extra snapshots were created.

## 13 | Start and validate the infrastructure

### 13.1 | Physical devices and host readiness

- Power on Fedora before starting the domain controller, since VM 301 is stored on its NFS server. Keep the Cisco SG220, Airlink and existing physical LAN running. No router, switch, Fedora, Ubuntu or Debian configuration changes were required during Phase 2.

- On ThinkPad T480 open PowerShell, SSH to pve1. Use the existing management IP; authenticate as root.

```text
ssh root@192.168.10.13
```

```text
pvesm status
systemctl status project3-network.service --no-pager
ip -br addr
nft list table inet project3
qm list
```

Pass criteria: project3-nfs active; project3-network.service enabled and active (exited), ExecStart /etc/project3/start-network.sh exited 0; vmbr0 192.168.10.13/24, vmbr3 10.203.0.1/24. Confirm existing VM IDs 301/302. The nftables input chain permits gateway ICMP and drops other guest-to-host traffic; the forward chain drops private/CGNAT/link-local destinations, permits guest IPv4 egress and established return traffic; postrouting masquerades guest IPv4. Do not reset the firewall.

```text
qm start 301
```

- Open https://192.168.10.13:8006 in the ThinkPad browser. Sign into Proxmox; select pve1 > 301 (P3-DC01) > Console. Sign in as Administrator. Open PowerShell as Administrator.

```text
hostname
Get-Service NTDS,DNS,Netlogon
Get-ADDomain | Select-Object DNSRoot,NetBIOSName
Get-NetIPConfiguration
dcdiag /test:Advertising /test:Services
```

Expected / observed: P3-DC01; p3.test / P3; 10.203.0.10, gateway 10.203.0.1, loopback DNS (::1 and 127.0.0.1). NTDS, DNS and Netlogon running; Connectivity, Advertising and Services passed. Wait for these checks before starting the client.

### 13.2 | Start the client and check resources

```text
qm start 302
qm list
free -h
pvesm status
```

Both guests running: VM 301 4096 MiB / 48 GiB boot disk; VM 302 6144 MiB / 64 GiB. Recorded 13 GiB total RAM, 2.5 GiB available and 294 MiB swap used; local 75.24% (5.75 GiB available), local-lvm 44.82% (43.04 GiB available), project3-nfs 6.85% (439 GiB available). Thin provisioning is overcommitted; monitor actual usage and avoid new snapshots. These are startup readings, not end-of-ticket measurements.

- In Proxmox select 302 (P3-PC01) > Console. Sign in with local LabAdmin and open Administrator PowerShell.

```text
hostname
Get-NetIPConfiguration
Resolve-DnsName P3-DC01.p3.test
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.p3.test
Test-NetConnection 10.203.0.10 -Port 389
Test-NetConnection 10.203.0.10 -Port 445
Test-NetConnection 10.203.0.10 -Port 88
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain
```

Expected: hostname P3-PC01, IP 10.203.0.20, gateway 10.203.0.1, DNS 10.203.0.10. DNS A and LDAP SRV records identify P3-DC01; all three TCP tests True. WORKGROUP and PartOfDomain False are correct before joining. The actual first SRV query omitted the space between SRV and _ldap; use the command above. If already joined, do not repeat the join.

## 14 | Provision the employee

### 14.1 | ADUC — P3-DC01 Administrator

```text
dsa.msc
```

- Expand p3.test > P3-Corporate > Finance. Right-click Finance > New > User.

- First name Alex; last name Morgan; initials blank; full name Alex Morgan; User logon name amorgan with @p3.test; pre-Windows 2000 name P3\amorgan. Click Next.

- Enter and confirm a strong, unique temporary password. Check User must change password at next logon. Leave User cannot change password, Password never expires and Account is disabled unchecked. Click Next > Finish.

- Right-click Alex Morgan > Properties > Organization. Set Department to Finance. Select Member Of > Add; type GG-Finance > Check Names > OK > Apply > OK. Leave Domain Users membership; do not grant Domain Admins or other admin roles.

### 14.2 | Verify user and existing permissions

```text
Get-ADUser -Identity amorgan -Properties Department,PasswordLastSet,PasswordExpired |
    Format-List Name,SamAccountName,UserPrincipalName,Department,Enabled,DistinguishedName,PasswordLastSet,PasswordExpired
Get-ADPrincipalGroupMembership amorgan |
    Select-Object Name,GroupScope,GroupCategory
Get-SmbShareAccess -Name Finance
icacls "C:\P3-Shares\Finance"
```

Expected: Alex Morgan, amorgan@p3.test, Finance, Enabled True, CN=Alex Morgan,OU=Finance,OU=P3-Corporate,DC=p3,DC=test. PasswordExpired True and blank PasswordLastSet are intentional before first logon. Groups Domain Users and GG-Finance; SMB Change for GG-Finance / Full for Domain Admins; NTFS (OI)(CI)(M) for GG-Finance / Full for administrative and SYSTEM principals. The mistyped -NameFinance generated a parameter error; corrected -Name Finance succeeded.

## 15 | Join and organize the workstation

### 15.1 | P3-PC01 — local LabAdmin

- Press Windows+R, enter sysdm.cpl, press Enter. Select Computer Name > Change.

- Keep computer name P3-PC01. Under Member of select Domain and type p3.test. Click OK.

- When prompted, supply P3\Administrator and the existing domain administrator password. Confirm the welcome to p3.test message; click OK through prompts and Restart Now.

### 15.2 | P3-DC01 — move the AD computer object

```text
dsa.msc
```

- Expand p3.test > Computers. Right-click P3-PC01 > Move.

- Select p3.test > P3-Corporate > Workstations > OK. Refresh and confirm P3-PC01 appears in Workstations. Verify Finance contains Alex Morgan and Security Groups contains five GG-* groups.

```text
Get-ADComputer -Identity P3-PC01 -Properties DNSHostName,OperatingSystem |
    Format-List Name,Enabled,DNSHostName,OperatingSystem,DistinguishedName
```

Expected: P3-PC01 enabled; P3-PC01.p3.test; Windows 11 Enterprise Evaluation; CN=P3-PC01,OU=Workstations,OU=P3-Corporate,DC=p3,DC=test.

### 15.3 | P3-PC01 — verify trust after reboot

- At Other user, sign in as .\LabAdmin with the local password. Open Administrator PowerShell.

```text
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain
Test-ComputerSecureChannel -Verbose
nltest /dsgetdc:p3.test
```

Pass: Domain p3.test; PartOfDomain True; Test-ComputerSecureChannel True; nltest reports \\P3-DC01.p3.test at 10.203.0.10 and successful discovery. Do not proceed until trust is healthy.

## 16 | First employee logon and policy verification

### 16.1 | P3-PC01 — sign in as employee

```text
shutdown /l
```

- Select Other user; enter P3\amorgan and the temporary password. When Windows prompts for password change, enter and confirm a new unique password meeting the domain policy. Sign in and allow the profile to initialize.

- Open ordinary PowerShell, not Run as administrator. Perform all user tests in the actual employee session.

```text
whoami
hostname
$env:USERDOMAIN
$env:LOGONSERVER
$env:USERPROFILE
whoami /groups
```

Observed: p3\amorgan; P3-PC01; P3; \\P3-DC01; C:\Users\amorgan; GG-Finance in token; medium integrity. Password change was reported successful.

### 16.2 | Refresh and inspect policy

```text
gpupdate /force
gpresult /r /scope:user
gpresult /h "$env:USERPROFILE\Desktop\P3-GPO-Report.html" /f
```

Observed both computer and user policy update successful; P3-Department-Drive-Mapping appears under Applied Group Policy Objects. The user-scope output did not show Default Domain Policy as applied; do not make it a pass criterion. The initial gpuupdate spelling mistake was corrected to gpupdate. The HTML report command ran; the report contents were not supplied separately.

- Press Windows+E > This PC; inspect Network locations. Run the following commands in the same non-elevated employee shell.

```text
net use
Get-PSDrive -PSProvider FileSystem
Get-ChildItem F:\
```

Historical result: net use had no connections, C:/D:/E: only and F: not found. If a fresh build already has F: mapped to the correct Finance share, skip the fault-reproduction steps and run the final acceptance checks. Do not manually map F: or broaden permissions to mask the problem.

## 17 | Troubleshoot and repair Group Policy drive maps

### 17.1 | P3-PC01 — reproduce and isolate

- If F: is absent, refresh policy once, sign out and back in as Alex. Repeat the three drive checks above. In the actual incident, the problem persisted. The typo netuse was corrected to net use.

- Confirm direct SMB access as Alex before changing policy or permissions.

```text
Get-ChildItem "\\P3-DC01.p3.test\Finance"
Test-NetConnection P3-DC01.p3.test -Port 445
Get-WinEvent -FilterHashtable @{LogName='Application';Id=4098} -MaxEvents 10 |
    Format-List TimeCreated,ProviderName,Message
```

Observed: six Finance files visible, port 445 True, no matching 4098 events (also checked as LabAdmin). No matching events is inconclusive, not a successful preference mapping. If access denied to logs, use LabAdmin only for diagnostics, then return to Alex for access tests.

```text
Invoke-Item "$env:USERPROFILE\Desktop\P3-GPO-Report.html"
```

Optional diagnostic from the transcript: inspect User Configuration > Preferences > Windows Settings > Drive Maps in the report, if present. Actual report contents were not supplied. The successful root-cause investigation used SYSVOL XML instead.

### 17.2 | P3-DC01 — inspect settings and XML, read-only

```text
gpmc.msc
```

- Expand Forest: p3.test > Domains > p3.test > Group Policy Objects. Right-click P3-Department-Drive-Mapping > Edit.

- In the editor expand User Configuration > Preferences > Windows Settings > Drive Maps (not the Policies branch). Open F: Properties > General. Confirm Replace, location \\P3-DC01.p3.test\Finance, Reconnect checked, label Finance, fixed drive letter F:.

- On Common, inspect item-level targeting and Remove this item when it is no longer applied (checked); Apply once and do not reapply unchecked. Logged-on user security context was considered earlier; the initial retry did not resolve the symptom; the record does not prove exactly which checkbox changed. Keep the actual resolved targeting and avoid unrelated changes.

```text
$gpo = Get-GPO -Name "P3-Department-Drive-Mapping"
$path = "\\p3.test\SYSVOL\p3.test\Policies\{$($gpo.Id)}\User\Preferences\Drives\Drives.xml"
Get-Content $path
```

Recorded GUID A6CC0FBD-A3A2-4C3D-8961-5DA2340AD16B; resolve dynamically on a rebuilt lab. In the actual XML all five FilterGroup elements had sid="" despite a valid-looking name, such as P3\GG-Finance. This is the relevant defect. Do not manually edit SYSVOL XML; use the editor so GPO versions and settings are maintained.

### 17.3 | Resolve Finance group through the object picker

- In F: Properties > Common, check Item-level targeting and click Targeting... . Select the old security group condition and delete it; click New Item > Security Group.

- Click the ... button next to Group. In the AD object picker type GG-Finance; click Check Names > OK. Verify the Group field is P3\GG-Finance and the SID field is populated. Select User in group; leave Primary group unchecked.

- Click OK in Targeting Editor, then Apply > OK in F: Properties. Do not just type P3\GG-Finance in the targeting field.

```text
Get-ADGroup GG-Finance | Select-Object Name,SID
```

```text
$gpo = Get-GPO -Name "P3-Department-Drive-Mapping"
[xml]$xml = Get-Content "\\p3.test\SYSVOL\p3.test\Policies\{$($gpo.Id)}\User\Preferences\Drives\Drives.xml"
$xml.Drives.Drive | ForEach-Object {
    [PSCustomObject]@{
        Drive = $_.name
        Group = $_.Filters.FilterGroup.name
        SID = $_.Filters.FilterGroup.sid
    }
} | Format-Table -AutoSize
```

Finance SID matches AD, ending 1104 in the recorded forest. Other four were still blank at this point. Do not hardcode the SID in a new forest.

### 17.4 | P3-PC01 — confirm the targeted fix

```text
gpupdate /force
shutdown /l
```

- Sign in again as P3\amorgan using the new password; open standard PowerShell.

```text
whoami
net use
Get-PSDrive -PSProvider FileSystem
Get-ChildItem F:\
```

Pass: p3\amorgan; net use reports OK for F: mapped to \\P3-DC01.p3.test\Finance; Get-PSDrive shows F: and all six files list. This proves automatic Finance mapping after the SID correction. No manual mapping or ACL changes were needed.

### 17.5 | P3-DC01 — resolve the remaining four filters

- Return to the same GPO Drive Maps. For each I:, H:, O:, S:, double-click the entry > Common > Targeting... > select security group condition > ... > enter corresponding group > Check Names > OK. Verify User in group and populated SID; click OK > Apply > OK.

- Recheck F: as well; a later intermediate XML output showed Finance blank, so verify all five together after saving. The reason for the intermediate blank was not established.

| Drive | Group | Recorded SID suffix | UNC share |
| --- | --- | --- | --- |
| I: | GG-IT | 1103 | IT |
| F: | GG-Finance | 1104 | Finance |
| H: | GG-HR | 1105 | HR |
| O: | GG-Operations | 1106 | Operations |
| S: | GG-Sales | 1107 | Sales |

Run the same fresh SYSVOL parse (not a stale $xml variable) on the server:

```text
$gpo = Get-GPO -Name "P3-Department-Drive-Mapping"
[xml]$xml = Get-Content "\\p3.test\SYSVOL\p3.test\Policies\{$($gpo.Id)}\User\Preferences\Drives\Drives.xml"
$xml.Drives.Drive | ForEach-Object {
    [PSCustomObject]@{
        Drive = $_.name
        Group = $_.Filters.FilterGroup.name
        SID = $_.Filters.FilterGroup.sid
    }
} | Format-Table -AutoSize
```

Final actual output showed all five non-empty SIDs. The other four departments were corrected proactively but their own user logins/automatic mappings have not been tested. Do not claim five employee sessions were validated.

## 18 | Final authorization testing and closure

### 18.1 | P3-PC01 — ordinary Alex PowerShell

Before testing, verify whoami is p3\amorgan and F: is mapped to the expected share. If a file named Onboarding-Test.txt already exists, use a new unique test filename rather than overwriting it. The following is the recorded command sequence.

```text
Get-Content F:\Document-1.txt
New-Item -Path "F:\Onboarding-Test.txt" -ItemType File
Set-Content "F:\Onboarding-Test.txt" "Finance employee write access verified."
Get-Content "F:\Onboarding-Test.txt"
Remove-Item "F:\Onboarding-Test.txt"
```

Pass: read original document, create empty test file, write/read back text, delete only the test file. No error reported. Never delete original department files.

```text
Get-ChildItem "\\P3-DC01.p3.test\IT"
Get-ChildItem "\\P3-DC01.p3.test\HR"
Get-ChildItem "\\P3-DC01.p3.test\Operations"
Get-ChildItem "\\P3-DC01.p3.test\Sales"
```

Run individually. All four explicitly returned Access is denied; additional path-not-found messages followed some denials. Those explicit permission errors are expected. A path-not-found error alone would not establish authorization. No share or NTFS ACL changes are needed.

### 18.2 | Document the resolution

| Field | Recorded value |
| --- | --- |
| Ticket | P3-INC-001 / simulated HR request / medium |
| Date | December 4, 2026 |
| Scope | Alex Morgan / amorgan / Finance / P3-PC01 |
| Incident | GPO applied but automatic Finance drive missing |
| Root cause | Missing security-group SIDs in GPP item-level targeting |
| Resolution | Resolved Finance through object picker; retested; repaired all four remaining groups and verified saved XML |
| Validation | Domain join/trust, first logon/password change, applied GPO, F: drive, six files, read/create/write/delete, four denied shares |
| Status | Resolved in simulated conversation; 11/11 tasks; no external ITSM update |
| Original phase plan | 1/10 tickets; 100% only for standalone single-ticket scope |

Evidence: both supplied Phase 2 exports and all 39 screenshots are cataloged in the illustrated case study. Opening message 6:49 AM EST; documented resolution 8:20 AM EST (~91 minutes elapsed, not measured labor or SLA compliance).

### 18.3 | End-state handoff

- Retain the Phase 1 snapshots; no new Phase 2 snapshots were taken. Do not restore the DC alone while retaining an inconsistent workstation state. Snapshot recovery was not tested.

- No additional VMs or ISO uploads were necessary in Phase 2; all ISO acquisition, NFS setup, guest creation, OS installation and AD baseline steps are included in Part I. No new changes to Fedora, Ubuntu, Debian, Cisco or Airlink were performed during this ticket.

- If continuing, verify capacity before adding VMs or snapshots. Optional read-only handoff checks: the following commands are recommended for a new check, not claimed as recorded end-of-ticket output.

```text
qm list
pvesm status
free -h
lvs -o lv_name,lv_size,data_percent,metadata_percent
qm listsnapshot 301
qm listsnapshot 302
```

End topology: same 192.168.10.0/24 physical LAN, pve1 vmbr0 192.168.10.13, isolated vmbr3 10.203.0.1/24; DC 10.203.0.10 with Fedora NFS storage and workstation 10.203.0.20 with local-lvm. Client is now domain joined; Alex is in Finance and receives F:. See final topology in the companion case study.

### Phase 2 source and replay notes

Sources: sidelabs_from_alr_lets_begin_this_part_now_CLEAN.txt and _FULL.txt (each 2,138 lines; December 4, 2026), plus original 39 screenshots. Part I is retained from Project_3_Phase_1_Runbook.docx, which cites the earlier exports. Part II: lines 324–584 startup; 595–1028 provisioning/join; 1032–1484 sign-in/fault; 1493–1822 troubleshooting/repair; 1824–2070 acceptance/closure. Commands that were repeated are consolidated, and recommended future checks are explicitly distinguished. Do not repeat historical errors on a working build.
