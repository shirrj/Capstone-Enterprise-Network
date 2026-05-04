# IP Addressing Plan
## Capstone Enterprise Network — Shir Jafari 


## Address Blocks

| Block | Purpose |
|---|---|
| 172.16.0.0/12 | All internal LAN subnets |
| 10.0.0.0/8 | WAN point-to-point serial links |
| 192.168.0.0/16 | Loopback / Router IDs |



## LAN Subnets 

| VLAN | Name | Network | Mask | First IP | Last IP | Broadcast | Hosts |
|---|---|---|---|---|---|---|---|
| 40 | Guest | 172.16.0.0/25 | 255.255.255.128 | 172.16.0.1 | 172.16.0.126 | 172.16.0.127 | 126 |
| 20 | HR | 172.16.0.128/25 | 255.255.255.128 | 172.16.0.129 | 172.16.0.254 | 172.16.0.255 | 126 |
| 10 | IT | 172.16.1.0/26 | 255.255.255.192 | 172.16.1.1 | 172.16.1.62 | 172.16.1.63 | 62 |
| 30 | Finance | 172.16.1.64/26 | 255.255.255.192 | 172.16.1.65 | 172.16.1.126 | 172.16.1.127 | 62 |
| 50 | Servers | 172.16.1.128/27 | 255.255.255.224 | 172.16.1.129 | 172.16.1.158 | 172.16.1.159 | 30 |
| 60 | Management | 172.16.1.192/27 | 255.255.255.224 | 172.16.1.193 | 172.16.1.222 | 172.16.1.223 | 30 |



## Point-to-Point Links — 172.16.2.x

| Link | Network | Mask | Device A | IP A | Device B | IP B |
|---|---|---|---|---|---|---|
| R1-HQ ↔ R2-HQ | 172.16.2.0/30 | 255.255.255.252 | R1-HQ Gi4/0 | 172.16.2.1 | R2-HQ Gi4/0 | 172.16.2.2 |
| R1-HQ → SW-CORE-1 | 172.16.2.4/30 | 255.255.255.252 | R1-HQ Fa2/0 | 172.16.2.5 | SW-CORE-1 Fa0/0 | 172.16.2.6 |
| R2-HQ → SW-CORE-2 | 172.16.2.8/30 | 255.255.255.252 | R2-HQ Fa2/0 | 172.16.2.9 | SW-CORE-2 Fa0/0 | 172.16.2.10 |
| SW-CORE-1 ↔ SW-CORE-2 | 172.16.2.12/30 | 255.255.255.252 | SW-CORE-1 Fa0/1 | 172.16.2.13 | SW-CORE-2 Fa0/1 | 172.16.2.14 |



## Branch LAN Subnets

| Site | VLAN | Network | Mask | Router Subinterface | Gateway |
|---|---|---|---|---|---|
| Branch 1 | VLAN 10 IT | 172.16.2.64/26 | 255.255.255.192 | R3-BR1 Fa0/0.10 | 172.16.2.65 |
| Branch 1 | VLAN 20 HR | 172.16.3.0/26 | 255.255.255.192 | R3-BR1 Fa0/0.20 | 172.16.3.1 |
| Branch 2 | VLAN 10 IT | 172.16.2.128/26 | 255.255.255.192 | R4-BR2 Fa0/0.10 | 172.16.2.129 |
| Branch 2 | VLAN 20 HR | 172.16.3.64/26 | 255.255.255.192 | R4-BR2 Fa0/0.20 | 172.16.3.65 |
| Datacenter | VLAN 50 | 172.16.2.192/30 | 255.255.255.252 | R5-DC Fa0/0.50 | 172.16.2.193 |



## WAN Links — 10.0.0.0/8

