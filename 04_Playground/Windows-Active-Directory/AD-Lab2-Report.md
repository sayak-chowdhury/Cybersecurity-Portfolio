# 🛡️ Active Directory Administration, Database Inspection & Security Auditing

## Objective
The primary objective of this hands-on lab is to perform foundational Active Directory (AD) administration, system inspection, and security analysis tasks on a Windows Server Domain Controller operating within the `corp.local` domain environment. Key operational objectives include inspecting core AD database storage and transaction logs, auditing privileged group memberships, configuring local logon permissions via Group Policy Objects (GPO), analyzing directory service event logs, registering and extending Active Directory schema attributes via Microsoft Management Console (MMC), and executing directory search queries alongside Kerberos ticket verification.

## Tool Used
* **Windows PowerShell** (Active Directory Module)
* **Active Directory Users and Computers (ADUC)**
* **Group Policy Management Editor**
* **Windows Event Viewer** (Directory Service & DNS Logs)
* **Active Directory Schema Snap-in** (MMC / `regsvr32 schmmgt.dll`)

---

## Methodology
* **Task 1: Active Directory Database and Storage Inspection**
  * Inspected the NTDS database directory (`C:\Windows\NTDS`) to locate core Active Directory storage files (`ntds.dit`) and transaction logs via PowerShell. Verified SYSVOL shares and policies (`C:\Windows\SYSVOL\sysvol\corp.local`) alongside network share configurations using `Get-SmbShare`.
* **Task 2: User Account Administration and Group Policy Analysis**
  * Audited privileged group memberships for default administrative accounts (e.g., `Administrator`) using ADUC and PowerShell (`Get-ADPrincipalGroupMembership`). Configured group assignments for user accounts (e.g., adding user `Rahul Pandey` to `Domain Admins`) and reviewed Local Policies / User Rights Assignment within Group Policy Management Editor for *Allow log on locally* rights.
* **Task 3: Event Viewer Audit and User Inventory Querying**
  * Analyzed Directory Service and DNS Server event logs within Windows Event Viewer to inspect system health events (e.g., Global Catalog initialization, Garbage Collection, Online Defragmentation, and DNS warnings). Executed PowerShell queries (`Get-ADUser`) to output domain user account properties including status, creation date, and last logon timestamps.
* **Task 4: Kerberos Ticket Inspection**
  * Inspected active Kerberos ticket-granting service (TGS) sessions for domain users using command-line tools to verify target server Service Principal Names (SPN) and encryption types (e.g., `AES-256-CTS-HMAC-SHA1-96`).
* **Task 5: Active Directory Schema Snap-In Registration and Extension**
  * Registered the Active Directory Schema MMC DLL using `regsvr32 schmmgt.dll`. Configured Microsoft Management Console (MMC) to inspect structural object classes and optional/mandatory attributes for the `user` class.
* **Task 6: Directory Searching and Saved Queries Management**
  * Utilized ADUC search interface to locate specific domain objects across the entire directory and configured Saved Queries (e.g., querying users with non-expiring passwords) for automated directory audit operations.

---

## Observations
* **NTDS Storage Infrastructure:** The core AD database `ntds.dit` (size ~16MB) and transaction logs (`edb.log`) were confirmed operational under `C:\Windows\NTDS`. Active SMB shares for `NETLOGON` and `SYSVOL` were validated for GPO script and policy propagation.
* **Privileged Group Security:** The built-in `Administrator` account maintains membership in highly privileged groups including `Administrators`, `Domain Admins`, `Enterprise Admins`, and `Schema Admins`. User account modifications (`Rahul Pandey`) confirmed group addition workflow to `Domain Admins`.
* **Event Logging & Directory Health:** Directory Service logs confirmed clean execution of automated maintenance routines (Online Defragmentation Event ID `700`/`701`, Garbage Collection Event ID `3027`/`3033`, Global Catalog Event ID `1869`). DNS Server logs recorded an Event ID `4013` warning regarding Active Directory integration during service initialization.
* **Authentication & Encryption:** Kerberos ticket verification confirmed client user `sayak.it@CORP.LOCAL` issuing TGS requests using secure `AES-256-CTS-HMAC-SHA1-96` encryption for CIFS service access.
* **Schema & Object Queries:** Successfully registered `schmmgt.dll` and loaded the Active Directory Schema MMC console, verifying structural object definitions for the `user` class. LDAP search queries and ADUC saved queries effectively filtered domain users based on password policy configurations.

---

## Images

### Task 1: Active Directory Database & SYSVOL Storage

#### Figure 1.1: PowerShell command output displaying Active Directory database storage files (`ntds.dit`, transaction logs) within `C:\Windows\NTDS`.
<img width="630" height="502" alt="Screenshot 2026-11-30 142945" src="https://github.com/user-attachments/assets/63775b6d-b946-4867-aa37-543e7f164d26" />

#### Figure 1.2: Verification of SYSVOL domain directory structure and Active SMB Shares (`NETLOGON` and `SYSVOL`) for `corp.local`.
<img width="512" height="305" alt="unnamed" src="https://github.com/user-attachments/assets/4fd9811b-3b3a-40c3-ad58-cf6014462929" />

---

### Task 2: User Account Administration & Group Policy Analysis

#### Figure 2.1: Active Directory Users and Computers interface displaying `Administrator` account properties and group memberships.
<img width="1157" height="722" alt="Screenshot 2026-11-30 143900" src="https://github.com/user-attachments/assets/9e54040b-2538-4959-ad0c-0a0484a5373b" />

