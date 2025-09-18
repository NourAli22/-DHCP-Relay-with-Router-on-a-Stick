# 🚀 DHCP Relay with Router-on-a-Stick

## 📄 Description
A hands-on lab demonstrating how to delegate DHCP responsibilities from a router to a dedicated DHCP server using **DHCP Relay Agent** in a **Router-on-a-Stick** setup.  
This configuration improves scalability and performance in enterprise networks by offloading DHCP tasks from the router.

---

## 🧪 Lab Overview
In this lab, a Cisco router, switch, and dedicated DHCP server are used to distribute IP addresses across multiple VLANs.  
The router handles inter-VLAN routing while forwarding DHCP requests to the central server using `ip helper-address`.

---

## ⚙️ Configuration Summary

### 🔧 DHCP Server Setup
- Enable DHCP service on Server1
- Create pools for each VLAN:
  - VLAN 10 – IT
  - VLAN 20 – SALES
  - VLAN 30 – HR
- Configure for each pool:
  - Default Gateway: `Hidden`
  - DNS Server: `Hidden`
  - Start IP: `Hidden`
  - Max Users: 10

---

### 🔌 Switch Configuration
```bash
interface fa0/1 - 4
 switchport access vlan 10

interface fa0/5 - 8
 switchport access vlan 20

interface fa0/9 - 12
 switchport access vlan 30

interface fa0/24
 switchport mode trunk
```
### 🚦 Router Configuration (Router-on-a-Stick)
```bash
interface Gig0/2
 no shutdown

interface Gig0/2.10
 encapsulation dot1Q 10
 ip address [Hidden]

interface Gig0/2.20
 encapsulation dot1Q 20
 ip address [Hidden]

interface Gig0/2.30
 encapsulation dot1Q 30
 ip address [Hidden]
```
### 📡 DHCP Relay Agent Configuration
```bash
interface Gig0/2.10
 ip helper-address [DHCP Server IP]

interface Gig0/2.20
 ip helper-address [DHCP Server IP]

interface Gig0/2.30
 ip helper-address [DHCP Server IP]
```
### ✅ Result
- Each VLAN receives IP addresses dynamically from the central DHCP server.
- The router simply forwards DHCP requests, reducing CPU load and improving overall network efficiency.
---
### 💡 This lab is part of my network engineering journey.
- All configuration files and topology screenshots are included in this repository.
![4](https://github.com/user-attachments/assets/74291e4d-6875-47d9-9ccd-8d30e98e3702)
