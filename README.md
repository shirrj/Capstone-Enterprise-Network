# 🌐 Capstone Enterprise Network

> Designed, implemented, and documented by **Shir Jafari**  
> Carroll Community College — Cybersecurity AAS — 2026  
> Tools: GNS3 · Cisco IOS (c7200/c3725) · Wireshark · GitHub


## 📋 Project Overview

This project simulates a real-world enterprise network with headquarters, two branch offices, and a datacenter. The network demonstrates practical enterprise networking skills including network design, VLAN segmentation, multi-site routing, redundancy, security, DHCP services, and packet analysis.



## 🗺️ Network Topology

![Network Topology](diagrams/topology/topology-final.png)

**14 devices total:**
- 5 Routers (Cisco c7200)
- 9 Switches (Cisco c3725 with NM-16ESW)
- 11 VPCS end devices



## 🛠️ Technologies & Protocols

| Category | Details |
|---|---|
| **Routing** | OSPF Area 0 + EIGRP AS 100 with redistribution and route tags |
| **Redundancy** | HSRP on SW-CORE-1 (active) and SW-CORE-2 (standby) per VLAN |
| **Switching** | VLANs 10/20/30/40/50/60, 802.1Q trunking, inter-VLAN routing via SVIs |
| **WAN** | Point-to-point serial links /30 subnets |
| **DHCP** | Cisco IOS DHCP on R5-DC serving all VLANs via ip helper-address |
| **Security** | Extended ACLs, SSH v2, enable secret, service password-encryption, banners |
| **Analysis** | Wireshark captures — OSPF hellos, DHCP DORA, HSRP hellos |
| **Simulation** | GNS3 · Cisco IOS c7200 (routers) · c3725 NM-16ESW (switches) |



## 🏢 Sites

### Headquarters (HQ)
- **R1-HQ** — Primary WAN router, OSPF/EIGRP, connects to Branch 1 and Branch 2
- **R2-HQ** — Secondary WAN router, OSPF/EIGRP, connects to Datacenter
- **SW-CORE-1** — L3 core switch, HSRP active, inter-VLAN routing, STP root
- **SW-CORE-2** — L3 core switch, HSRP standby, inter-VLAN routing
- **SW-ACC-1** — Access switch, VLAN 10 (IT) and VLAN 20 (HR)
- **SW-ACC-2** — Access switch, VLAN 30 (Finance) and VLAN 40 (Guest)
- **SW-ACC-3** — Access switch, VLAN 50 (Servers) and VLAN 60 (Management)
- **SW-ACC-4** — Access switch, VLAN 40 (Guest overflow)

### Branch Office 1
- **R3-BR1** — Branch router with subinterfaces for VLAN 10 and VLAN 20
- **SW-BR1** — Branch access switch

### Branch Office 2
- **R4-BR2** — Branch router with subinterfaces for VLAN 10 and VLAN 20
- **SW-BR2** — Branch access switch

### Datacenter
- **R5-DC** — DC router, runs Cisco IOS DHCP server for all VLANs
- **SW-DC** — Datacenter access switch



## 🏷️ VLAN Plan

| VLAN | Name | Subnet | Hosts | Gateway |
|---|---|---|---|---|
| 40 | Guest | 172.16.0.0/25 | 126 | 172.16.0.2 |
| 20 | HR | 172.16.0.128/25 | 126 | 172.16.0.130 |
| 10 | IT | 172.16.1.0/26 | 62 | 172.16.1.2 |
| 30 | Finance | 172.16.1.64/26 | 62 | 172.16.1.66 |
| 50 | Servers | 172.16.1.128/27 | 30 | 172.16.1.131 |
| 60 | Management | 172.16.1.192/27 | 30 | 172.16.1.194 |



## 🌍 IP Addressing Summary

### Point-to-Point Links
| Link | Network | Device A | Device B |
|---|---|---|---|
| R1-HQ ↔ R2-HQ | 172.16.2.0/30 | R1=172.16.2.1 | R2=172.16.2.2 |
| R1-HQ → SW-CORE-1 | 172.16.2.4/30 | R1=172.16.2.5 | SW1=172.16.2.6 |
| R2-HQ → SW-CORE-2 | 172.16.2.8/30 | R2=172.16.2.9 | SW2=172.16.2.10 |
| SW-CORE-1 ↔ SW-CORE-2 | 172.16.2.12/30 | SW1=172.16.2.13 | SW2=172.16.2.14 |

### WAN Links
| Link | Network | HQ Router | Branch Router |
|---|---|---|---|
| HQ → Branch 1 | 10.0.0.0/30 | R1=10.0.0.1 | R3=10.0.0.2 |
| HQ → Branch 2 | 10.0.0.4/30 | R1=10.0.0.5 | R4=10.0.0.6 |
| HQ → DC | 10.0.0.8/30 | R2=10.0.0.9 | R5=10.0.0.10 |

### Branch LANs
| Site | VLAN | Network | Router Subinterface |
|---|---|---|---|
| Branch 1 | VLAN 10 IT | 172.16.2.64/26 | R3-BR1 Fa0/0.10 = 172.16.2.65 |
| Branch 1 | VLAN 20 HR | 172.16.3.0/26 | R3-BR1 Fa0/0.20 = 172.16.3.1 |
| Branch 2 | VLAN 10 IT | 172.16.2.128/26 | R4-BR2 Fa0/0.10 = 172.16.2.129 |
| Branch 2 | VLAN 20 HR | 172.16.3.64/26 | R4-BR2 Fa0/0.20 = 172.16.3.65 |
| Datacenter | VLAN 50 | 172.16.2.192/30 | R5-DC Fa0/0.50 = 172.16.2.193 |

