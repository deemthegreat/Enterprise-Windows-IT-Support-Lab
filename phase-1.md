TECHNICAL PORTFOLIO / PROJECT 03

Building an enterprise Windows support lab

Phase 1: from physical infrastructure to a support-ready Windows domain

Ariz Nadeem \| December 3, 2026

An illustrated technical case study of the actual deployment,
troubleshooting and recovery preparation. Phase 1 ran from 8:10 AM to
3:48 PM EST on December 3, 2026 (about 7 hours 38 minutes of wall-clock
time, not measured hands-on time). The original estimate was 2 hours 30
minutes.

## The assignment

The aim was to prepare a realistic, free-to-evaluate Windows desktop
support environment for ten later support tickets, while preserving the
existing Project 2 network and services. We started with seven
participating physical lab devices, an empty Proxmox VM inventory and no
installation media. The two Windows machines would be guests, not
replacements for existing endpoints.

## Starting topology

![Lab evidence](assets/phase-1/media/image1.png)

Reconstructed initial topology. The upstream path is schematic; the
physical subnet and device addresses are recorded in the baseline.

Evidence basis: CLEAN and FULL exports of the Side labs conversation,
plus all 54 original screenshots. The FULL export supplies the Ubuntu
and Cisco outputs. Commands are reproduced separately in the runbook.
Screenshots contain internal network and licensing details;
review/redact them before publishing publicly.

# 01 \| Baseline: preserve the physical network

The first task was inspection rather than configuration. The T480 pinged
every listed device and 1.1.1.1 successfully; DNS resolved and TCP 8006
reached Proxmox. Fedora and Debian reached the gateway and Internet
without packet loss. The Airlink status and LAN screens documented the
existing gateway, WAN, DHCP and DNS. No router settings needed to
change.

![Airlink Internet connection status.](assets/phase-1/media/image2.jpg)

Figure 01. Airlink Internet connection status. \| Original capture
131919 UTC.

![Airlink LAN address and DHCP settings.](assets/phase-1/media/image3.jpg)

Figure 02. Airlink LAN address and DHCP settings. \| Original capture
131935 UTC.

# 02 \| The first architecture decision

The physical LAN stayed 192.168.10.0/24. Existing SG220 ports Gi1–Gi6
were connected in VLAN 1; VLANs 10–60, ACL, port security, SNMP and
mirroring were already present. The switch transcript also contains the
earlier VLAN 200 configuration on Gi20–24; we left it untouched. The
SG220 required an interface range for show interfaces status. Rather
than alter physical VLANs, we chose a new Proxmox-only bridge.

![Remaining Airlink DHCP / LAN details.](assets/phase-1/media/image4.jpg)

Figure 03. Remaining Airlink DHCP / LAN details. \| Original capture
131942 UTC.

![Proxmox Network page before adding the dedicated bridge.](assets/phase-1/media/image5.jpg)

Figure 04. Proxmox Network page before adding the dedicated bridge. \|
Original capture 133116 UTC.

The Ubuntu baseline showed existing Apache, MariaDB, Samba, CUPS, NFS,
Syslog, Grafana, Prometheus and Alertmanager listeners. Subsequent
health checks returned Prometheus Healthy, Grafana database ok,
Alertmanager OK, Apache Syntax OK and mysqld is alive. Pre-existing
Debian/Ubuntu OpenIPMI failures, Ubuntu keyboard backlight failure and
Apache ServerName warning were recorded and left alone.

# 03 \| Make room for Windows

Proxmox had about 13 GiB usable RAM, an empty 78 GiB thin pool and about
22 GiB free root storage. The proposed 112 GiB of guest disk capacity
exceeded the local thin pool. Fedora had 463 GiB free and nfs-utils
installed but inactive, so we created /srv/project3-nfs, restricted its
export and TCP 2049 allowance to pve1, and mounted it as project3-nfs
using NFS 4.2. The write test passed. Ubuntu’s pre-existing NFS
definition remained disabled.

![New NFS storage appears in the Proxmox interface.](assets/phase-1/media/image6.jpg)

Figure 05. New NFS storage appears in the Proxmox interface. \| Original
capture 143425 UTC.

![Windows Server ISO upload completes with TASK OK.](assets/phase-1/media/image7.jpg)

