# Phase 2: Active Directory Domain Services (AD DS) & User Lifecycle Management

This document outlines the step-by-step deployment of Active Directory Domain Services (AD DS), the logical structuring of the network environment via Organizational Units (OUs), the configuration of basic core networking services (DNS/DHCP), and the implementation of enterprise security controls using Group Policy Objects (GPOs) and NTFS permissions.

---

## 🛠️ Step 1: Static IP Configuration & Domain Controller Promotion

Before installing Active Directory, the Domain Controller's internal network adapter must be assigned a persistent static IP address to ensure stable DNS routing for client machines.

### 1. Assign Static IP to the Internal LAN Adapter
1. On **DC-SERVER-01**, open **Run** (`Win + R`), type `ncpa.cpl`, and hit Enter to open Network Connections.
2. Identify the network adapter bound to the **Internal Network** (double-check via `ipconfig` to ensure it is not the NAT adapter). Right-click it and select **Properties**.
3. Double-click **Internet Protocol Version 4 (TCP/IPv4)** and configure the following static values:
   * **IP Address:** `10.0.2.10`
   * **Subnet Mask:** `255.255.255.0`
   * **Default Gateway:** *Leave blank for now* (or configure routing via the NAT adapter if enabling internet access for clients).
   * **Preferred DNS Server:** `127.0.0.1` (Loopback address, pointing the server to itself for DNS resolution).
4. Click **OK** and apply changes.

### 2. Install AD DS and Promote Server
1. Launch **Server Manager**, click **Manage** in the top right, and select **Add Roles and Features**.
2. Advance through the wizard selecting **Role-based or feature-based installation**.
3. Under Server Roles, check **Active Directory Domain Services** and accept the required management tools. Click next and complete the installation.
4. Once installed, click the **Notifications Flag** at the top of Server Manager and select **Promote this server to a domain controller**.
5. In the Deployment Configuration deployment wizard:
   * Select **Add a new forest**.
   * Specify the Root Domain Name: `mydomain.local` (or your chosen lab domain).
   * Set a secure Directory Services Restore Mode (DSRM) password.
   * Accept all remaining defaults, let the prerequisites check pass, and click **Install**. The server will automatically reboot.

---

## 🏢 Step 2: Designing the Organizational Unit (OU) & Corporate Structure

With the domain online, an industry-standard logical structure was built using **Active Directory Users and Computers** (`dsa.msc`) to organize company resources and apply policies effectively.

```text
mydomain.local (Root Domain)
└── 🏢 Corporate-HQ (Root OU)
    ├── 👥 Security Groups (OU)
    ├── 🖥️ Workstations (OU)
    ├── 💼 Departments (OU)
    │   ├── 📈 Finance (OU)
    │   ├── 🤝 HR (OU)
    │   └── 💻 IT (OU)
    └── 👥 Service Accounts (OU)
```

### 👥 User Provisioning and Bulk Onboarding
To simulate realistic lifecycle scenarios, administrative accounts and standard staff user accounts were provisioned within their respective departmental OUs. 
* *Lifecycle Drill:* Account creation, naming standard enforcement (`firstinitial.lastname`), temporary password assignment, and marking accounts with **"User must change password at next logon"** to preserve security compliance.

---

## 🛜 Step 3: DHCP Scope & Automated Client Network Provisioning

To eliminate manual network tracking, the **DHCP Server Role** was installed on the Domain Controller to dynamically lease IP configurations to client workstations joining the private internal LAN.

1. In Server Manager, add the **DHCP Server** role.
2. Open the **DHCP Management Tool** (`dhcpmgmt.msc`), expand your server, right-click **IPv4**, and select **New Scope**.
3. Configure the scope settings:
   * **Name:** `Corporate-LAN-Pool`
   * **IP Address Range:** Start IP: `10.0.2.50` to End IP: `10.0.2.150`
   * **Subnet Mask:** `255.255.255.0`
4. Add **DHCP Options** to configure client routing automatically:
   * **Router (Default Gateway):** `10.0.2.10`
   * **DNS Server:** `10.0.2.10` (Directing clients straight to our Domain Controller)
5. Activate the scope. 
6. *Client Join Verification:* Boot **WIN-CLIENT-01**, change its adapter settings to obtain an IP address automatically, and run `ipconfig /renew`. It will successfully pull an IP from the scope and register the connection.

---

## 🔐 Step 4: Engineering Group Policy Objects (GPOs)

To establish an enforced baseline security posture, corporate policies were engineered within the **Group Policy Management Console** (`gpmc.msc`) and linked to the `Corporate-HQ` OU hierarchy.

| Policy Name | Target OU | Technical Path / Configuration Details | Security Goal |
| :--- | :--- | :--- | :--- |
| **Enforce-Screen-Lock** | Workstations | `Computer Config -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options -> Interactive Logon: Machine inactivity limit` set to **900 seconds**. | Prevents unauthorized physical access to unattended endpoints. |
| **Restrict-Control-Panel** | Departments | `User Config -> Policies -> Administrative Templates -> Control Panel -> Prohibit access to Control Panel and PC settings` set to **Enabled**. | Minimizes user configuration drift and prevents accidental system modifications. |
| **Deploy-Network-Drive** | Departments | `User Config -> Preferences -> Windows Settings -> Drive Maps` -> Map drive letter `S:` to `\\DC-SERVER-01\CompanyShare`. | Provides streamlined, centralized file system paths for company data. |

---

## 📂 Step 5: Data Security & NTFS Folder Permissions

A centralized network storage directory (`C:\CompanyShare`) was initialized on the server file system to demonstrate robust data separation across administrative lines using discretionary access control lists (DACLs).

1. Built folders for specific departments: `C:\CompanyShare\Finance` and `C:\CompanyShare\HR`.
2. Right-clicked the target directory -> **Properties** -> **Security** -> **Advanced**.
3. **Disabled Inheritance** to cut off standard default group permissions and explicitly removed the local "Users" group.
4. Added granular access rules matching Active Directory Security Groups:

```text
📁 CompanyShare\HR
 ├── 👥 SG_HR_Department  ---> Read, Write, Modify (Full Access)
 └── 👥 SG_Finance_Dept   ---> No Access (Inherited Explicit Deny)

📁 CompanyShare\Finance
 ├── 👥 SG_Finance_Dept   ---> Read, Write, Modify (Full Access)
 └── 👥 SG_HR_Department  ---> No Access (Inherited Explicit Deny)
```
5. Verified configurations on the client workstation by logging in as various users; departmental restrictions effectively blocked cross-department folder navigation while validating access for authorized personnel.