### Loopbacks
| Device | Loopback IP |
|---|---|
| R1-HQ | 192.168.0.1/32 |
| R2-HQ | 192.168.0.2/32 |
| R3-BR1 | 192.168.0.3/32 |
| R4-BR2 | 192.168.0.4/32 |
| R5-DC | 192.168.0.5/32 |



## 🔀 HSRP Configuration

| VLAN | SW-CORE-1 SVI | SW-CORE-2 SVI | HSRP VIP | Active |
|---|---|---|---|---|
| VLAN 10 | 172.16.1.2 | 172.16.1.3 | 172.16.1.1 | SW-CORE-1 |
| VLAN 20 | 172.16.0.130 | 172.16.0.131 | 172.16.0.129 | SW-CORE-1 |
| VLAN 30 | 172.16.1.66 | 172.16.1.67 | 172.16.1.65 | SW-CORE-1 |
| VLAN 40 | 172.16.0.2 | 172.16.0.3 | 172.16.0.1 | SW-CORE-2 |
| VLAN 50 | 172.16.1.131 | 172.16.1.132 | 172.16.1.130 | SW-CORE-1 |
| VLAN 60 | 172.16.1.194 | 172.16.1.195 | 172.16.1.193 | SW-CORE-1 |



## 🔒 Security

- SSH v2 on all 14 devices
- Enable secret + local username/password
- Service password-encryption on all devices
- Banner MOTD on all devices
- Extended ACL on Guest VLAN — blocks internal access, allows gateway and DNS only
- Applied inbound on SW-CORE-1 and SW-CORE-2 Vlan40

**Guest ACL:**

- permit ip 172.16.0.0 0.0.0.127 host 172.16.0.1
- permit ip 172.16.0.0 0.0.0.127 host 172.16.0.2
- permit ip 172.16.0.0 0.0.0.127 host 172.16.0.3
- permit udp 172.16.0.0 0.0.0.127 host 172.16.1.134 eq 53
- permit tcp 172.16.0.0 0.0.0.127 host 172.16.1.134 eq 53
- deny ip 172.16.0.0 0.0.0.127 172.16.0.0 0.15.255.255
- permit ip any any




## 🖥️ DHCP Configuration

DHCP is configured directly on R5-DC using Cisco IOS — standard enterprise practice.

All SVIs use `ip helper-address 172.16.2.193` to forward DHCP requests to R5-DC.

| Pool | Network | Gateway | DNS |
|---|---|---|---|
| VLAN10-IT | 172.16.1.0/26 | 172.16.1.2 | 172.16.1.134 |
| VLAN20-HR | 172.16.0.128/25 | 172.16.0.130 | 172.16.1.134 |
| VLAN30-Finance | 172.16.1.64/26 | 172.16.1.66 | 172.16.1.134 |
| VLAN40-Guest | 172.16.0.0/25 | 172.16.0.2 | 172.16.1.134 |
| VLAN50-Servers | 172.16.1.128/27 | 172.16.1.131 | 172.16.1.134 |
| VLAN60-Mgmt | 172.16.1.192/27 | 172.16.1.194 | 172.16.1.134 |
| BR1-VLAN10 | 172.16.2.64/26 | 172.16.2.65 | 172.16.1.134 |
| BR1-VLAN20 | 172.16.3.0/26 | 172.16.3.1 | 172.16.1.134 |
| BR2-VLAN10 | 172.16.2.128/26 | 172.16.2.129 | 172.16.1.134 |
| BR2-VLAN20 | 172.16.3.64/26 | 172.16.3.65 | 172.16.1.134 |



## 📁 Repository Structure


Capstone-Enterprise-Network/
├── README.md
├── addressing/
│   └── IP-Addressing-Plan.md
├── vlans/
│   └── VLAN-Plan.md
├── configs/
│   ├── R1-HQ.txt
│   ├── R2-HQ.txt
│   ├── R3-BR1.txt
│   ├── R4-BR2.txt
│   ├── R5-DC.txt
│   ├── SW-CORE-1.txt
│   ├── SW-CORE-2.txt
│   ├── SW-ACC-1.txt
│   ├── SW-ACC-2.txt
│   ├── SW-ACC-3.txt
│   ├── SW-ACC-4.txt
│   ├── SW-BR1.txt
│   ├── SW-BR2.txt
│   └── SW-DC.txt
├── diagrams/
│   ├── topology/
│   ├── routers/
│   ├── switches/
│   ├── pcs/
│   ├── dhcp/
│   ├── wireshark/
│   └── troubleshooting/
├── troubleshooting/
│   └── scenarios.md
└── weekly-progress/
    └── log.md




## 📈 Project Status

| Phase | Status |
|---|---|
| Topology Design | ✅ Complete |
| IP Addressing Plan | ✅ Complete |
| GNS3 Build | ✅ Complete |
| Router Configuration | ✅ Complete |
| Switch Configuration | ✅ Complete |
| OSPF + EIGRP Routing | ✅ Complete |
| VLANs + Trunking | ✅ Complete |
| HSRP Redundancy | ✅ Complete |
| Branch Subinterfaces | ✅ Complete |
| ACLs + Security | ✅ Complete |
| DHCP Services | ✅ Complete |
| End-to-End Connectivity | ✅ Complete |
| Wireshark Captures | ✅ Complete |
| Troubleshooting Scenarios | ✅ Complete |
| Screenshots | ✅ Complete |
| Final Documentation | ✅ Complete |



## 👤 About

**Shir Jafari**
Cybersecurity AAS — Carroll Community College
Teaching Assistant — Networking I & II
Expected Graduation: May 2026
GitHub: [shirrj](https://github.com/shirrj)
