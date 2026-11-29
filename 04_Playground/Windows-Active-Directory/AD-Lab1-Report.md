# 🏢 Active Directory Domain Setup, FSMO Verification & Client Integration

## Objective
The objective of this lab is to perform Active Directory domain setup, verify FSMO role placements, configure Organizational Units (OUs), groups, and user accounts, and validate domain-joining functionality along with authentication services across domain-joined Windows machines.

## Tool Used
* **Oracle VirtualBox** (Virtualization Platform)
* **Windows Server 2022** (Domain Controller - `DC01`)
* **Windows 10 Enterprise** (Client Workstation)
* **Windows PowerShell & Active Directory Administrative Tools (ADUC)**

---

## Methodology
1. **Network & Domain Verification:** Configured static IP addresses on the Domain Controller (`10.0.2.10`) and established the Active Directory Forest and Domain `corp.local`.
2. **FSMO Role Inspection:** Used PowerShell cmdlets and `netdom query fsmo` to ensure all five Operations Master roles reside on `DC01` (`WIN-JVOPJL91UKL`).
3. **Object Provisioning:** Created structured Organizational Units (OUs like `IT_Support` and `HR`), created security groups (`GRP_IT_Admins`), and provisioned domain user accounts (`sayak.it`).
4. **Workstation Domain Join & DNS Verification:** Configured client DNS settings to point to `10.0.2.10`, tested connectivity via SRV lookup and `nltest`, and joined the client workstation to `corp.local`.
5. **User Login & Authentication Validation:** Authenticated using domain credentials, verified group membership with `whoami`, checked Kerberos tickets via `klist`, and confirmed time synchronization with the DC using `w32tm`.

---

## Observations
* The domain controller successfully initialized the `corp.local` forest with static IPv4 configuration (`10.0.2.10/24`).
* All FSMO roles (Schema Master, Domain Naming Master, PDC Emulator, RID Master, Infrastructure Master) were correctly held by the primary domain controller host `WIN-JVOPJL91UKL.corp.local`.
* Active Directory Users and Computers (ADUC) allowed effective creation of nested OUs, security groups, and domain accounts with proper Security Identifiers (SIDs) generated.
* Client network configuration using DNS pointing to `DC01` enabled seamless SRV record lookup and DC discovery via `nltest`.
* Domain logon produced valid Kerberos ticket-granting tickets (TGTs) and synchronized domain time across member devices.

---

## Images

### Task 1: Network IP Configuration & Forest/Domain Infrastructure
> Involves verifying the Network IP Configuration and Active Directory Forest/Domain infrastructure on the Domain Controller. The IP address of `DC01` is set to `10.0.2.10`, and the root domain is established as `corp.local`.

#### Figure 1.1: Verification of IP configuration (`10.0.2.10`) and network interface status on `DC01` using PowerShell.
<img width="942" height="226" alt="Screenshot 2026-11-29 010239" src="https://github.com/user-attachments/assets/4f82e012-baf8-4e18-a3c7-b158ccc4fa4a" />

#### Figure 1.2: Verification of Active Directory forest (`corp.local`) and root domain setup via `Get-ADForest` and `Get-ADDomain`.
<img width="558" height="187" alt="Screenshot 2026-11-29 011054" src="https://github.com/user-attachments/assets/516e4a17-a353-4016-a7f9-8bdfab1695da" />

---

### Task 2: FSMO Role Assignment Inspection
> Focuses on inspecting and confirming the assignment of Flexible Single Master Operations (FSMO) roles across the forest and domain using PowerShell cmdlets and `netdom query fsmo`.

#### Figure 2.1: Confirmation of all 5 FSMO roles assigned to `WIN-JVOPJL91UKL.corp.local`.
<img width="612" height="388" alt="Screenshot 2026-11-29 011819" src="https://github.com/user-attachments/assets/d330c544-7d75-4529-8e9b-69d737b19ac7" />

---

### Task 3: Active Directory Object Provisioning (OUs, Groups & Users)
> Covers object creation and management within Active Directory Domain Services, including setting up Organizational Units (OUs), Security Groups (`GRP_IT_Admins`), and individual domain users (`sayak.it`).

#### Figure 3.1: Creating the `GRP_IT_Admins` Global Security Group inside the `corp.local/Departments/IT_Support` OU via Active Directory Users and Computers.
<img width="755" height="523" alt="Screenshot 2026-11-29 012633" src="https://github.com/user-attachments/assets/24548dcb-78c1-4756-9127-85073959a671" />

#### Figure 3.3: Verification of created AD domain user `sayak.it` and retrieval of associated Security Identifier (SID).
<img width="588" height="98" alt="Screenshot 2026-11-29 013235" src="https://github.com/user-attachments/assets/1923bbb5-b145-42e3-8c30-e1de9b327ecf" />

---

### Task 4: Client DNS Configuration, SRV Lookup & Domain Join Verification
> Involves configuring client IP/DNS settings, validating DNS service records (SRV lookups for `_ldap`), testing TCP port connectivity to DNS (port 53), and verifying domain controller discovery using `nltest`.

#### Figure 4.1: Client IP configuration (`10.0.2.20`) with DNS Server set to `10.0.2.10` (`DC01`).
<img width="557" height="372" alt="Screenshot 2026-11-29 014731" src="https://github.com/user-attachments/assets/5d08fc51-3beb-4dcd-b947-17c9515729f8" />

#### Figure 4.2: Successful DNS LDAP SRV lookup, network connectivity test (port 53), and DC location lookup using `nltest /dsgetdc:corp.local`.
<img width="841" height="587" alt="Screenshot 2026-11-29 020234" src="https://github.com/user-attachments/assets/ea59f60c-2e00-47c5-bec9-253ab7f3a3be" />

#### Figure 4.3: Verification of authenticated domain account `corp\sayak.it` and group membership in `GRP_IT_Admins`.
<img width="1002" height="250" alt="Screenshot 2026-11-29 021420" src="https://github.com/user-attachments/assets/d0ab880b-4b69-432f-9287-51fcc1bd02e1" />

---

### Task 5: Kerberos Ticket Caching & Time Synchronization Validation
> Validates Kerberos domain authentication ticket caching and Windows time synchronization between client machines and the domain controller host.

#### Figure 5.1: Executing `klist` to verify active cached Kerberos tickets upon domain login.
<img width="276" height="95" alt="Screenshot 2026-11-29 021931" src="https://github.com/user-attachments/assets/f4c36b20-42cc-4b96-a1ed-a8c695cef9c6" />

#### Figure 5.2: Querying time synchronization source using `w32tm /query /source` confirming `WIN-JVOPJL91UKL.corp.local` as the authoritative time source.
<img width="332" height="45" alt="Screenshot 2026-11-29 022019" src="https://github.com/user-attachments/assets/891710df-f879-4e69-9fae-1b163cfb0f25" />

---

## Conclusion
The lab successfully demonstrated the end-to-end setup and validation of an Active Directory domain environment (`corp.local`). All tasks—ranging from IP configuration, FSMO role verification, user and group object creation, domain-joining workstation connectivity, to Kerberos authentication and time synchronization—were executed and verified through screenshots and CLI commands.

---

## Skills Learned
* Active Directory Domain Services (AD DS) installation and forest hierarchy configuration.
* PowerShell administration for AD object querying, network configuration, and FSMO inspection.
* User, Group, and OU management according to administrative security best practices.
* DNS SRV record resolution and network diagnostics for Active Directory client integration.
* Troubleshooting Kerberos authentication and time synchronization in a Windows domain environment.