#### Figure 2.2: PowerShell `Get-ADPrincipalGroupMembership` output confirming administrative group memberships for the domain `Administrator`.
<img width="843" height="210" alt="Screenshot 2026-11-30 144216" src="https://github.com/user-attachments/assets/edfbf2af-cdc1-46c2-b170-9f95e2fa5adf" />

#### Figure 2.3: Adding the `Domain Admins` security group to user `Rahul Pandey` in ADUC.
<img width="1146" height="732" alt="Screenshot 2026-11-30 144722" src="https://github.com/user-attachments/assets/75f42c5a-5ea0-4c35-81f8-fdc87c5253ea" />

#### Figure 2.4: Updated user properties window verifying `Domain Admins` group membership for `Rahul Pandey`.
<img width="408" height="532" alt="Screenshot 2026-11-30 144816" src="https://github.com/user-attachments/assets/712f6908-6be0-4616-b69a-f8dc8db7e8e1" />

#### Figure 2.5: Group Policy Management Editor displaying User Rights Assignment settings for *Allow Log On Locally*.
<img width="850" height="592" alt="Screenshot 2026-11-30 145409" src="https://github.com/user-attachments/assets/3ce9b784-6525-4411-8ea8-51d287931812" />

---

### Task 3: Event Viewer Audit & User Inventory Querying

#### Figure 3.1: Windows Event Viewer Directory Service logs displaying event entries for Garbage Collection and Online Defragmentation.
<img width="1126" height="220" alt="Screenshot 2026-11-30 145825" src="https://github.com/user-attachments/assets/3252d8ae-9125-4aee-90af-58deb18f5cbe" />

#### Figure 3.2: Windows Event Viewer DNS Server log highlighting Warning Event ID `4013`.
<img width="1111" height="72" alt="Screenshot 2026-11-30 145912" src="https://github.com/user-attachments/assets/1c600a41-f3e4-4e52-a061-34ee38be3af0" />

#### Figure 3.3: PowerShell `Get-ADUser` query listing domain user accounts, account status, creation dates, and last logon timestamps.
<img width="1088" height="218" alt="Screenshot 2026-11-30 150336" src="https://github.com/user-attachments/assets/39581433-f480-47c5-8da0-f2848e12946c" />

---

### Task 4: Kerberos Ticket Inspection

#### Figure 4.1: Active Kerberos ticket details showing client principal `sayak.it@CORP.LOCAL` and `AES-256-CTS-HMAC-SHA1-96` encryption.
<img width="453" height="53" alt="Screenshot 2026-11-30 155626" src="https://github.com/user-attachments/assets/7d60d82c-dd52-427a-b2f6-6d5483a163ab" />

---

### Task 5: Active Directory Schema Snap-In Registration

#### Figure 5.1: Registering `schmmgt.dll` via `regsvr32` to enable the Active Directory Schema snap-in in MMC.
<img width="641" height="197" alt="Screenshot 2026-11-30 150942" src="https://github.com/user-attachments/assets/8ecf272c-3c49-479c-b323-ac93bae4a117" />

#### Figure 5.2: Active Directory Schema snap-in MMC console displaying `user` class object attributes.
<img width="1050" height="622" alt="Screenshot 2026-11-30 151417" src="https://github.com/user-attachments/assets/f43246db-58a5-45fd-bdd8-665f4809d038" />

---

### Task 6: Directory Searching & Saved Queries Management

#### Figure 6.1: Active Directory Users and Computers Find window performing directory search queries for domain user objects.
<img width="650" height="458" alt="Screenshot 2026-11-30 152839" src="https://github.com/user-attachments/assets/a97c3d05-50e9-45fa-a9e0-303477835dc1" />

#### Figure 6.2: Custom Saved Query in ADUC filtering domain users configured with non-expiring passwords.
<img width="707" height="192" alt="Screenshot 2026-11-30 153109" src="https://github.com/user-attachments/assets/bdc4489f-8584-4953-9614-acd5c1ed4e38" />

---

## Conclusion
This hands-on laboratory successfully demonstrated foundational Active Directory Domain Services (AD DS) administration, directory maintenance, system inspection, and security analysis within a Windows Server domain environment (`corp.local`). Through systematic execution of GUI and command-line administrative tools, core operational components including the NTDS database, SYSVOL share replication, Group Policy user rights assignments, Kerberos ticket encryption, Event Viewer directory service diagnostics, MMC schema modifications, and custom LDAP directory queries were inspected and validated.

---

## Skills Learned
* **Active Directory Database & SYSVOL Management:** Navigating, inspecting, and verifying core NTDS database files (`ntds.dit`, `edb.log`) and domain SYSVOL shares.
* **Identity & Access Governance:** Managing domain user accounts, auditing high-privilege group memberships, and assigning administrative roles in ADUC and Active Directory PowerShell Module.
* **Group Policy Management:** Configuring local logon security policies and User Rights Assignment rules via Group Policy Management Editor.
* **Directory Diagnostics & Health Monitoring:** Filtering and interpreting Windows Event Viewer logs for Directory Service maintenance tasks and DNS events.
* **Kerberos Authentication Analysis:** Inspecting client Kerberos session tickets and validating encryption standards (`AES-256-CTS-HMAC-SHA1-96`).
* **Active Directory Schema Management:** Registering schema management DLLs (`schmmgt.dll`) and inspecting object classes and attributes in MMC.
* **Automated Querying & Auditing:** Executing PowerShell LDAP queries and configuring Saved Queries in ADUC for security auditing.