Figure 06. Windows Server ISO upload completes with TASK OK. \| Original
capture 143926 UTC.

# 04 \| Installation media and VM 301 recovery

The initial VirtIO download failed; a version-specific alternative was
supplied and all three ISOs were ultimately uploaded. The root
filesystem reached about 80% utilization. VM 301 was partly created when
its multiline command ended prematurely. A second qm create returned “VM
301 already exists”; qm delete was invalid. Rather than destroy the
disk, qm set added both DVD images, the E1000 NIC on vmbr3 and boot
settings. VM 302 was then created successfully.

![All three ISOs are visible on local storage.](assets/phase-1/media/image8.jpg)

Figure 07. All three ISOs are visible on local storage. \| Original
capture 144315 UTC.

![UEFI boot device selection after the virtualization fix described below.](assets/phase-1/media/image9.jpg)

Figure 08. UEFI boot device selection after the virtualization fix
described below. \| Original capture 145610 UTC.

# 05 \| Resolve the KVM startup blocker

The first qm start 301 failed because KVM was unavailable. Eight svm
flags existed, but /dev/kvm did not; modprobe kvm_amd returned Operation
not supported. Kernel logs identified “SVM disabled (by BIOS) in
MSR_VM_CR.” We rebooted the HP Pavilion and enabled AMD virtualization
in BIOS. The next checks showed AMD-V, /dev/kvm and loaded kvm_amd/kvm
modules. The VM could boot normally; no VM rebuild was needed.

![Windows Server installation mode; accept deletion only for the new guest disk.](assets/phase-1/media/image10.jpg)

Figure 09. Windows Server installation mode; accept deletion only for
the new guest disk. \| Original capture 145720 UTC.

![The intended 48 GB unallocated NFS-backed virtual disk.](assets/phase-1/media/image11.jpg)

Figure 10. The intended 48 GB unallocated NFS-backed virtual disk. \|
Original capture 145818 UTC.

SVM disabled (by BIOS) in MSR_VM_CR  
After BIOS change: /dev/kvm exists; Virtualization: AMD-V  
kvm_amd and kvm modules loaded

# 06 \| Install Windows Server 2025

The first DVD boot option loaded Setup. We selected Windows Server 2025
Standard Evaluation with Desktop Experience, accepted the terms and
installed to the blank 48 GiB SATA disk. Using SATA and E1000 avoided
requiring storage/network VirtIO drivers during OS installation. The
Fedora host stayed online because the VM depended on its NFS disk.

![Installation running at 7%.](assets/phase-1/media/image12.jpg)

Figure 11. Installation running at 7%. \| Original capture 145857 UTC.

![Initial Administrator password setup after installation.](assets/phase-1/media/image13.jpg)

Figure 12. Initial Administrator password setup after installation. \|
Original capture 154648 UTC.

# 07 \| First sign-in and console navigation

After the installation, the Administrator password was established. The
lock screen required Ctrl+Alt+Delete sent through the Proxmox noVNC
toolbar (or qm sendkey). Sending it again opened the security menu
because the session was already signed in. Cancel returned to the
desktop; the next task was opening elevated PowerShell.

![Windows Server lock screen.](assets/phase-1/media/image14.jpg)

Figure 13. Windows Server lock screen. \| Original capture 154847 UTC.

![Windows security menu; Cancel returns to the signed-in desktop.](assets/phase-1/media/image15.jpg)

Figure 14. Windows security menu; Cancel returns to the signed-in
desktop. \| Original capture 155217 UTC.

# 08 \| Build the first domain controller

PowerShell identified the Ethernet adapter as interface 6, then assigned
10.203.0.10/24 and local DNS. The server was renamed P3-DC01 and
restarted. AD-Domain-Services and management tools were installed;
Install-ADDSForest created p3.test with NetBIOS name P3 and DNS. The
DSRM password was entered interactively and kept out of documentation.

![Initial hostname and operational Intel E1000 virtual NIC.](assets/phase-1/media/image16.jpg)

Figure 15. Initial hostname and operational Intel E1000 virtual NIC. \|
Original capture 155429 UTC.

![Domain controller diagnostics showing Connectivity, Advertising and Services passing.](assets/phase-1/media/image17.jpg)

