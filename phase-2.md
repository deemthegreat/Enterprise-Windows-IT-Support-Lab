Phase 2 • Enterprise Windows Help Desk Operations  
Ariz Nadeem \| December 4, 2026

# The assignment

Phase 1 had built a small enterprise Windows environment inside an
existing home lab. Phase 2 put that environment to work. The simulated
HR department requested a new Finance employee account and a
ready-to-use workstation for Alex Morgan. The goal was not simply to
create an account: it was to prove that a standard employee could
authenticate, change an initial password, receive the correct network
drive automatically, work with authorized files, and be blocked from
other departments.

| Ticket            | Scope                                                                  |
|-------------------|------------------------------------------------------------------------|
| P3-INC-001        | New employee onboarding and workstation deployment                     |
| Priority / target | Medium / 45 minutes (target, not achieved SLA claim)                   |
| Completed         | 11/11 ticket tasks; 1 of original 10 planned tickets                   |
| Outcome           | Finance F: working; all four other department shares denied            |
| Documentation     | Simulated resolution recorded in chat; no external ITSM record updated |

## Reading guide

The story follows the actual sequence: baseline startup, account
provisioning, domain join, first login, failed drive mapping, root-cause
investigation, corrective change, permission tests and handoff. All 39
original Phase 2 screenshots are embedded in chronological context; the
final topology shows the verified logical change rather than a new
physical network. The separate runbook includes the Phase 1 deployment
and Phase 2 replay.

Evidence basis: both supplied December 4 transcript exports (CLEAN and
FULL, 2,138 lines each) and their original screenshots. Times below are
local Eastern Standard Time (UTC−5); transcript message timestamps are
UTC. The initial ticket message was sent at 6:49 AM and resolution was
documented at 8:20 AM, about 91 minutes of elapsed conversation time,
not measured active labor.

# 01 \| The starting point

The physical network was left intact: Spectrum to TP-Link to Airlink to
Cisco SG220. The Proxmox host pve1 had an existing LAN bridge vmbr0 and
a separate vmbr3 virtual network with a private 10.203.0.0/24 address
space. Both Windows VMs had cold P3-Baseline snapshots. Fedora held the
domain controller disks through NFS; the workstation used local-lvm.
Ubuntu continued to host Project 2; Debian was unchanged. The
workstation was intentionally not yet domain-joined.

![Starting topology — reconstructed from recorded Phase 1 and Phase 2 configuration; links are logical, not port assignments.](assets/phase-2/media/image1.png)

Starting topology — reconstructed from recorded Phase 1 and Phase 2
configuration; links are logical, not port assignments.

The gateway on vmbr3 provided IPv4 NAT and restricted guest access to
private LAN ranges and host services. The isolated guests could
communicate with each other. No switch, router, Ubuntu service or Fedora
export change was required in Phase 2; Fedora needed to remain
available.

# 02 \| Power on and validate the domain

The ThinkPad was the management endpoint. After confirming the Fedora
NFS datastore and the Project 3 network service, I started P3-DC01
first. The server reported p3.test (NetBIOS P3), IPv4 10.203.0.10 and
gateway 10.203.0.1; its DNS resolver used loopback. AD DS (NTDS), DNS
and Netlogon were all running. DCDIAG passed Connectivity, Advertising
and Services, establishing a healthy foundation before the client
booted.

![Figure 01. Server identity, domain services and network settings.](assets/phase-2/media/image2.png)

Figure 01. Server identity, domain services and network settings.

![Figure 02. DCDIAG connectivity, advertising and services passed.](assets/phase-2/media/image3.png)

Figure 02. DCDIAG connectivity, advertising and services passed.

# 03 \| Validate workstation connectivity

P3-PC01 was booted after the server. Its IP was 10.203.0.20, gateway
10.203.0.1 and DNS 10.203.0.10. A DNS A lookup resolved the server. The
first SRV query failed because SRV and the name were accidentally
concatenated; the corrected Resolve-DnsName command returned the LDAP
SRV record with port 389. This was a syntax mistake, not a DNS outage.

