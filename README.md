# Packet Tracer Multi‑Subnet Routing & Switching Lab (CIS 5669)

This repository contains the full configuration, outputs, and verification steps for a multi‑router Packet Tracer lab using dynamic routing (BGP), VLANs, and spanning tree. The goal of the assignment was to build a fully reachable multi‑subnet network, validate routing behavior, and document all device outputs.

---

## 📄 Full Documentation (PDF)
The complete assignment write‑up is available here:

👉 **[Packet Tracer Multi‑Subnet Routing & Switching Lab (CIS 5669).pdf](./Packet%20Tracer%20Multi‑Subnet%20Routing%20%26%20Switching%20Lab%20(CIS%205669).pdf)**

---

## 📡 Network Topology
The project implements a multi‑router, multi‑switch topology with several subnets, VLANs, and routing domains. All routing is dynamic—no static routes were used.

Routers exchange routes using BGP, and switches handle VLAN segmentation and spanning tree operations.

---

## 🛠️ Key Components
- **Dynamic Routing (BGP)** across multiple routers  
- **VLAN configuration** on multilayer switches  
- **Spanning Tree Protocol (STP)** verification  
- **Interface configuration summaries**  
- **Routing neighborship and topology checks**  
- **PC‑to‑PC connectivity tests**  
- **Full device configuration exports**  

---

## 📑 Included Documentation

### 🔹 Routing Outputs
- `show ip route` on all routers  
- BGP‑learned routes  
- Routing neighborships and topology views  

### 🔹 Interface Summaries
- `show ip interface brief` for every router  

### 🔹 Switch Configuration
- `show vlan` on all switches  
- `show spanning-tree vlan` on all switches  

### 🔹 Connectivity Tests
- Ping results from each PC to all other PCs  
- Expected successes and failures based on subnet rules  
- Verification of reachability and isolation  

---

## 🎯 Assignment Goals
- Ensure all networks can reach each other where allowed  
- Enforce subnet‑based reachability rules  
- Validate routing convergence  
- Demonstrate VLAN segmentation and STP operation  
- Provide complete configuration evidence for routers and switches  