Figure 16. Domain controller diagnostics showing Connectivity,
Advertising and Services passing. \| Original capture 162222 UTC.

# 09 \| Verify the new directory

After promotion, the server reported the domain and forest in Windows
Server 2025 functional mode. DNS, Netlogon and NTDS were running. DNS
had automatically switched to loopback addresses, which worked for the
single domain controller. The virtual IP was 10.203.0.10 and initially
no default gateway was present, as designed.

![Running AD services and static IPv4 configuration.](assets/phase-1/media/image18.jpg)

Figure 17. Running AD services and static IPv4 configuration. \|
Original capture 162234 UTC.

![Forest configuration and service checks.](assets/phase-1/media/image19.jpg)

Figure 18. Forest configuration and service checks. \| Original capture
162247 UTC.

# 10 \| Establish the identity boundary

Get-ADDomain and Get-ADForest returned p3.test, with P3-DC01.p3.test as
the domain controller holding the listed roles. This established a
separate directory, not an extension of Project 2. Boot order for the
server was changed to sata0 to avoid re-entering Setup, then the second
VM was started.

![AD domain properties and role ownership.](assets/phase-1/media/image20.jpg)

Figure 19. AD domain properties and role ownership. \| Original capture
162300 UTC.

![Server hostname and AD domain configuration.](assets/phase-1/media/image21.jpg)

Figure 20. Server hostname and AD domain configuration. \| Original
capture 162310 UTC.

# 11 \| Deploy the employee workstation

VM 302 used 4 vCPUs, 6 GiB RAM, a 64 GiB thin-provisioned SATA disk,
UEFI keys and TPM 2.0. Windows 11 Enterprise Evaluation was installed.
The initial setup could not reach the Internet because vmbr3 was
isolated; “I don’t have internet” allowed offline setup with local
account LabAdmin. The expired-license watermark was a new blocker, not a
failed Windows installation.

![Offline Windows 11 out-of-box setup.](assets/phase-1/media/image22.jpg)

Figure 21. Offline Windows 11 out-of-box setup. \| Original capture
164646 UTC.

![Installed Windows 11 Enterprise Evaluation desktop, initially unactivated.](assets/phase-1/media/image23.jpg)

Figure 22. Installed Windows 11 Enterprise Evaluation desktop, initially
unactivated. \| Original capture 165130 UTC.

# 12 \| Diagnose evaluation licensing

On P3-PC01, slmgr /xpr and /dlv showed Notification mode and grace-time
expiry. On P3-DC01, the initial grace period remained valid until
December 13, 2026. These states called for legitimate online evaluation
activation, not a bypass. The lab still needed a controlled route to
Microsoft while protecting the physical subnet.

![Windows 11 evaluation in Notification mode.](assets/phase-1/media/image24.jpg)

Figure 23. Windows 11 evaluation in Notification mode. \| Original
capture 170111 UTC.

![Windows Server initial grace-period status.](assets/phase-1/media/image25.jpg)

Figure 24. Windows Server initial grace-period status. \| Original
capture 170212 UTC.

# 13 \| Test internal networking

The workstation was renamed P3-PC01, assigned 10.203.0.20/24 and
configured to use DNS 10.203.0.10. The controller name resolved
correctly. A mistyped -Port389 parameter failed because PowerShell
requires a space before the value; the corrected TCP 389 probe
succeeded. The workstation was deliberately left out of the domain for
the first onboarding ticket.

![Workstation static address and DNS resolution.](assets/phase-1/media/image26.jpg)

Figure 25. Workstation static address and DNS resolution. \| Original
capture 170609 UTC.

![Corrected LDAP TCP test succeeds after a parameter typo.](assets/phase-1/media/image27.jpg)

Figure 26. Corrected LDAP TCP test succeeds after a parameter typo. \|
Original capture 170618 UTC.

# 14 \| Introduce a controlled gateway

The SMB TCP 445 probe also passed. The initial host inspection showed IP
forwarding off and no nftables rules. We added the dedicated inet
project3 table, assigned 10.203.0.1/24 to vmbr3 and enabled IPv4
forwarding. NAT masqueraded 10.203.0.0/24 via vmbr0, while forwarding to
private/CGNAT/link-local ranges and host input were blocked except
gateway ICMP. The DC received a default route and public DNS forwarders.

