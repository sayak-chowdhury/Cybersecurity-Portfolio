# 🛡️ My Cybersecurity Lab Portfolio

Welcome to my portfolio! This repository tracks my practical journey into networking, Linux system administration, and offensive security. 

---

## Capstone Projects
* **[Next project](./02_Capstones/next-project.md)** - *Coming Soon*
    * **Focus:** ......
---

## Mini-Projects/Labs

### Linux
* **[Linux Log Analysis & Backup Procedures](./03_Mini-Labs/Linux/Linux-System-Administration-and-Log-Analysis-Mini-Project.md)**
    * **Tools:** WSL2 Ubuntu, Grep, Tar, SHA-256, Chmod
    * **Focus:** Practical file system hierarchy control, pattern filtration for authentication logs, verifying cryptographic data integrity, and configuring secure storage permissions.

### Bash-Scripting
* **[Mini Project 1: Automated Recon Framework](./03_Mini-Labs/Bash-Scripting/automated_recon.sh)**
  * **Tools:** Bash, Dig, Curl, Ping
  * **Focus:** Interactive shell tool for multi-vector target discovery, structured reporting, and automated archive generation.

### Networking
 * **[Secure Enterprise Network Architecture & Extended ACL Implementation](./03_Mini-Labs/Networking/Cisco-Packet-Tracer)**
   * **Tools:** Cisco Packet Tracer
   * **Focus:** Designing Router-on-a-Stick inter-VLAN routing, enforcing Extended ACLs for departmental isolation, and resolving access policy evaluation order.
* **[Full Lifecycle Web Session & Deep Packet Inspection (TLS 1.3 / TCP / DNS Analysis)](./03_Mini-Labs/Networking/Wireshark/Web-Session-Analysis-Report.md)**
   * **Tools:** Wireshark
   * **Focus:** Analyzing DNS-over-TCP, TLS 1.3 Middlebox Compatibility, JA3/JA4 fingerprinting, and TCP retransmission mechanics across a complete session lifecycle.

### Batch-Scripting
* **[Automated Host Reconnaissance & Audit Archiving Toolkit](./03_Mini-Labs/Batch-scripting)**
  * **Tools:** Windows Batch / CMD
  * **Focus:** Developing an interactive menu-driven audit framework for host, account, network, process, and service enumeration, including automated timestamped reporting and ZIP archiving.


---

## 🧪 Playground (Single-Topic Analysis, topic or tool wise)

### 🦈 Wireshark
* **[DNS Traffic Analysis with Wireshark](./04_Playground/Wireshark/DNS-Traffic-Analysis.md)**
    * **Tools:** Wireshark
    * **Focus:** Capturing standard UDP traffic, analyzing A and CNAME record resolutions, and documenting the foundational security risks of cleartext protocols.
* **[TCP 3-Way Handshake Analysis with Wireshark](./04_Playground/Wireshark/TCP-Handshake-Analysis.md)**
  * **Tools:** Wireshark
  * **Focus:** Capturing web traffic, applying display filters, and inspecting SYN, SYN-ACK, and ACK flag sequences to analyze connection establishment.

### 🌐 Cisco Packet Tracer
* **[Multi-Router Static & Dynamic Routing Configuration](./04_Playground/Cisco-Packet-Tracer/Routing-Protocols.md)**
    * **Tools:** Cisco Packet Tracer
    * **Focus:** Comparing Static routing architectures against dynamic protocols (RIPv2 and OSPF), analyzing IOS command-line outputs, routing table predictions, wildcard mask logic, and Equal-Cost Multi-Path (ECMP) identification.
* **[ACL Firewall Simulation & Traffic Segmentation](./04_Playground/Cisco-Packet-Tracer/ACL-Firewall-Lab.md)**
    * **Tools:** Cisco Packet Tracer
    * **Focus:** Implementing Extended Access Control Lists (ACLs) to enforce network policy, blocking unauthorized traffic from Guest networks to sensitive Admin Servers, and verifying matches via IOS output commands.
* **[DHCP Service Configuration & DORA Process Analysis](./04_Playground/Cisco-Packet-Tracer/DHCP-Lab-Report.md)**
   * **Tools:** Cisco Packet Tracer
   * **Focus:** Configuring GUI and router CLI-based DHCP pools, inspecting PDU layers, and analyzing the full DORA handshake sequence.
* **[VLAN Configuration & Network Traffic Segmentation](./04_Playground/Cisco-Packet-Tracer/VLAN-Configuration-Lab.md)**
   * **Tools:** Cisco Packet Tracer
   * **Focus:** Configuring VLANs (HR, IT, Guest) and switch access ports, implementing subnet isolation, and verifying traffic segmentation via ICMP testing.
