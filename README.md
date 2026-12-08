# Multi-Branch Enterprise Network Design (CCNA Project)

A real-world enterprise network simulation built in **Cisco Packet Tracer** connecting a **Pune Head Office (HQ)**, a **Mumbai Branch**, and an **ISP** with link redundancy, dynamic routing failover, internet translation (PAT), and access control security.

## Network Topology
![Network Topology](Topology.png)

## Key Technologies Implemented
- **VLSM Subnetting:** `/26` subnets for branch LANs and `/30` point-to-point WAN links to eliminate IP wastage.
- **Switching & Link Redundancy:** VLAN 10 (IT), VLAN 20 (Sales), 802.1Q Trunking, and LACP EtherChannel (`Port-Channel 1`).
- **Inter-VLAN Routing:** Router-on-a-Stick configured on `R1-Pune-HQ` (`Fa0/0.10` & `Fa0/0.20`).
- **Dynamic Routing & Zero-Downtime Failover:** OSPF (Area 0) on the primary serial link (`10.0.0.0/30`) with a Floating Static Route (`AD 120`) on the backup link (`10.0.0.4/30`).
- **NAT / PAT:** Port Address Translation (`overload`) enabling private LAN hosts to access the external ISP Web Server (`50.0.0.2`).
- **Network Security:** Extended ACL (`110`) blocking `Sales-PC` from accessing the external Web Server while permitting internal branch traffic and IT access.

## IP Addressing & VLSM Table

| Network / Segment | Subnet / Mask | Gateway / Router IP | Host / Server IP |
| :--- | :--- | :--- | :--- |
| Pune HQ - VLAN 10 (IT) | `192.168.10.0/26` | `192.168.10.1` | `192.168.10.2` (IT-PC) |
| Pune HQ - VLAN 20 (Sales) | `192.168.10.64/26` | `192.168.10.65` | `192.168.10.66` (Sales-PC) |
| Mumbai Branch LAN | `192.168.20.0/26` | `192.168.20.1` | `192.168.20.2` (PC), `.10` (Server) |
| Primary WAN (OSPF) | `10.0.0.0/30` | R1: `.1` / R2: `.2` | — |
| Backup WAN (Floating Static) | `10.0.0.4/30` | R1: `.5` / R2: `.6` | — |
| ISP Public Link (PAT) | `200.0.0.0/30` | R1: `.1` / ISP: `.2` | — |
| External Web Server | `50.0.0.0/24` | `50.0.0.1` (ISP) | `50.0.0.2` (Web-Server) |

## Verification Outputs

### 1. OSPF Routing Table & Default Gateway (`R1-Pune-HQ`)
![OSPF Routing Table](Screenshot%202026-12-08%20140119.png)

### 2. LACP EtherChannel Verification (`SW2`)
![LACP EtherChannel Summary](Screenshot%202026-12-08%20140428.png)
