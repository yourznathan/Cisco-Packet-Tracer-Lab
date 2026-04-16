# Cisco Packet Tracer: Logical and Physical Mode Exploration

## 📌 Project Overview

This project explores the dual environments of Cisco Packet Tracer: the **Logical Workspace** and the **Physical Workspace**. The goal is to demonstrate how network topologies are designed conceptually and how they are implemented in a real-world physical environment, including racks, patch panels, and geographic locations.

---

## 🎯 Objectives

- **Investigate Logical Topology:** Navigating the logical workspace to understand device relationships and data flow.
- **Explore Physical Infrastructure:** Managing devices within cities, buildings, wiring closets, and equipment racks.
- **Cable Management:** Understanding how physical connections (lengths and types) translate from the logical diagram to hardware.
- **Device Identification:** Differentiating between routers, switches, and end devices in a rack-mounted setup.

---

## 🛠️ Tools Used

- **Cisco Packet Tracer** (v8.2+)
- **Networking Hardware Emulated:**
  - Cisco ISR 4321 Router
  - Cisco Catalyst 2960 Switch
  - Server-PT & Desktop PCs
  - Copper Straight-Through & Console Cabling

---

## 🧠 Key Concepts

### Logical Mode
In this mode, the focus is on the **OSI Layer 2 and Layer 3** relationships. It's where we define IP addresses, routing protocols, and VLANs without worrying about where the equipment actually sits in a room.

### Physical Mode
This mode focuses on **OSI Layer 1**. It simulates the "hands-on" aspect of networking:

- **Wiring Closets:** Managing the physical space.
- **Power & Cooling:** Ensuring devices are powered on (looking for those green LEDs).
- **Cable Lengths:** Realizing that in the real world, you can't run a standard Ethernet cable more than 100 meters.

---

## 🚀 Lab Implementation

1. **Topology Review:** Analyzed the pre-built logical topology to identify the flow of traffic from the local LAN to the remote server.
2. **Physical Migration:** Switched to Physical Mode to locate the *"Seward"* city and the *"Data Center"* wiring closet.
3. **Rack Investigation:** Inspected the server rack to identify the physical interfaces (FastEthernet vs. GigabitEthernet) on the router and switch.
4. **Cabling Audit:** Verified that cables were plugged into the correct ports and noted how cable management affects troubleshooting.

---

## 📊 Results & Reflection

- **Connectivity:** Successfully verified end-to-end connectivity using `ping` and the Web Browser tool within the Physical workspace.
- **Observation:** The Physical mode highlighted the importance of proper labeling and rack organization — critical skills for any Network or Cybersecurity professional.

---

## 📂 Files in this Repository

| File | Description |
|------|-------------|
| `1.1.6-Packet-Tracer-Lab.pksz` | The completed Packet Tracer activity file |
| `/screenshots` | Visual proof of the successful configuration and topology |