![Successful internal LDAP and SMB TCP tests.](assets/phase-1/media/image28.jpg)

Figure 27. Successful internal LDAP and SMB TCP tests. \| Original
capture 170627 UTC.

![Server route, gateway ping and external DNS; another missing-space parameter typo.](assets/phase-1/media/image29.jpg)

Figure 28. Server route, gateway ping and external DNS; another
missing-space parameter typo. \| Original capture 171717 UTC.

# 15 \| Restore legitimate activation

Correcting -Port443 to -Port 443 verified the server could reach
Microsoft over HTTPS. The built-in slmgr /ato succeeded, and /xpr
reported June 1, 2027 as the Windows Server evaluation expiry. On the
client we added the same default gateway but retained the domain
controller as its only configured DNS server.

![Windows Server activated; evaluation expiry June 1, 2027.](assets/phase-1/media/image30.jpg)

Figure 29. Windows Server activated; evaluation expiry June 1, 2027. \|
Original capture 171733 UTC.

![Windows 11 route, internal DNS and external resolution working.](assets/phase-1/media/image31.jpg)

Figure 30. Windows 11 route, internal DNS and external resolution
working. \| Original capture 171804 UTC.

# 16 \| Verify security boundaries

The Windows 11 activation also succeeded, expiring March 3, 2027. From
the client, TCP 8443 to Ubuntu and TCP 8006 to Proxmox management
failed; these were expected negative tests. ICMP toward those protected
addresses timed out. The checks established that tested physical LAN
destinations were not reachable from the guest while Internet access
worked.

![Windows 11 HTTPS and activation success.](assets/phase-1/media/image32.jpg)

Figure 31. Windows 11 HTTPS and activation success. \| Original capture
171819 UTC.

![Ubuntu service and Proxmox management access denied from the guest.](assets/phase-1/media/image33.jpg)

Figure 32. Ubuntu service and Proxmox management access denied from the
guest. \| Original capture 171829 UTC.

# 17 \| Persist the network and retest

The temporary rules were saved to /etc/project3/firewall.nft, with a
startup script and enabled oneshot project3-network.service. The script
reloads only the dedicated table and reapplies the gateway and
forwarding. The service returned status 0/SUCCESS. Router ping from the
guest failed as intended, while LDAP, SMB and HTTPS continued to work.
Persistence was configured but not proven by a subsequent host reboot.

![Physical router ICMP and management access blocked.](assets/phase-1/media/image34.jpg)

Figure 33. Physical router ICMP and management access blocked. \|
Original capture 171844 UTC.

![Post-configuration LDAP and SMB tests remain successful.](assets/phase-1/media/image35.jpg)

Figure 34. Post-configuration LDAP and SMB tests remain successful. \|
Original capture 172311 UTC.

# 18 \| DNS discovery and console friction

A mistyped SRV name used \_msdcx instead of \_msdcs, returning DNS name
does not exist. The corrected query located P3-DC01.p3.test on port 389
with its 10.203.0.10 A record. The next barrier was administrative
usability: noVNC copy/paste did not work even after selecting VNC
clipboard in the virtual display settings.

![Correct LDAP SRV lookup after correcting the typo.](assets/phase-1/media/image36.jpg)

Figure 35. Correct LDAP SRV lookup after correcting the typo. \|
Original capture 172323 UTC.

![Clipboard attempts produced stray PowerShell commands instead of the intended paste.](assets/phase-1/media/image37.jpg)

Figure 36. Clipboard attempts produced stray PowerShell commands instead
of the intended paste. \| Original capture 174759 UTC.

# 19 \| Troubleshoot guest integration

We downloaded Windows SPICE Guest Tools, checked the display settings,
and used a full stop/start to apply the virtual device. The host
configuration showed vga: clipboard=vnc, qemu-vdagent and a
virtio-serial channel. Installing guest tools alone did not solve the
problem. Device Manager revealed the VirtIO Serial Driver warning, so
the targeted driver update was prescribed using the already-mounted ISO
and vioserial\2k25\amd64.

![SPICE download page, Windows Guest Tools section.](assets/phase-1/media/image38.jpg)

Figure 37. SPICE download page, Windows Guest Tools section. \| Original
capture 175038 UTC.