![Figure 03. Client configuration and malformed SRV argument.](assets/phase-2/media/image4.png)

Figure 03. Client configuration and malformed SRV argument.

![Figure 04. Corrected SRV lookup and successful LDAP/SMB TCP checks.](assets/phase-2/media/image5.png)

Figure 04. Corrected SRV lookup and successful LDAP/SMB TCP checks.

# 04 \| Establish the baseline and create the user

The client reached Kerberos TCP 88, SMB 445 and LDAP 389. It was still
in WORKGROUP (PartOfDomain False), as intended. On the server, AD Users
and Computers was used to provision Alex Morgan in Finance, set a
temporary password with change at next sign-in, assign the department
field and add GG-Finance. The resulting account was enabled and had only
Domain Users and GG-Finance as direct groups.

![Figure 05. Kerberos connectivity and pre-join workgroup state.](assets/phase-2/media/image6.png)

Figure 05. Kerberos connectivity and pre-join workgroup state.

![Figure 06. Alex’s account and group membership, plus a corrected command typo.](assets/phase-2/media/image7.png)

Figure 06. Alex’s account and group membership, plus a corrected command
typo.

# 05 \| Verify authorization and organize the endpoint

Finance SMB access granted Change to GG-Finance and Full to Domain
Admins; NTFS granted Modify to GG-Finance and Full to
administrative/system principals. A missing space in Get-SmbShareAccess
-NameFinance produced a parameter error; Get-SmbShareAccess -Name
Finance fixed it. The workstation was joined through System Properties
using the domain administrator and restarted. Its computer object was
moved to P3-Corporate \> Workstations.

![Figure 07. Correct SMB and NTFS permissions.](assets/phase-2/media/image8.png)

Figure 07. Correct SMB and NTFS permissions.

![Figure 08. P3-PC01 in the Workstations OU.](assets/phase-2/media/image9.png)

Figure 08. P3-PC01 in the Workstations OU.

# 06 \| Confirm directory organization

The graphical directory views showed Alex alongside the two existing
Finance employees, Emily Johnson and Michael Davis. The five department
security groups were already present from Phase 1. I used them rather
than granting individual users direct permissions or making Alex a
privileged administrator. This made department access controlled by a
reusable group.

![Figure 09. Finance OU with three simulated employees.](assets/phase-2/media/image10.png)

Figure 09. Finance OU with three simulated employees.

![Figure 10. Five global department security groups.](assets/phase-2/media/image11.png)

Figure 10. Five global department security groups.

# 07 \| Prove the domain join

The server showed the enabled P3-PC01 computer object, FQDN
P3-PC01.p3.test and Windows 11 Enterprise Evaluation. On the
workstation, the local LabAdmin account was retained for administration.
Get-CimInstance confirmed PartOfDomain True, Test-ComputerSecureChannel
returned True, and nltest located P3-DC01. The directory object and
endpoint trust were now verified from both sides.

![Figure 11. Computer object properties and final distinguished name.](assets/phase-2/media/image12.png)

Figure 11. Computer object properties and final distinguished name.

![Figure 12. Domain membership, healthy secure channel and DC discovery.](assets/phase-2/media/image13.png)

Figure 12. Domain membership, healthy secure channel and DC discovery.

# 08 \| The employee’s first login

I signed out of the local administrator session and selected Other user.
Alex signed in as P3\amorgan with the temporary password, then changed
it to a new unique password when prompted. The password change was
explicitly reported successful. Windows created the user profile.
Testing then continued as the standard employee, not an administrator,
so effective access would be meaningful.

![Figure 13. Domain sign-in screen; password masked.](assets/phase-2/media/image14.png)

Figure 13. Domain sign-in screen; password masked.

![Figure 14. Mandatory first-logon password change; credentials masked.](assets/phase-2/media/image15.png)

Figure 14. Mandatory first-logon password change; credentials masked.