| Link | Network | Mask | HQ Router | IP | Branch Router | IP |
|---|---|---|---|---|---|---|
| HQ → Branch 1 | 10.0.0.0/30 | 255.255.255.252 | R1-HQ S1/0 (DCE) | 10.0.0.1 | R3-BR1 S1/0 (DTE) | 10.0.0.2 |
| HQ → Branch 2 | 10.0.0.4/30 | 255.255.255.252 | R1-HQ S1/1 (DCE) | 10.0.0.5 | R4-BR2 S1/0 (DTE) | 10.0.0.6 |
| HQ → Datacenter | 10.0.0.8/30 | 255.255.255.252 | R2-HQ S1/0 (DCE) | 10.0.0.9 | R5-DC S1/0 (DTE) | 10.0.0.10 |



## Loopbacks — 192.168.0.0/16

| Device | IP | Mask |
|---|---|---|
| R1-HQ | 192.168.0.1 | 255.255.255.255 |
| R2-HQ | 192.168.0.2 | 255.255.255.255 |
| R3-BR1 | 192.168.0.3 | 255.255.255.255 |
| R4-BR2 | 192.168.0.4 | 255.255.255.255 |
| R5-DC | 192.168.0.5 | 255.255.255.255 |



## Complete Device Interface Map

### R1-HQ
| Interface | IP | Mask | Connects To |
|---|---|---|---|
| GigabitEthernet4/0 | 172.16.2.1 | 255.255.255.252 | R2-HQ Gi4/0 |
| FastEthernet2/0 | 172.16.2.5 | 255.255.255.252 | SW-CORE-1 Fa0/0 |
| Serial1/0 | 10.0.0.1 | 255.255.255.252 | R3-BR1 S1/0 (DCE) |
| Serial1/1 | 10.0.0.5 | 255.255.255.252 | R4-BR2 S1/0 (DCE) |
| Loopback0 | 192.168.0.1 | 255.255.255.255 | Router-ID |

### R2-HQ
| Interface | IP | Mask | Connects To |
|---|---|---|---|
| GigabitEthernet4/0 | 172.16.2.2 | 255.255.255.252 | R1-HQ Gi4/0 |
| FastEthernet2/0 | 172.16.2.9 | 255.255.255.252 | SW-CORE-2 Fa0/0 |
| Serial1/0 | 10.0.0.9 | 255.255.255.252 | R5-DC S1/0 (DCE) |
| Loopback0 | 192.168.0.2 | 255.255.255.255 | Router-ID |

### R3-BR1
| Interface | IP | Mask | Connects To |
|---|---|---|---|
| Serial1/0 | 10.0.0.2 | 255.255.255.252 | R1-HQ S1/0 (DTE) |
| FastEthernet0/0.10 | 172.16.2.65 | 255.255.255.192 | SW-BR1 — VLAN 10 IT |
| FastEthernet0/0.20 | 172.16.3.1 | 255.255.255.192 | SW-BR1 — VLAN 20 HR |
| Loopback0 | 192.168.0.3 | 255.255.255.255 | Router-ID |

### R4-BR2
| Interface | IP | Mask | Connects To |
|---|---|---|---|
| Serial1/0 | 10.0.0.6 | 255.255.255.252 | R1-HQ S1/1 (DTE) |
| FastEthernet0/0.10 | 172.16.2.129 | 255.255.255.192 | SW-BR2 — VLAN 10 IT |
| FastEthernet0/0.20 | 172.16.3.65 | 255.255.255.192 | SW-BR2 — VLAN 20 HR |
| Loopback0 | 192.168.0.4 | 255.255.255.255 | Router-ID |

### R5-DC
| Interface | IP | Mask | Connects To |
|---|---|---|---|
| Serial1/0 | 10.0.0.10 | 255.255.255.252 | R2-HQ S1/0 (DTE) |
| FastEthernet0/0.50 | 172.16.2.193 | 255.255.255.252 | SW-DC — VLAN 50 |
| Loopback0 | 192.168.0.5 | 255.255.255.255 | Router-ID |