![Device Manager exposes the VirtIO Serial Driver warning.](assets/phase-1/media/image39.jpg)

Figure 38. Device Manager exposes the VirtIO Serial Driver warning. \|
Original capture 180724 UTC.

# 20 \| Create the corporate directory

The SPICE VDAgent service was later shown Running and Automatic; a
direct successful paste test and clean driver status were not captured.
Work continued with PowerShell. We created P3-Corporate and eight child
OUs, then eight simulated employee accounts across IT, Finance, HR,
Operations and Sales. Each account was enabled and configured for
password change at first logon; passwords were entered securely.

![SPICE VDAgent service running automatically.](assets/phase-1/media/image40.jpg)

Figure 39. SPICE VDAgent service running automatically. \| Original
capture 183940 UTC.

![Nine custom OUs and eight enabled simulated employees.](assets/phase-1/media/image41.jpg)

Figure 40. Nine custom OUs and eight enabled simulated employees. \|
Original capture 202005 UTC.

# 21 \| Establish departmental access controls

Five global security groups (GG-IT, GG-Finance, GG-HR, GG-Operations,
GG-Sales) corresponded to five department SMB shares under C:\P3-Shares.
Users were assigned their department group. NTFS inheritance was removed
and each group received Modify, with full access for administrative
principals and SYSTEM. The default domain policy set five failed
attempts and 15-minute lockout and observation windows; the displayed
minimum length remained 7 and maximum age 42 days.

![Five global security groups and department SMB shares.](assets/phase-1/media/image42.jpg)

Figure 41. Five global security groups and department SMB shares. \|
Original capture 202021 UTC.

![Domain password and account lockout policy.](assets/phase-1/media/image43.jpg)

Figure 42. Domain password and account lockout policy. \| Original
capture 202036 UTC.

# 22 \| Automate drive mappings through GPO

We created P3-Department-Drive-Mapping and linked it to the P3-Corporate
OU. In GPMC, User Configuration \> Preferences \> Windows Settings \>
Drive Maps, we created the IT mapping I: to the IT SMB share. The
initial Create action was corrected to Update, Reconnect selected, and
the Common tab configured for removal when no longer applied and group
targeting. The editor automatically switched the saved action to
Replace.

![Initial IT drive properties before correction.](assets/phase-1/media/image44.jpg)

Figure 43. Initial IT drive properties before correction. \| Original
capture 202438 UTC.

![First saved mapping appears with Replace action.](assets/phase-1/media/image45.jpg)

Figure 44. First saved mapping appears with Replace action. \| Original
capture 202652 UTC.

# 23 \| Target the Finance drive

The Finance entry was built from the same template: F: mapped to the
Finance UNC path, with Reconnect enabled. Under Common, automatic
removal and item-level targeting were selected. The targeting editor was
used to restrict the entry to the user’s membership in P3\GG-Finance.
This makes mapping conditional; it does not itself grant access.

![Finance General tab: Update, UNC location, F: and Reconnect.](assets/phase-1/media/image46.jpg)

Figure 45. Finance General tab: Update, UNC location, F: and Reconnect.
\| Original capture 202817 UTC.

![Finance Common tab: automatic removal and item-level targeting.](assets/phase-1/media/image47.jpg)

Figure 46. Finance Common tab: automatic removal and item-level
targeting. \| Original capture 202845 UTC.

# 24 \| Complete the five department drives

The Finance security group was selected under User in group. We repeated
the procedure for HR H:, Operations O: and Sales S:. All five appeared
in the final Drive Maps list with Replace action. The screenshots
demonstrate policy definition; actual client-side application and
cross-department access denial remain tasks for Phase 2.

![Finance item-level security group targeting.](assets/phase-1/media/image48.jpg)

Figure 47. Finance item-level security group targeting. \| Original
capture 202912 UTC.

![All five departmental drive maps present.](assets/phase-1/media/image49.jpg)

Figure 48. All five departmental drive maps present. \| Original capture
203329 UTC.

# 25 \| Stage recovery and audit access

Five additional documents were generated per department, alongside the
five original Department-Information files. The 30 files were copied
into C:\P3-Backups and a SHA256 manifest was written to FileHashes.csv.
We also checked group membership, share permissions and NTFS ACLs. The
mixed PowerShell formatting made some SMB details hard to read; the NTFS
outputs were clear.