* **[Attack Simulation & Port Mirroring (SPAN) Analysis](./04_Playground/Cisco-Packet-Tracer/Network-Attack-Traffic-Analysis.md)**
   * **Tools:** Cisco Packet Tracer
   * **Focus:** Simulating ICMP and TFTP traffic generation, configuring SPAN port mirroring on switch interfaces, and sniffing mirrored packet headers.
 
### 🐚 Bash-Scripts
* **[Automated System Information Gathering Script (Phase-1)](./04_Playground/Bash-Scripts/recon.sh(phase-1))**
  * **Tools:** Bash
  * **Focus:** Automating basic system reconnaissance by fetching OS information, currently logged-in users, and system uptime.
* **[Automated Output Directory & Conditional Validation Script (Phase-2)](./04_Playground/Bash-Scripts/phase-2.sh)**
  * **Tools:** Bash
  * **Focus:** Validating execution conditions using if-else logic, dynamically creating output directories, and automatically storing script results.
* **[Conditional Decision Making Script (Phase-3)](./04_Playground/Bash-Scripts/phase-3.sh)**
  * **Tools:** Bash
  * **Focus:** Implementing conditional logic and decision-making flow using `if-else` statements.
* **[Loop Iteration & Target Log Processing Script (Phase-4)](./04_Playground/Bash-Scripts/Phase-4/phase-4.sh)**
  * **Tools:** Bash
  * **Focus:** Practicing `for` and `while` loop structures to iterate over target files and manage scan logs.
* **[Automated File Handling Script (Phase-5)](./04_Playground/Bash-Scripts/phase-5.sh)**
  * **Tools:** Bash
  * **Focus:** Performing basic file handling operations, file manipulations, and directory management via script.
* **[Pentesting Asset Extraction Script](./04_Playground/Bash-Scripts/Phase-6/phase-6.sh)**
  * **Tools:** Bash
  * **Focus:** Extracting pentesting assets and key data points from target scan results using text-processing tools.
* **[Reusable Bash Functions Script](./04_Playground/Bash-Scripts/phase-7.sh)**
  * **Tools:** Bash
  * **Focus:** Defining and executing modular, reusable functions within shell scripts to structure code effectively.
* **[CLI Flag Parsing & Argument Handling Script](./04_Playground/Bash-Scripts/phase-8.sh)**
  * **Tools:** Bash
  * **Focus:** Parsing command-line flags and positional arguments using the native `getopts` built-in tool.
* **[Networking Automation Script](./04_Playground/Bash-Scripts/phase-9.sh)**
  * **Tools:** Bash
  * **Focus:** Automating network reconnaissance and connectivity tasks against target domains or IP addresses.
* **[Automated Web Enumeration Script](./04_Playground/Bash-Scripts/phase-10.sh)**
  * **Tools:** Bash
  * **Focus:** Automating web-based reconnaissance, target surface discovery, and endpoint enumeration against domains or URLs.
* **[Automated Backup Task Script](./04_Playground/Bash-Scripts/Phase-11)**
  * **Tools:** Bash, crontab
  * **Focus:** Automating routine data backup operations, directory archiving, and backup storage management.

### 🪟 Windows CMD
* **[Windows CMD Reconnaissance & Environment Inspection](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-1.md)**
  * **Tools:** Windows CMD
  * **Focus:** Gathering local OS information, inspecting user privileges and environment variables, and managing directory structures via Windows CLI.
* **[Windows CLI File & Directory Management Operations](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-2.md)**
  * **Tools:** Windows CMD
  * **Focus:** Practicing file creation, redirection, movement, recursive searching with bare format switches, and directory backup via `xcopy`.
* **[Local System Reconnaissance & Privilege Enumeration](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-3.md)**
  * **Tools:** Windows CMD
  * **Focus:** Inspecting active user security identifiers (SIDs), enumerating local accounts and administrative group memberships, and auditing system environment variables.
* **[Windows Local Process Enumeration & Service Mapping](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-4.md)**
  * **Tools:** Windows CMD
  * **Focus:** Inspecting active processes and user contexts (`tasklist /v`), mapping core binaries to Windows services (`/svc`), and filtering processes using `findstr` and PID criteria (`/fi`).
* **[Windows Network Reconnaissance & Port-to-Process Correlation](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-5.md)**
  * **Tools:** Windows CMD
  * **Focus:** Inspecting network configurations (`ipconfig /all`) and routing tables (`route print`), auditing listening sockets with `netstat -ano`, and correlating active PIDs directly to services using `tasklist /svc`.
* **[Windows Network Connectivity Testing & DNS Enumeration](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-6.md)**
  * **Tools:** Windows CMD
  * **Focus:** Assessing host reachability and MTU fragmentation limits using `ping`, and performing forward, MX, and NS record queries via interactive and non-interactive `nslookup`.
