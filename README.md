# Enterprise Windows Desktop Support & Help Desk Operations

**Project 3 | Ariz Nadeem | December 3–4, 2026**

> PRIVATE REVIEW DRAFT — not approved for public release. Original screenshots retain internal network and licensing information. Review every image and command before publication.

## Project overview

This homelab case study documents the deployment of an isolated enterprise Windows domain and its use in a simulated help desk onboarding request. The physical homelab was preserved, with a separate Proxmox virtual network and controlled internet access. The project scope documented here is the completed infrastructure and one completed employee onboarding ticket, not the nine additional tickets in the original plan.

## Explore the project

| Documentation | Contents |
|---|---|
| [Phase 1 — Infrastructure deployment](phase-1.md) | Starting topology, virtualization, Windows installation, AD DS, DNS, storage, isolation, Group Policy, troubleshooting and baseline snapshots. 54 original screenshots in context. |
| [Phase 2 — Help desk operations](phase-2.md) | Account provisioning, domain join, password change, drive mapping failure and repair, access validation and ticket closure. 39 original screenshots in context. |
| [End-to-end technical runbook](runbook.md) | Commands, GUI steps, diagnostics and validation from initial physical baseline through the completed onboarding ticket. |
| [Phase 1 resume bullets](docs/Project_3_Phase_1_Resume_Bullets.txt) | Infrastructure accomplishments. |
| [Phase 2 resume bullets](docs/Project_3_Phase_2_Resume_Bullets.txt) | Support and troubleshooting accomplishments. |

## Final architecture

![Final physical and logical topology](assets/phase-2/media/image41.png)

## Verified outcomes

- Windows Server 2025 AD DS and DNS, domain `p3.test`.
- Windows 11 Enterprise workstation joined to the domain; secure channel verified.
- Nine simulated employee accounts after onboarding and five departmental security groups and SMB shares.
- Five department drive mapping security group targets corrected by resolving their SIDs.
- Finance user successfully authenticated, changed password, received F:, and read, created, modified and deleted a test file.
- Unauthorized access to IT, HR, Operations and Sales shares denied for that user.
- Baseline VM snapshots created; recovery testing not performed.