# 09 \| Validate identity and policy refresh

The employee shell returned p3\amorgan, hostname P3-PC01, domain P3,
logon server P3-DC01 and profile C:\Users\amorgan. The group token
included P3\GG-Finance and medium integrity. An initial typo, gpuupdate,
was corrected to gpupdate /force. Both user and computer policy
refreshes completed successfully.

![Figure 15. Domain identity, logon server and local user profile.](assets/phase-2/media/image16.png)

Figure 15. Domain identity, logon server and local user profile.

![Figure 16. GG-Finance token and successful policy refresh after typo correction.](assets/phase-2/media/image17.png)

Figure 16. GG-Finance token and successful policy refresh after typo
correction.

# 10 \| The policy arrives — but F: does not

The resultant set of policy report identified
P3-Department-Drive-Mapping as applied to Alex, and an HTML report was
requested at the desktop. Yet net use listed no connections. Get-PSDrive
showed only C:, D: and E:. The absence of F: meant the onboarding could
not yet be completed, even though the GPO itself was delivered.

![Figure 17. Applied user GPO and Finance OU in gpresult.](assets/phase-2/media/image18.png)

Figure 17. Applied user GPO and Finance OU in gpresult.

![Figure 18. Group membership and empty network connection list.](assets/phase-2/media/image19.png)

Figure 18. Group membership and empty network connection list.

# 11 \| Reproduce the failure

Get-ChildItem F:\\ returned DriveNotFoundException. After checking the
drive properties and refreshing policy/signing in again, F: still did
not exist. A typo, netuse, was corrected to net use; the real result was
still an empty list. Enabling or inspecting the logged-on user context
was considered, but did not resolve the observed symptom. Manual drive
mapping was deliberately avoided.

![Figure 19. F: drive not found despite policy application.](assets/phase-2/media/image20.png)

Figure 19. F: drive not found despite policy application.

![Figure 20. Repeat check shows the problem persisted.](assets/phase-2/media/image21.png)

Figure 20. Repeat check shows the problem persisted.

# 12 \| Separate policy from the file service

I checked Application event 4098, including as LabAdmin, but no matching
events were found. That did not establish that drive preferences were
healthy. The actual drive mapping XML in SYSVOL was examined read-only.
All five security-group filters had names but empty sid attributes,
including name="P3\GG-Finance" sid="". This was the key configuration
clue.

![Figure 21. Application event 4098 query returned no matches.](assets/phase-2/media/image22.png)

Figure 21. Application event 4098 query returned no matches.

![Figure 22. Raw SYSVOL Drives.xml showing empty security group SIDs.](assets/phase-2/media/image23.png)

Figure 22. Raw SYSVOL Drives.xml showing empty security group SIDs.

# 13 \| Rule out the underlying share

The Finance UNC path worked directly as Alex and returned six files:
Department-Information.txt and Document-1.txt through Document-5.txt.
TCP 445 to the server also succeeded, resolving to 10.203.0.10. No SMB
or NTFS permission changes were necessary. DNS, reachability, share
access and group membership were already working; the failure was
isolated to automatic mapping.

![Figure 23. Direct Finance UNC access and TCP 445 success.](assets/phase-2/media/image24.png)

Figure 23. Direct Finance UNC access and TCP 445 success.

![Figure 24. Repeat evidence including no matching 4098 events.](assets/phase-2/media/image25.png)

Figure 24. Repeat evidence including no matching 4098 events.

# 14 \| Locate the correct Group Policy editor

The first navigation attempt expanded User Configuration \> Policies,
which did not contain Drive Maps. The correct branch was User
Configuration \> Preferences \> Windows Settings \> Drive Maps. Inside
Finance F: \> Common \> Targeting, I replaced or resolved the
security-group condition using the Active Directory object picker and
Check Names, rather than merely typing the group display name. The SID
appeared in the targeting editor.

![Figure 25. Wrong branch: Policies rather than Preferences.](assets/phase-2/media/image26.png)