* **[Windows Service Management & Configuration Auditing](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-7.md)**
  * **Tools:** Windows CMD
  * **Focus:** Querying service states and configurations (`sc query`, `sc qc`), inspecting running services (`net start`), managing lifecycle controls (`net stop`/`start`), and filtering outputs with `findstr`.
* **[Windows Text Searching & Log Analysis (`findstr` & `find`)](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-8.md)**
  * **Tools:** Windows CMD
  * **Focus:** Performing exact and case-insensitive string filtering, executing recursive log searches across directories (`findstr /s /i`), and aggregating match metrics via command piping and the `find` utility.
* **[Windows CLI I/O Redirection & Error Stream Handling](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-9.md)**
  * **Tools:** Windows CMD
  * **Focus:** Demonstrating stdout overwriting/appending (`>`, `>>`), stdin redirection (`<`), command piping (`|`), and stderr stream logging (`2>`, `2>>`).
* **[Automated Windows Reconnaissance Batch Script](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-10)**
  * **Tools:** Windows Batch / CMD
  * **Focus:** Automating host discovery (`whoami`, `hostname`), network interface checks (`ipconfig`), and active process enumeration (`tasklist`) via a native `.bat` script.
* **[Dynamic Parameterization in Windows Batch Scripting](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-11)**
  * **Tools:** Windows Batch / CMD
  * **Focus:** Transitioning from hardcoded script variables to dynamic positional parameters (`%1`) and evaluating missing argument error handling during network connectivity tests.
* **[Automated Host Availability & Exit Code Evaluation](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-12)**
  * **Tools:** Windows Batch / CMD
  * **Focus:** Performing automated host discovery, stream redirection (`> nul 2>&1`), and evaluating network connectivity state (`UP`/`DOWN`) via `%errorlevel%` conditional branching.
* **[Multi-Target Availability Checks via FOR Loops](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-13)**
  * **Tools:** Windows Batch / CMD
  * **Focus:** Parsing target files using `FOR /F` loops, leveraging delayed variable expansion (`setlocal enabledelayedexpansion`), and evaluating execution return codes (`!errorlevel!`) for batch host discovery.
* **[Automated Reconnaissance Scheduling via Task Scheduler (`schtasks`)](./04_Playground/Windows-Command-Prompt/CMD-Pentesting-Practice-Phase-14)**
  * **Tools:** Windows Batch / CMD, schtasks, PowerShell
  * **Focus:** Automating host discovery telemetry collection into timestamped reports and configuring daily automated execution routines using Windows Task Scheduler (`schtasks`).

### Windows Active Directory
* **[Active Directory Domain Setup, FSMO Verification & Client Integration](./04_Playground/Windows-Active-Directory/AD-Lab1-Report.md)**
  * **Tools:** Windows Server 2022, Windows 10 Enterprise, PowerShell, ADUC, VirtualBox
  * **Focus:** Deploying an Active Directory forest (`corp.local`), verifying FSMO role placements, provisioning OUs, security groups, and domain accounts, joining client workstations via DNS SRV verification, and validating Kerberos authentication (`klist`) and time synchronization (`w32tm`).
* **[Active Directory Administration, Database Inspection & Security Auditing](./04_Playground/Windows-Active-Directory/AD-Lab2-Report.md)**
  * **Tools:** Windows PowerShell, ADUC, Group Policy Management Editor, Windows Event Viewer, MMC (`schmmgt.dll`)
  * **Focus:** Inspecting NTDS database and SYSVOL shares, auditing privileged group memberships and GPO user rights, analyzing Directory Service/DNS event logs, inspecting Kerberos TGS encryption, registering the AD Schema snap-in, and executing saved LDAP audit queries.

---

## Certificates
* **[IICT AI-Readiness Certificate](./Certificates/SayakChowdhury-IICT-AI-Readiness-Certificate.pdf)**

* **[Deloitte Cyber-Security Job-Simulation Certificate](./Certificates/SayakChowdhury_Deloitte_CyberSecurity_Certificate.pdf)**

* **[Google Prompting Essentials Certificate](./Certificates/SayakChowdhury_GooglePromptingEssentials.pdf)**

* **[Google AI Essentials Certificate](./Certificates/SayakChowdhury_GoogleAIEssentials.pdf)**

* **[LearnTube Cyber-Security Assessment Certificate](./Certificates/SayakChowdhury_LearnTube_CyberSecurity_Assessment_Certificate.pdf)**

* **[Effective Communication Certificate](./Certificates/SayakChowdhury_Effective_Communication.pdf)**

* **[Project Management Certificate](./Certificates/SayakChowdhury_Project_Management.pdf)**
