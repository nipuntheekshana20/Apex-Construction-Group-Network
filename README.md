
# 🏢 Apex Construction Group
## Enterprise Multi-Site Network Infrastructure

<p align="center">
  <strong>Design • Configuration • Implementation • Testing</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco" />
  <img src="https://img.shields.io/badge/Routing-OSPF-green" />
  <img src="https://img.shields.io/badge/Security-ACL%20%7C%20SSH-red" />
  <img src="https://img.shields.io/badge/Network-Enterprise-orange" />
</p>

---

## 📌 Project Overview

The **Apex Construction Group Enterprise Network Infrastructure** is a scalable, secure, and efficient multi-site network designed and simulated using **Cisco Packet Tracer**.

The project connects three geographical locations:

- 🏢 Colombo – Head Office
- 🏢 Kandy – Branch Office
- 🏢 Galle – Branch Office

The infrastructure is designed to provide reliable communication between all three sites while maintaining network segmentation, security, and centralized resource accessibility.

The network uses **VLAN segmentation, Inter-VLAN Routing, and OSPF dynamic routing** to achieve efficient communication across the enterprise environment.

---

## 🎯 Project Objectives

- Design a scalable three-site enterprise network.
- Implement VLAN-based network segmentation.
- Enable communication between different VLANs.
- Establish dynamic routing between branch offices.
- Provide automated IP address allocation using DHCP.
- Implement security policies using Access Control Lists.
- Secure network devices through SSH and Port Security.
- Provide isolated and secure Guest Wi-Fi access.

---

## 🛠️ Technologies & Implementation

| Technology | Implementation |
|---|---|
| Cisco Packet Tracer | Network simulation |
| VLANs | Department-based segmentation |
| 802.1Q Trunking | VLAN communication across switches |
| Layer 3 Switching | Inter-VLAN routing using SVIs |
| OSPF (Area 0) | Dynamic routing between sites |
| DHCP | Automatic IP allocation |
| Extended ACL | Network access control |
| WPA2-PSK | Guest Wi-Fi security |
| Port Security | Sticky MAC address security |
| SSH | Secure remote device management |

---

## 🗺️ Network Topology

The following diagram illustrates the three-site enterprise network architecture.

<p align="center">
  <img src="topology.png" alt="Apex Construction Group Network Topology" width="100%">
</p>

---

## 📊 IP Addressing Plan

### Colombo – Head Office

| VLAN | Department | Network Address | Default Gateway |
|---|---|---|---|
| 10 | Management | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Engineering | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Procurement | 192.168.30.0/24 | 192.168.30.1 |
| 60 | Server Farm | 192.168.60.0/24 | 192.168.60.1 |
| 70 | Guest Wi-Fi | 192.168.70.0/24 | 192.168.70.1 |

### Branch Offices

| Location | VLAN | Network Address | Default Gateway |
|---|---|---|---|
| Kandy | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Galle | 50 | 192.168.50.0/24 | 192.168.50.1 |

---

## 🔐 Network Security Implementation

Security is an important part of this enterprise network design.

Implemented security features include:

- **Extended ACLs:** Restrict unauthorized communication between departments.
- **Port Security:** Restrict unauthorized devices using Sticky MAC.
- **SSH:** Provide secure remote access to network devices.
- **Guest Wi-Fi Isolation:** Separate guest wireless traffic from internal departments.
- **VLAN Segmentation:** Separate departments into individual broadcast domains.

Example security policy:

Engineering VLAN (VLAN 20) is restricted from accessing the Management VLAN (VLAN 10).

---

## 🌐 Routing & Network Services

### Inter-VLAN Routing
Configured on Cisco Layer 3 Multilayer Switches (3560) using Switched Virtual Interfaces (SVIs).

### Dynamic Routing
OSPF Single Area (Area 0) enables automatic route exchange between Colombo, Kandy, and Galle.

### DHCP Services
DHCP pools are configured on Layer 3 devices to automatically assign IP addresses to network clients.

### Wireless Connectivity
Guest wireless connectivity is configured using WPA2-PSK security.

---

## ✅ Testing & Verification

The following tests were performed to verify network functionality:

| Test | Verification | Result |
|---|---|---|
| Inter-VLAN Communication | ICMP Ping | Successful |
| OSPF Neighbors | Neighbor Adjacency | FULL |
| DHCP | Automatic IP Allocation | Verified |
| ACL Security | Restricted VLAN Access | Verified |
| SSH | Secure Remote Access | Verified |
| Port Security | Sticky MAC | Verified |

---

## 📁 Repository Structure

```text
Apex-Construction-Group/
│
├── README.md
│
├── Apex_Construction_Group_Network_Report.pkt
│
├── Configs/
│   ├── Colombo-Core-Switch.txt
│   ├── Kandy-Router.txt
│   ├── Galle-Router.txt
│   └── Switch-Configurations.txt
│
├── Images/
│   ├── topology.png
│   ├── ospf-verification.png
│   ├── vlan-verification.png
│   └── connectivity-tests.png
│
└── Documentation/
    └── Apex_Construction_Group_Network_Report.pdf
```

---

## 📚 Project Deliverables

- Cisco Packet Tracer simulation file.
- Network topology diagram.
- Device configuration files.
- IP addressing documentation.
- Network testing screenshots.
- Complete project report.

---

## 👨‍💻 Author

**Nipun Theekshana**

Network & System Administration | Networking Enthusiast

University of Vocational Technology

---

<p align="center">
  <strong>APEX CONSTRUCTION GROUP</strong><br>
  Enterprise Network Infrastructure Project
</p>