Figure 25. Wrong branch: Policies rather than Preferences.

![Figure 26. Finance targeting editor with populated group SID.](assets/phase-2/media/image27.png)

Figure 26. Finance targeting editor with populated group SID.

# 15 \| Verify the first correction

The server-side Get-ADGroup query returned the Finance SID ending 1104.
A fresh parse of Drives.xml showed that F: had that SID while the other
four entries were still empty. This was a controlled first fix: confirm
the corrected policy data, refresh the client policy, sign out and sign
back in as Alex before generalizing the change.

![Figure 27. Authoritative AD SID for GG-Finance.](assets/phase-2/media/image28.png)

Figure 27. Authoritative AD SID for GG-Finance.

![Figure 28. SYSVOL verification shows Finance corrected before the other groups.](assets/phase-2/media/image29.png)

Figure 28. SYSVOL verification shows Finance corrected before the other
groups.

# 16 \| The Finance drive finally appears

After the SID correction and user policy refresh/re-login, net use
reported F: with status OK and the expected UNC path. Get-PSDrive showed
the mapped filesystem drive and Get-ChildItem F:\\ listed the six
department documents. The intervention and successful retest support the
missing SID diagnosis in this lab. No manual net use mapping was used as
a workaround.

![Figure 29. First successful automatic F: mapping.](assets/phase-2/media/image30.png)

Figure 29. First successful automatic F: mapping.

![Figure 30. All six files visible through the mapped Finance drive.](assets/phase-2/media/image31.png)

Figure 30. All six files visible through the mapped Finance drive.

# 17 \| Prevent the same issue elsewhere

Finance was fixed first; I then used the same object-picker method to
resolve the remaining security-group filters. HR H: was associated with
GG-HR (SID ending 1105), and IT I: with GG-IT (ending 1103). The group
condition was User in group, not Computer in group, with Primary group
unchecked. The existing drive letters and UNC locations remained intact.

![Figure 31. HR targeting condition with resolved SID.](assets/phase-2/media/image32.png)

Figure 31. HR targeting condition with resolved SID.

![Figure 32. IT targeting condition with resolved SID.](assets/phase-2/media/image33.png)

Figure 32. IT targeting condition with resolved SID.

# 18 \| Complete the department-wide correction

The Operations O: and Sales S: mappings were corrected through the same
interface. Their group SID suffixes were 1106 and 1107. This was
proactive configuration remediation; it was not yet proof that an
Operations or Sales employee received their own drive at login.

![Figure 33. Operations group target resolved.](assets/phase-2/media/image34.png)

Figure 33. Operations group target resolved.

![Figure 34. Sales group target resolved.](assets/phase-2/media/image35.png)

Figure 34. Sales group target resolved.

# 19 \| All five policy entries verified

The Finance targeting editor was checked again. A first XML table after
the additional corrections briefly showed F: blank; the final fresh read
showed all five SIDs populated. The final verification was against the
saved SYSVOL XML, not just the editor display. The source does not
establish why the intermediate Finance row was blank, so the final read
is the authoritative checkpoint.

![Figure 35. Finance group targeting with the expected SID.](assets/phase-2/media/image36.png)

Figure 35. Finance group targeting with the expected SID.

![Figure 36. Final XML table: all five department entries populated.](assets/phase-2/media/image37.png)

Figure 36. Final XML table: all five department entries populated.

# 20 \| Test authorized file operations

As Alex, I read Document-1.txt, created Onboarding-Test.txt, wrote and
read back the test content, and removed that test file. Existing
department documents were left intact. I then attempted direct UNC
access to IT and HR: the red Access is denied messages were expected
security results, not a new failure. These tests used the standard
employee session.

![Figure 37. Finance read/create/write/delete and IT/HR access-denied evidence.](assets/phase-2/media/image38.png)

Figure 37. Finance read/create/write/delete and IT/HR access-denied
evidence.

![Figure 38. HR, Operations and Sales access attempts denied.](assets/phase-2/media/image39.png)

