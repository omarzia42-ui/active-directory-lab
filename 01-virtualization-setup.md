# Phase 1: Hypervisor Provisioning & Advanced Network Architecture

This document details the configuration of the virtualized sandboxed infrastructure using Oracle VM VirtualBox. The primary goal is to isolate the enterprise testing environment from the host network while maintaining conditional internet routing for system updates.

## 🖥️ Hypervisor Provisioning Specifications

Two Virtual Machines (VMs) were provisioned using clean Windows Evaluation ISOs with the following optimized hardware allocations:

| Virtual Machine | Operating System | Base Memory (RAM) | Processors (vCPU) | Storage Allocation |
| :--- | :--- | :--- | :--- | :--- |
| **DC-SERVER-01** | Windows Server 2022 | 4096 MB (4 GB) | 2 vCPUs | 50 GB (VDI, Dynamically Allocated) |
| **WIN-CLIENT-01** | Windows 10/11 Enterprise | 2048 MB (2 GB) | 1 vCPU | 40 GB (VDI, Dynamically Allocated) |

---

## 🌐 Network Architecture: NAT vs. Internal Network

To simulate an authentic enterprise perimeter, a strict segmentation strategy was enforced. The lab relies on two primary hypervisor network modes:

1. **NAT (Network Address Translation):** Used strictly on the Domain Controller to reach the external internet via the host machine's NIC. This prevents the VM from being visible to other physical devices on the home network.
2. **Internal Network (`intnet`):** An isolated virtual switch created inside VirtualBox. Machines on this network can only communicate with each other. This is used to build our private corporate LAN.

### 🗺️ Logical Network Topology

```text
       [ External Internet ]
                 │
                 ▼ (NAT Mode)
      ┌──────────────────────┐
      │     DC-SERVER-01     │ ◄─── (Acts as the Gateway/DNS/DHCP)
      └──────────────────────┘
                 │
                 ▼ (Internal Network Mode: "intnet")
      ┌──────────────────────┐
      │    WIN-CLIENT-01     │ ◄─── (Obtains IP automatically from DC)
      └──────────────────────┘
```

---

## 🛠️ Step-by-Step Configuration in VirtualBox

### 1. Domain Controller (`DC-SERVER-01`) Dual-NIC Setup
The Domain Controller requires two separate network adapters to act as the bridge between our private LAN and the internet.

1. Open VirtualBox, select **DC-SERVER-01**, and click **Settings**.
2. Navigate to the **Network** tab on the left menu.
3. **Configure Adapter 1 (Internet Access):**
   * Check **Enable Network Adapter**.
   * Set *Attached to:* to **NAT**.
4. **Configure Adapter 2 (Private Corporate LAN):**
   * Click the **Adapter 2** tab.
   * Check **Enable Network Adapter**.
   * Set *Attached to:* to **Internal Network**.
   * Name the network: `intnet` (this acts as your virtual switch).
   * Expand the **Advanced** drop-down and ensure *Promiscuous Mode* is set to **Allow All**.

### 2. Windows Client (`WIN-CLIENT-01`) Isolated Setup
The client workstation must be fully contained within the private network to ensure all traffic routes exclusively through the Domain Controller.

1. Select **WIN-CLIENT-01** and click **Settings**.
2. Navigate to the **Network** tab.
3. **Configure Adapter 1 (Private Corporate LAN Only):**
   * Check **Enable Network Adapter**.
   * Set *Attached to:* to **Internal Network**.
   * Ensure the name explicitly matches the server: `intnet`.
   * Under **Advanced**, change *Promiscuous Mode* to **Allow All**.
4. **Disable all other Adapters:** Ensure Adapters 2, 3, and 4 are unchecked.

---

## 🔍 Validation & Verification Steps
Once the operating systems are fully booted, the configuration will be verified using the following administrative checks:

* **DC-SERVER-01 IP Verification:** Running `ipconfig /all` in PowerShell should display two network interfaces—one with a DHCP lease from VirtualBox (typically `10.0.2.x` for the NAT adapter) and one unconfigured or statically assigned interface waiting for Active Directory setup.
* **Network Isolation Test:** Pinging an external address (e.g., `ping 8.8.8.8`) from the Client VM must fail initially, proving that it is safely locked inside the sandbox and completely disconnected from the internet until the Domain Controller is configured to route traffic.