![Test document generation, recovery copy and SHA256 export.](assets/phase-1/media/image50.jpg)

Figure 49. Test document generation, recovery copy and SHA256 export. \|
Original capture 203612 UTC.

![Department membership and IT NTFS ACL audit.](assets/phase-1/media/image51.jpg)

Figure 50. Department membership and IT NTFS ACL audit. \| Original
capture 203622 UTC.

# 26 \| Validate the server configuration

The Finance, HR, Operations and Sales ACLs showed their matching
security group with inheritable Modify and administrative full control.
The Group Policy object was enabled. Its user AD and SYSVOL versions
matched at 20; the computer configuration versions were 0. These checks
established server-side policy consistency but did not establish that a
workstation had received it.

![Finance, HR and Operations NTFS verification.](assets/phase-1/media/image52.jpg)

Figure 51. Finance, HR and Operations NTFS verification. \| Original
capture 203635 UTC.

![Sales ACL and enabled drive mapping GPO.](assets/phase-1/media/image53.jpg)

Figure 52. Sales ACL and enabled drive mapping GPO. \| Original capture
203648 UTC.

# 27 \| Freeze the baseline

The GPO link to P3-Corporate and inherited Default Domain Policy were
present. The recovery folder count was 31, including the SHA256 CSV.
With both VMs running, Proxmox had 2.6 GiB available RAM and 340 MiB
swap used. We shut down both guests; VM 302 twice timed out, then was
confirmed stopped. Both P3-Baseline snapshots succeeded without RAM
state. The thin-pool overcommit warning was recorded, not ignored.

![GPO version consistency, OU link and recovery count.](assets/phase-1/media/image54.jpg)

Figure 53. GPO version consistency, OU link and recovery count. \|
Original capture 203711 UTC.

![Final GPO inheritance and count of 31 files.](assets/phase-1/media/image55.jpg)

Figure 54. Final GPO inheritance and count of 31 files. \| Original
capture 203722 UTC.

Snapshot evidence (Proxmox listsnapshot output): 301 P3-Baseline at
15:47:33 and 302 P3-Baseline at 15:47:40. Both appeared in the snapshot
tree with current state beneath them.

# End state \| Ready for Phase 2

At 3:47 PM EST, snapshots were taken for both guests; the final qm
listsnapshot outputs confirmed both P3-Baseline entries. At the last
verified point, both VMs were stopped. Starting 301 first and 302 second
is the next step, not yet evidenced. The physical network retains its
original addresses and existing Project 2 services; the new network is
virtual and has filtered Internet egress.

![Lab evidence](assets/phase-1/media/image56.png)

Final topology (logical reconstruction). Dotted NFS link represents
storage I/O by the hypervisor, not network access granted to the Windows
guests. All .x physical addresses are 192.168.10.x.

| **Asset**          | **Final configuration**                                                                                        |
|--------------------|----------------------------------------------------------------------------------------------------------------|
| DC01 / VM 301      | 10.203.0.10; 4 GiB RAM; 2 vCPU; 48 GiB QCOW2 on Fedora NFS; p3.test; AD DS, DNS, SMB, GPO                      |
| PC01 / VM 302      | 10.203.0.20; 6 GiB RAM; 4 vCPU; 64 GiB local-lvm; TPM 2.0; LabAdmin; not domain joined                         |
| Gateway and DNS    | vmbr3: 10.203.0.1/24; both guests use gateway; client DNS .10; DC loopback DNS and forwarders 1.1.1.1, 8.8.8.8 |
| Baseline snapshots | P3-Baseline on both guests, powered off; no memory state                                                       |
| Final storage      | local 75.20%; local-lvm 37.58%; project3-nfs 6.01%                                                             |

## Boundaries and remaining verification

No Phase 2 tickets have been completed. The workstation domain join,
employee sign-ins, effective GPO application, share access/denial,
recovery integrity comparison, actual snapshot restore, post-reboot
network persistence and final Project 2 regression checks remain
pending. Local recovery copies and VM snapshots are not independent
backups. The thin pool is overcommitted and automatic extension is not
configured. Clipboard service is verified, but successful paste is not
explicitly recorded.