Figure 38. HR, Operations and Sales access attempts denied.

# 21 \| Complete least-privilege testing

The last screenshot confirmed that HR, Operations and Sales were
inaccessible to Alex. In combination with the previous screenshot, all
four unauthorized shares were denied. PowerShell also printed
path-not-found errors after access-denied errors; the explicit
permission-denied results, together with known existing shares,
establish the negative authorization test. The ticket could now be
documented as resolved.

![Figure 39. Final access-denied output for Operations and Sales.](assets/phase-2/media/image40.png)

Figure 39. Final access-denied output for Operations and Sales.

## Acceptance results

| Resource                 | Observed outcome                                                         |
|--------------------------|--------------------------------------------------------------------------|
| Finance F:               | Automatic mapping; six files visible; test file read/write/delete passed |
| IT I: / HR H:            | Direct UNC access denied as Alex                                         |
| Operations O: / Sales S: | Direct UNC access denied as Alex                                         |
| Five GPO targets         | All populated SIDs; only Finance runtime tested                          |

# 22 \| Ticket closure and the end state

At 8:20 AM EST the simulated ticket resolution was documented. The
missing SIDs in Group Policy Preferences item-level targeting were
corrected through the AD object picker; Finance drive mapping and access
passed. The original 45-minute target was not met on elapsed chat time;
approximately 91 minutes passed between opening and documenting the
ticket. No external ticketing application was updated.

| Checkpoint  | Result                                                              |
|-------------|---------------------------------------------------------------------|
| Employee    | Alex Morgan / amorgan@p3.test / Finance OU                          |
| Groups      | Domain Users and GG-Finance                                         |
| Workstation | P3-PC01 joined p3.test; Workstations OU; secure channel True        |
| GPO         | P3-Department-Drive-Mapping applied; all five SID filters resolved  |
| Security    | Finance Modify (SMB Change + NTFS Modify); four other shares denied |
| Completion  | 11/11 onboarding tasks. Original Phase 2 plan: 1/10 tickets.        |

## What changed — and what did not

The directory grew from eight to nine simulated employees. The Windows
client moved from WORKGROUP to a managed domain member. The five GPP
targets gained resolved group SIDs and Alex received F:. The physical
LAN and isolation rules were not reconfigured; Ubuntu’s Project 2
services were left alone. Phase 2 did not add a VM, ISO, snapshot or new
storage export.

## Known limits

Only Finance was validated end to end using the corresponding employee
account. The remaining four GPP entries were corrected and inspected,
but their own employee logons were not tested. Recovery and rollback
were not exercised; the existing snapshots predate onboarding. Final
host capacity was not remeasured after ticket closure. If the lab is
scoped to this single ticket, it is complete; under the original
ten-ticket plan, nine remain unperformed.

# 23 \| Final topology

The end state uses the same physical network and the same virtual subnet
as the start. The change is logical: domain membership, group targeting
and employee access. The diagram separates physical management and
storage links from the virtual guest network.

![Final physical and logical topology — observed network addresses and documented VM storage; no new physical VLANs.](assets/phase-2/media/image41.png)

Final physical and logical topology — observed network addresses and
documented VM storage; no new physical VLANs.

P3-PC01 uses P3-DC01 for DNS and domain authentication; Finance F:
points to \\P3-DC01.p3.test\Finance. The host routes permitted IPv4
egress through vmbr0. The server remains dependent on Fedora NFS; the
workstation remains on local-lvm. Project 2 is outside vmbr3 and was not
reconfigured.

Sources: Phase 2 CLEAN/FULL exports, lines 12–267 (scope), 324–584
(startup), 595–1028 (provisioning and domain join), 1032–1484 (login and
initial fault), 1493–1822 (diagnosis and repair), 1824–2070
(acceptance/closure), 2073–2133 (scope discussion); original 39
screenshots. Physical device roles and Phase 1 storage choices from the
earlier Phase 1 runbook.
