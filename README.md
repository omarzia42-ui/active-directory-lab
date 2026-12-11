# active-directory-lab
CompTIA A+ Windows &amp; Active Directory Lab | Personal Project (2026) Built a virtualised environment via VirtualBox with Windows Server (AD DS) and Windows 10/11. Managed user lifecycles, OUs, GPOs, and NTFS permissions. Resolved simulated enterprise boot, driver, and network faults using Windows administrative tools; maintained SLAgrade ticket logs
# CompTIA A+ Windows & Active Directory Lab – Personal Project (2026)

## 📌 Project Overview
This project showcases the implementation, configuration, and management of a virtualized enterprise infrastructure utilizing **Oracle VM VirtualBox**. It demonstrates hands-on technical proficiency aligned with **CompTIA A+ objectives**, including Windows Server deployment, Active Directory Domain Services (AD DS) management, Group Policy engineering, and rigorous enterprise helpdesk troubleshooting.

---

## 🛠️ Tech Stack & Utilities Used
* **Hypervisor:** Oracle VM VirtualBox (Type-2 Hypervisor)
* **Operating Systems:** Windows Server 2022, Windows 10/11 Enterprise
* **Directory Services:** Active Directory Domain Services (AD DS), DNS, DHCP
* **Administrative Tools:** Group Policy Management (GPMC), Event Viewer, Registry Editor, Task Manager, Sysinternals, Command Line (CMD/PowerShell)

---

## 🗺️ Network & Infrastructure Architecture
* **Domain Controller:** `DC-SERVER-01` (IP: `10.0.2.10`, Domain: `mydomain.local`)
* **Client Environment:** `WIN-CLIENT-01` (DHCP assigned via internal network)
* **Network Mode:** Internal Network (Isolated Lab) + NAT (via secondary adapter for Internet access)

---

## 📂 Detailed Lab Documentation

### 💻 1. Virtualization & Provisioning
* **Deployment:** Created VMs using clean evaluation ISOs. Allocated 4GB RAM/2 vCPUs for Server and 2GB RAM for Client.
* **Network Isolation:** Structured dual-network interface cards (NICs) on the Domain Controller to safely bridge internet access to the isolated internal LAN.
* 📖 [Read Full Setup Guide](Documentation/01-virtualization-setup.md)

### 🏢 2. Active Directory Services & Lifecycle Management
* **Domain Setup:** Promoted Server to a Domain Controller and initialized a new forest.
* **User Management:** Designed an Organizational Unit (OU) structure mimicking a real corporate hierarchy (e.g., HR, IT, Finance). Simulated employee lifecycle tasks: creating users, bulk onboarding, and password resets.
* **Security & Control:** Authored Group Policy Objects (GPOs) to restrict Control Panel access and map shared network drives. Enforced granular NTFS folder permissions to prevent unauthorized data access.
* 📖 [Read Active Directory Guide](Documentation/02-active-directory-config.md)

### 🧰 3. Helpdesk Simulation & Enterprise Troubleshooting
* **Scenario A (Boot Failures):** Diagnosed a simulated BSOD (Blue Screen of Death) loop by booting into WinRE and repairing corrupted system files via `sfc /scannow` and `chkdsk`.
* **Scenario B (Network Faults):** Resolved client connectivity drops using `ipconfig /release`, `/renew`, and validating DNS server configurations.
* **Scenario C (Registry/Drivers):** Rolled back conflicting device drivers and cleaned up lingering software entries using Registry Editor (`regedit`).
* 📖 [Read Helpdesk Ticket & Logs](Documentation/03-helpdesk-troubleshooting.md)

---

## 📈 Professional SLA & Helpdesk Documentation
All issues were logged inside mock helpdesk ticketing sheets tracking **Severity Level, Impact, Root-Cause Analysis (RCA), and Resolution Steps** to maintain industry SLA compliance.

### Sample Ticket Summary:
| Ticket ID | Issue Description | Severity | Resolution Summary | Status |
| :--- | :--- | :--- | :--- | :--- |
| HD-2026-01 | User "J. Doe" cannot log into network drive | Medium | Fixed mapping path in GPO & verified NTFS permissions. | **Resolved** |
| HD-2026-02 | Client PC experiencing network connectivity drops | High | Rectified static DNS entry on client to point to DC. | **Resolved** |

---

## 📸 Key Visuals
*Add impactful screenshots here to prove your work!*
![Active Directory OU Structure](Screenshots/active_directory/ou_structure.png)
![Group Policy Configuration](Screenshots/active_directory/gpo_rules.png)
