# Three-Tier Hierarchical Network Design Project

## 🌐 1. Network Topology Diagram
![Network Topology](Three-Tier-Hierarchical-Model.png)

---

## 📝 2. Project Overview
This repository contains the complete configuration backups for a secure, resilient, and fully redundant **Three-Tier Hierarchical Enterprise Network Architecture** simulated inside **EVE-NG**. 

The infrastructure spans three physical floors with separate organizational domains, facilitating structured inter-VLAN routing, dynamic multi-area path selection, perimeter security boundaries, and automated endpoint addressing.

### 🚀 Advanced Engineering Features Implemented:
* **Hierarchical Infrastructure Topology:** Access, Distribution (Cisco Multi-Layer Switches), and Core network layers to containerize local traffic domains.
* **Centralized Automated Addressing:** Active Linux DHCP Server node dynamically deploying structural parameters via standard DORA allocation.
* **Dynamic Core Routing Convergence:** Multi-area **OSPF v2** configurations facilitating fast failure recovery boundaries over distributed infrastructure linkages.
* **Dynamic Perimeter NAT Translation:** Enterprise Port Address Translation (NAT Overload) explicitly reinforced via advanced IP Access Control Lists (ACLs) to regulate external transit paths securely.
* **Terminal Hardening and Management:** Regulated terminal access sessions over Secure Shell (**SSH**) with conditional user line authentication and customized operational banners.

---

## 📊 3. Subnetting & VLAN Architecture
The network deployment leverages precise classless boundary schemes mapped to isolate distinct departmental domains:

| Department / Location | VLAN ID | Subnet Mask | Default Gateway | Primary Gateway Node |
| :--- | :---: | :--- | :--- | :--- |
| **Sales Dept (First Floor)** | VLAN 10 | `172.16.1.0/25` | `172.16.1.1` | MLS Layer 3 SVI / Redundant Path |
| **HR Dept (First Floor)** | VLAN 20 | `172.16.1.128/25` | `172.16.1.129` | MLS Layer 3 SVI / Redundant Path |
| **Finance Dept (Second Floor)** | VLAN 30 | `172.16.2.0/25` | `172.16.2.1` | MLS Layer 3 SVI / Redundant Path |
| **Admin Dept (Second Floor)** | VLAN 40 | `172.16.2.128/25` | `172.16.2.129` | MLS Layer 3 SVI / Redundant Path |
| **ICT Dept (Third Floor)** | VLAN 50 | `172.16.3.0/25` | `172.16.3.1` | MLS Layer 3 SVI / Redundant Path |
| **Server Dept (Third Floor)** | VLAN 60 | `172.16.3.128/25` | `172.16.3.129` | Centralized Infrastructure Host |

---

## 🔍 4. Validation Metrics & Testing
End-to-end multi-segment loop communication verified successfully. Distributed client host instances successfully execute full automated DHCP handshakes and maintain stable ICMP echo response sequences out to global internet testing addresses (`8.8.8.8`) through active translated boundary paths.

### 💻 Connectivity Test Screenshot:
![VPC Ping and DHCP Test](VPC ping.png)
