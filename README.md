# Enterprise-Network-Design

# Enterprise Network Design using Cisco Packet Tracer

## 📌 Project Overview

This project demonstrates a **complete enterprise network design** using **Cisco Packet Tracer**.
The network simulates a real-world company infrastructure with multiple departments, VLAN segmentation, inter-VLAN routing, DHCP server, and optional Internet access using NAT.

This project is designed for **CCNA learners**, **networking beginners**, and **resume portfolio showcase**.

---

# 🏢 Network Architecture

The enterprise consists of the following departments:

* HR Department (VLAN 10)
* IT Department (VLAN 20)
* Finance Department (VLAN 30)
* Admin Department (VLAN 40)
* Server Network (VLAN 50)

Each department is logically separated using VLANs and connected using **Router-on-a-Stick** inter-VLAN routing.

---

# 🧰 Technologies Used

* Cisco Packet Tracer
* VLAN Configuration
* Inter-VLAN Routing
* DHCP Server
* Trunk Ports
* Router-on-a-Stick
* NAT (Optional Internet Access)
* Static Routing

---

# 🖥️ Network Topology

Devices Used:

* 1 Router (Cisco 2911)
* 1 Layer 2 Switch (Cisco 2960)
* 4 PCs (Departments)
* 1 Server (DHCP + DNS)

---

# 🌐 IP Addressing Scheme

| Department | VLAN | Network         | Gateway      |
| ---------- | ---- | --------------- | ------------ |
| HR         | 10   | 192.168.10.0/24 | 192.168.10.1 |
| IT         | 20   | 192.168.20.0/24 | 192.168.20.1 |
| Finance    | 30   | 192.168.30.0/24 | 192.168.30.1 |
| Admin      | 40   | 192.168.40.0/24 | 192.168.40.1 |
| Server     | 50   | 192.168.50.0/24 | 192.168.50.1 |

---

# ⚙️ Features Implemented

✅ VLAN Segmentation
✅ Inter-VLAN Routing
✅ DHCP Server Configuration
✅ Trunk Port Configuration
✅ Router-on-a-Stick
✅ Multi-department Enterprise Network

---

# 🌐 Extra Practice (Optional) — Internet + NAT

Optional upgrade:

* Add ISP Router
* Configure Default Route
* Configure NAT
* Simulate Internet Access

Features Added:

* NAT Overload
* ISP Router Configuration
* Default Routing

---

# 🚀 How to Run This Project

## Step 1 — Install Cisco Packet Tracer

Download Cisco Packet Tracer:

https://www.netacad.com/

Install Packet Tracer (Version 8.x or 9.x recommended)

---

## Step 2 — Open Project File

1. Download `.pkt` file from repository
2. Open Cisco Packet Tracer
3. Click **File → Open**
4. Select project file

---

## Step 3 — Start Simulation

After opening file:

* Check device connections
* Verify VLAN configuration
* Verify router interfaces

---

## Step 4 — Test Connectivity

Open any PC:

Desktop → Command Prompt

Test:

```
ping 192.168.20.1
ping 192.168.30.1
ping 192.168.40.1
```

If reply received → Network working successfully

---

# 🧪 Internet Testing (Optional)

If NAT configured:

From any PC:

```
ping 8.8.8.1
```

Internet simulation working if reply received

---

# 🎯 Learning Outcomes

After completing this project, you will understand:

* VLAN configuration
* Inter-VLAN routing
* DHCP configuration
* Enterprise network design

---

# 👨‍💻 Author

Deep Ghoshal
Networking Enthusiast | CCNA Learner | IT Support & Network Engineer Aspirant

---

# 📌 Future Improvements

* Add ACL Security
* Add Wireless Network
* Add Redundancy (STP)
* Add Multi-Branch Enterprise Network
