# Hybrid Identity Synchronization Lab: On-Premises AD DS to Microsoft Entra ID

## Executive Summary
This project demonstrates the end-to-end deployment of a hybrid identity architecture connecting an on-premises **Active Directory Domain Services (AD DS)** environment (`sttcorp.lab`) on **Windows Server 2019** to **Microsoft Entra ID** using **Microsoft Entra Connect**. The goal is to establish an authoritative on-premises identity source of truth while enabling seamless cloud authentication and centralized governance.

---

## Lab Environment & Architecture
* **Cloud Infrastructure:** Microsoft Azure Virtual Machines & Virtual Network (Custom DNS)
* **Domain Controller:** Windows Server 2019 (`sttcorp.lab`) — AD DS & DNS Roles
* **Entra Connect Server:** Windows Server 2019 Domain-Joined Member Server
* **Sync Engine:** Microsoft Entra Connect Sync (`mS-DS-ConsistencyGuid` Source Anchor)
* **Authentication Method:** Password Hash Synchronization (PHS)
* **Cloud Identity Provider:** Microsoft Entra ID

![Hybrid Identity Architecture](assets/architecture.png)

---

## Implementation Walkthrough

### Phase 1: Server Preparation & Domain Controller Promotion
Configured static private IP addressing via the Azure Portal, renamed the Windows Server 2019 host prior to promotion, installed the AD DS role, promoted the server to a Primary Domain Controller for the `sttcorp.lab` forest, and verified internal DNS resolution.

* **Key PowerShell Verification:**
  ```powershell
  Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
  Get-ADDomainController | Select-Object Name, Domain, IPv4Address, IsGlobalCatalog
  ```
![Domain Controller Promotion](assets/01-dc-promotion.png)

---

### Phase 2: Organizational Unit (OU) Design & Identity Provisioning
Designed a structured Organizational Unit hierarchy (`OU_Users`, `OU_Admins`, `OU_Groups`, `OU_HR`, `OU_Finance`, and `OU_Marketing`) to enforce least-privilege sync scoping and provisioned departmental test user accounts.

![Active Directory Users and OUs](assets/02-ad-users.png)

---

### Phase 3: Microsoft Entra Connect Deployment
Configured custom DNS on the Azure Virtual Network pointing to the Domain Controller, joined a second Windows Server 2019 VM to `sttcorp.lab` as a member server, and installed Microsoft Entra Connect. Configured **Password Hash Synchronization (PHS)** and scoped directory synchronization strictly to target user and departmental OUs while excluding `OU_Admins`.

![Entra Connect Configuration](assets/03-entra-connect.png)

---

### Phase 4: Synchronization & Cloud Verification
Completed the initial synchronization cycle and verified in the **Microsoft Entra admin center** that on-premises test accounts provisioned properly with `On-premises sync enabled: Yes`.

* **Manual Delta Sync Command:**
  ```powershell
  Start-ADSyncSyncCycle -PolicyType Delta
  ```
![Entra ID Portal Verification](assets/04-entra-verified.png)

---

## Security, Governance & Operational Practices
* **Pre-Promotion Hygiene:** Configured static private IP addressing and renamed the Windows Server 2019 host prior to AD DS promotion to maintain clean DNS records.
* **Tier-0 Asset Isolation:** Installed Microsoft Entra Connect on a dedicated domain-joined member server rather than directly on the Domain Controller to minimize the attack surface on `NTDS.dit`.
* **Least-Privilege Sync Scoping:** Filtered directory synchronization to specific departmental OUs (`OU_Users`, `OU_Finance`, `OU_HR`, `OU_Marketing`, `OU_Groups`), excluding privileged administrative accounts (`OU_Admins`) from cloud sync.
* **Documentation OpSec:** Redacted tenant identifiers and Global Administrator UPN details from cloud portal screenshots prior to repository publication.