# 🩸 Secure Blood Bank Network Simulation (Cisco Packet Tracer)

## 📌 Project Overview

This project presents a **secure blood bank management network simulation** developed using Cisco Packet Tracer. The system is designed to improve communication, security, and efficiency in healthcare environments by implementing **VLAN-based network segmentation, inter-VLAN routing, and Access Control Lists (ACLs)**.

The network connects different departments such as **Admin, Donor, Lab, Storage, and Server**, ensuring controlled and secure data flow between them.

---

## 🎯 Objectives

* To design a **secure healthcare network architecture**
* To implement **VLAN segmentation** for department isolation
* To enable **inter-VLAN communication using router-on-a-stick**
* To apply **ACLs for restricting unauthorized access**
* To simulate real-world **blood bank operations**

---

## 🏗️ System Architecture

The system uses a **router-on-a-stick topology** where:

* A single router handles routing between VLANs
* Switches are connected using trunk links (802.1Q)
* Each department is assigned a separate VLAN and subnet
---

## 🌐 VLAN Configuration

| VLAN ID | Department | IP Range        |
| ------- | ---------- | --------------- |
| 10      | Admin      | 192.168.10.0/24 |
| 20      | Donor      | 192.168.20.0/24 |
| 30      | Lab        | 192.168.30.0/24 |
| 40      | Storage    | 192.168.40.0/24 |
| 50      | Server     | 192.168.50.0/24 |

Each VLAN is configured on switches and connected via trunk links.

---

## 🔁 Inter-VLAN Routing

* Implemented using **Router-on-a-Stick**
* Sub-interfaces created for each VLAN
* 802.1Q encapsulation used for VLAN tagging

Example:

```
interface fa0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
```

---

## 🔐 Security (ACL Implementation)

Access Control Lists are used to enforce security:

* ❌ Donor VLAN → Admin VLAN (Blocked)
* ✅ Donor VLAN → Server VLAN (Allowed) 

---

## 💻 Features

* VLAN-based network segmentation
* Secure inter-department communication
* Centralized server for blood inventory
* Web-based GUI (HTTP service)
* Controlled access using ACLs
* Packet-level simulation and verification

---

## 🔄 Workflow

The system follows a **client-server model**:

1. Donor registration
2. Blood storage update
3. Hospital request for blood
4. Server checks availability
5. Response sent to user
---

## 🧪 Testing & Results

* ✅ Successful communication between authorized VLANs
* ❌ Blocked communication between restricted VLANs
* 0% packet loss for valid communication
* Improved network efficiency and security

---

## 📊 System Modules (GUI)

* Login Page
* Dashboard
* Blood Availability
* Donor Information
* Laboratory Reports
* 
## 💬 Conclusion

This project demonstrates how **network segmentation and access control** can significantly improve the **security, efficiency, and organization** of healthcare systems. It provides a strong foundation for building real-world secure medical networks.

---