### SW-CORE-1
| Interface | IP | Mask | Purpose |
|---|---|---|---|
| FastEthernet0/0 | 172.16.2.6 | 255.255.255.252 | Uplink to R1-HQ |
| FastEthernet0/1 | 172.16.2.13 | 255.255.255.252 | Routed link to SW-CORE-2 |
| Vlan10 | 172.16.1.2 | 255.255.255.192 | IT SVI |
| Vlan20 | 172.16.0.130 | 255.255.255.128 | HR SVI |
| Vlan30 | 172.16.1.66 | 255.255.255.192 | Finance SVI |
| Vlan40 | 172.16.0.2 | 255.255.255.128 | Guest SVI |
| Vlan50 | 172.16.1.131 | 255.255.255.224 | Servers SVI |
| Vlan60 | 172.16.1.194 | 255.255.255.224 | Management SVI |

### SW-CORE-2
| Interface | IP | Mask | Purpose |
|---|---|---|---|
| FastEthernet0/0 | 172.16.2.10 | 255.255.255.252 | Uplink to R2-HQ |
| FastEthernet0/1 | 172.16.2.14 | 255.255.255.252 | Routed link to SW-CORE-1 |
| Vlan10 | 172.16.1.3 | 255.255.255.192 | IT SVI |
| Vlan20 | 172.16.0.131 | 255.255.255.128 | HR SVI |
| Vlan30 | 172.16.1.67 | 255.255.255.192 | Finance SVI |
| Vlan40 | 172.16.0.3 | 255.255.255.128 | Guest SVI |
| Vlan50 | 172.16.1.132 | 255.255.255.224 | Servers SVI |
| Vlan60 | 172.16.1.195 | 255.255.255.224 | Management SVI |



## HSRP Virtual IPs

| VLAN | Name | Virtual IP | SW-CORE-1 SVI | SW-CORE-2 SVI | Active |
|---|---|---|---|---|---|
| 10 | IT | 172.16.1.1 | 172.16.1.2 | 172.16.1.3 | SW-CORE-1 |
| 20 | HR | 172.16.0.129 | 172.16.0.130 | 172.16.0.131 | SW-CORE-1 |
| 30 | Finance | 172.16.1.65 | 172.16.1.66 | 172.16.1.67 | SW-CORE-1 |
| 40 | Guest | 172.16.0.1 | 172.16.0.2 | 172.16.0.3 | SW-CORE-2 |
| 50 | Servers | 172.16.1.130 | 172.16.1.131 | 172.16.1.132 | SW-CORE-1 |
| 60 | Management | 172.16.1.193 | 172.16.1.194 | 172.16.1.195 | SW-CORE-1 |



## DHCP Server (R5-DC) — Excluded Addresses

| Range | Purpose |
|---|---|
| 172.16.1.1 – 172.16.1.10 | VLAN10 — HSRP VIP and static assignments |
| 172.16.0.129 – 172.16.0.140 | VLAN20 — HSRP VIP and static assignments |
| 172.16.1.65 – 172.16.1.70 | VLAN30 — HSRP VIP and static assignments |
| 172.16.0.1 – 172.16.0.10 | VLAN40 — HSRP VIP and static assignments |
| 172.16.1.130 – 172.16.1.140 | VLAN50 — HSRP VIP and static assignments |
| 172.16.1.193 – 172.16.1.200 | VLAN60 — HSRP VIP and static assignments |
| 172.16.2.65 – 172.16.2.70 | BR1 VLAN10 — gateway and static assignments |
| 172.16.3.1 – 172.16.3.10 | BR1 VLAN20 — gateway and static assignments |
| 172.16.2.129 – 172.16.2.135 | BR2 VLAN10 — gateway and static assignments |
| 172.16.3.65 – 172.16.3.70 | BR2 VLAN20 — gateway and static assignments |



*Shir Jafari · Carroll Community College · Cybersecurity AAS Capstone 2026*
