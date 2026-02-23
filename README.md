# Bare-Metal Cyber Range: Proxmox Virtualization Environment

## Project Overview

This project aims to build a local, virtualized penetration testing lab (Cyber Range) utilizing repurposed enterprise-grade hardware (iMac 2011, Intel Core i5/i7).

The environment runs on **Proxmox VE (Type-1 Hypervisor)** to simulate realistic Red Team/Blue Team attack and defense scenarios. This infrastructure is entirely self-hosted and does not rely on cloud services, intentionally designed to strengthen hands-on experience with the physical network layer, virtual switches (vSwitch), and **Network Segmentation**.

---

## Network Topology - Phase 1

The current architecture utilizes **Bridged Mode** to facilitate initial package updates and environment deployment.

graph TD
  isp["Campus ISP<br/>Internet"] -->|Wall Jack| sw["TP-Link TL-SG105 Switch"]

  subgraph Physical_Layer["Physical Layer"]
    sw -->|Ethernet| desktop["Windows Desktop"]
    sw -->|Ethernet| imac["iMac Server<br/>(Proxmox Host)"]
  end

  subgraph Proxmox_Virtual_Environment["Proxmox Virtual Environment"]
    imac -->|vmbr0 Bridge| kali["Kali Linux<br/>(Attacker)"]
    imac -->|vmbr0 Bridge| ubuntu["Ubuntu Server<br/>(Target)"]
  end

  style desktop fill:#f9f,stroke:#333,stroke-width:2px
  style imac fill:#bbf,stroke:#333,stroke-width:2px
---

## Troubleshooting Log

During the initial deployment phase, a critical network layer conflict prevented access to the management interface. Below is the detailed incident and resolution report.

### Incident Description

**Symptom:** The Proxmox server was configured with a static IP (`192.168.100.200`), but the control Desktop could not access the Web GUI (Port `8006`). Ping tests returned **"Destination Host Unreachable"** (100% Packet Loss).

**Root Cause:**

- **IP Conflict:** The Desktop's Ethernet adapter (Killer E2400) was set to DHCP, automatically leasing a public-facing building IP (`100.70.x.x`) from the upstream ISP.
- **Subnet Mismatch:** The server resided in a Private Subnet (`192.168.100.0/24`), while the Desktop was on a Public Subnet, resulting in a Layer 3 routing failure.

### Resolution

To establish connectivity without triggering campus network security alerts, the following fixes were implemented:

- **Physical Isolation Verification:** Leveraged a TP-Link Switch to establish an independent Layer 2 broadcast domain.
- **Static IP Enforcement:** Forcibly configured the Desktop's IPv4 settings to a static IP of `192.168.100.10` with a `255.255.255.0` subnet mask.
- **Dual-Homing:** Configured the Desktop to simultaneously utilize Wi-Fi (for Internet access) and Ethernet (for Lab access), successfully achieving Out-of-Band (OOB) Management.

---

## Configuration

### Hardware Specifications

- **Host:** iMac (Mid-2011)
- **CPU:** Intel Core i5/i7 (Sandy Bridge)
- **RAM:** 16GB DDR3
- **Storage:** 1TB HDD
- **Network:** TP-Link 5-Port Gigabit Unmanaged Switch

### Virtual Machines

| VM ID | OS | Role | Specs | Status |
|---:|---|---|---|---|
| 100 | Kali Linux 2024.x | Red Team / Attacker | 2 vCPU, 4GB RAM | 🟢 Active |
| 101 | Ubuntu Server 24.04 | Blue Team / Target | 1 vCPU, 2GB RAM | 🟢 Active |

---

## Roadmap

- [ ] **Phase 2:** Implement Network Air-Gapping. Create an internal virtual switch (`vmbr1`) and disconnect the cyber range from the external internet to comply with OPSEC (Operations Security) standards.
- [ ] **Phase 3:** Deploy Dockerized vulnerable environments (e.g., DVWA, OWASP Juice Shop) on the target machine.
- [ ] **Phase 4:** Develop and execute automated attack/reconnaissance scripts (Python/Bash).
