# 🏢 Enterprise Network Design and Implementation

A simulated enterprise network built using **Cisco Packet Tracer**, featuring three departments, VLAN segmentation, trunk links, and inter-VLAN routing.

## 📌 Project Overview

This project demonstrates the design and implementation of a small enterprise network for an organization with three departments:

- Human Resources (HR)
- Information Technology (IT)
- Finance

Each department has its own VLAN and IP subnet. A central router enables communication between departments through router-on-a-stick configuration.

## 🏗️ Network Architecture

**Network components:**

- 1 Cisco 1941 Router
- 1 Core Cisco 2960 Switch
- 3 Department Cisco 2960 Switches
- 15 PCs (5 per department)

## 🌐 VLAN and IP Addressing

| Department | VLAN ID | Network | Default Gateway |
|---|---:|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Finance | 30 | 192.168.30.0/24 | 192.168.30.1 |

## ⚙️ Technologies and Concepts

- Cisco Packet Tracer
- Virtual LANs (VLANs)
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- IPv4 Addressing and Subnetting
- Network Connectivity Testing

## 🧪 Connectivity Testing

Connectivity was tested using the `ping` command.

**HR to IT:**
- Destination: `192.168.20.11`
- Packets received: 4/4
- Packet loss: 0%

**HR to Finance:**
- Destination: `192.168.30.11`
- Packets received: 4/4
- Packet loss: 0%

Both tests confirmed successful communication between departments.

## 📸 Project Screenshots

### Network Topology
![Enterprise Network Topology](network-topology.PNG)

### Connectivity Test Results
![Inter-VLAN Connectivity Test](inter-vlan-connectivity.png)

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Designing a multi-department enterprise network.
- Creating and assigning VLANs.
- Configuring access and trunk ports.
- Implementing inter-VLAN routing.
- Assigning static IPv4 addresses and default gateways.
- Testing and verifying network connectivity.

## 🛠️ How to Open the Project

1. Download `enterprise-network-design.pkt` from this repository.
2. Open Cisco Packet Tracer.
3. Select **File → Open**.
4. Choose the downloaded `.pkt` file.

---

**Project Type:** Networking Lab  
**Tool:** Cisco Packet Tracer  
**Status:** Completed
