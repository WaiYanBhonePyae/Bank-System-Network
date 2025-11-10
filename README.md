# Bank-System-Network
# Radeon Company Ltd. – Hierarchical Network Design

This project was developed as part of my Networking coursework. It involves designing and implementing a multi-floor corporate network using Cisco Packet Tracer and hierarchical network principles.

---

## 🏢 Project Overview
Radeon Company Ltd. is expanding its banking and insurance operations in Nairobi, Kenya. The goal was to design and implement a secure, scalable, and efficient LAN for a four-story office building.

---

## 🧩 Network Structure
- **First Floor:** Management, Research, Human Resource  
- **Second Floor:** Marketing, Accounting, Finance  
- **Third Floor:** Logistics, Customer Care, Guest Area  
- **Fourth Floor:** Administration, ICT, Server Room  

Each department operates on a separate VLAN and subnet.

---

## ⚙️ Technologies Implemented
- VLAN segmentation and Inter-VLAN Routing (SVI)
- DHCP Server for dynamic IP allocation
- OSPF Routing Protocol
- SSH for secure remote access
- Port Security (Sticky MAC + Shutdown)
- WLAN (Access Points for each department)
- HTTP and Email servers for testing
- Hierarchical Network Design model (Core, Distribution, Access Layers)

---

## 🌐 IP Addressing
**Base Network:** `192.168.10.0/24`

Subnetting was performed per department to optimize address utilization.  
(Refer to Radeon_IP_Addressing_Table_Neat.docx for full details.)

---

## 🧠 Tools Used
- Cisco Packet Tracer (Implementation)
- Draw.io (Network Topology)
- Notepad++ (Configuration Files)

---

## 🧾 Verification
✅ All VLANs and subnets communicate through OSPF routing.  
✅ Devices receive IPs dynamically from the DHCP server.  
✅ SSH connections verified for remote management.  
✅ Port security implemented on all switches.  
✅ HTTP and Email servers tested successfully.


## 🧑‍💻 Author
**Wai Yan Bhone Pyae**  
📍 Diploma in Information Technology — Republic Polytechnic  
