# VLAN Plan
## Capstone Enterprise Network — Shir Jafari


## VLAN Summary

| VLAN | Name | Subnet | Mask | Hosts | HSRP VIP | SW-CORE-1 SVI | SW-CORE-2 SVI |
|---|---|---|---|---|---|---|---|
| 40 | Guest | 172.16.0.0/25 | 255.255.255.128 | 126 | 172.16.0.1 | 172.16.0.2 | 172.16.0.3 |
| 20 | HR | 172.16.0.128/25 | 255.255.255.128 | 126 | 172.16.0.129 | 172.16.0.130 | 172.16.0.131 |
| 10 | IT | 172.16.1.0/26 | 255.255.255.192 | 62 | 172.16.1.1 | 172.16.1.2 | 172.16.1.3 |
| 30 | Finance | 172.16.1.64/26 | 255.255.255.192 | 62 | 172.16.1.65 | 172.16.1.66 | 172.16.1.67 |
| 50 | Servers | 172.16.1.128/27 | 255.255.255.224 | 30 | 172.16.1.130 | 172.16.1.131 | 172.16.1.132 |
| 60 | Management | 172.16.1.192/27 | 255.255.255.224 | 30 | 172.16.1.193 | 172.16.1.194 | 172.16.1.195 |



## Port Assignments

### SW-CORE-1
| Port | Mode | Purpose |
|---|---|---|
| Fa0/0 | Routed | Uplink to R1-HQ (172.16.2.6/30) |
| Fa0/1 | Routed | Link to SW-CORE-2 (172.16.2.13/30) |
| Fa1/4 | Trunk | Trunk to SW-CORE-2 |
| Fa1/5 | Trunk | Primary downlink to SW-ACC-1 |
| Fa1/6 | Trunk | Primary downlink to SW-ACC-2 |
| Fa1/7 | Trunk | Backup downlink to SW-ACC-3 |
| Fa1/8 | Trunk | Backup downlink to SW-ACC-4 |

### SW-CORE-2
| Port | Mode | Purpose |
|---|---|---|
| Fa0/0 | Routed | Uplink to R2-HQ (172.16.2.10/30) |
| Fa0/1 | Routed | Link to SW-CORE-1 (172.16.2.14/30) |
| Fa1/4 | Trunk | Trunk to SW-CORE-1 |
| Fa1/5 | Trunk | Backup downlink to SW-ACC-1 |
| Fa1/6 | Trunk | Backup downlink to SW-ACC-2 |
| Fa1/7 | Trunk | Primary downlink to SW-ACC-3 |
| Fa1/8 | Trunk | Primary downlink to SW-ACC-4 |

### SW-ACC-1 (VLAN 10 IT + VLAN 20 HR)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Trunk | All | Primary uplink to SW-CORE-1 Fa1/5 |
| Fa1/1 | Trunk | All | Backup uplink to SW-CORE-2 Fa1/5 |
| Fa1/2 – Fa1/7 | Access | 10 | IT end devices |
| Fa1/8 – Fa1/15 | Access | 20 | HR end devices |

### SW-ACC-2 (VLAN 30 Finance + VLAN 40 Guest)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Trunk | All | Primary uplink to SW-CORE-1 Fa1/6 |
| Fa1/1 | Trunk | All | Backup uplink to SW-CORE-2 Fa1/6 |
| Fa1/2 – Fa1/7 | Access | 30 | Finance end devices |
| Fa1/8 – Fa1/15 | Access | 40 | Guest devices |

### SW-ACC-3 (VLAN 50 Servers + VLAN 60 Management)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Trunk | All | Primary uplink to SW-CORE-2 Fa1/7 |
| Fa1/1 | Trunk | All | Backup uplink to SW-CORE-1 Fa1/7 |
| Fa1/2 – Fa1/7 | Access | 50 | Server devices |
| Fa1/8 – Fa1/15 | Access | 60 | Management devices |

### SW-ACC-4 (VLAN 40 Guest overflow)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Trunk | All | Primary uplink to SW-CORE-2 Fa1/8 |
| Fa1/1 | Trunk | All | Backup uplink to SW-CORE-1 Fa1/8 |
| Fa1/2 – Fa1/15 | Access | 40 | Guest devices |

### SW-BR1 (Branch 1 — VLAN 10 + VLAN 20)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Access | — | Uplink to R3-BR1 Fa0/0 |
| Fa1/1 – Fa1/7 | Access | 10 | Branch 1 IT devices |
| Fa1/8 – Fa1/15 | Access | 20 | Branch 1 HR devices |

### SW-BR2 (Branch 2 — VLAN 10 + VLAN 20)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Access | — | Uplink to R4-BR2 Fa0/0 |
| Fa1/1 – Fa1/7 | Access | 10 | Branch 2 IT devices |
| Fa1/8 – Fa1/15 | Access | 20 | Branch 2 HR devices |

### SW-DC (Datacenter — VLAN 50)
| Port | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa1/0 | Access | — | Uplink to R5-DC Fa0/0 |
| Fa1/1 – Fa1/15 | Access | 50 | Datacenter servers |



## HSRP Configuration

| VLAN | Active Switch | Priority | Standby Switch | Priority | Preempt |
|---|---|---|---|---|---|
| VLAN 10 | SW-CORE-1 | 110 | SW-CORE-2 | 90 | Yes |
| VLAN 20 | SW-CORE-1 | 110 | SW-CORE-2 | 90 | Yes |
| VLAN 30 | SW-CORE-1 | 110 | SW-CORE-2 | 90 | Yes |
| VLAN 40 | SW-CORE-2 | 110 | SW-CORE-1 | 90 | Yes |
| VLAN 50 | SW-CORE-1 | 110 | SW-CORE-2 | 90 | Yes |
| VLAN 60 | SW-CORE-1 | 110 | SW-CORE-2 | 90 | Yes |



## Spanning Tree Root Assignment

| VLANs | Root Primary | Root Secondary |
|---|---|---|
| 10, 20, 30, 50, 60 | SW-CORE-1 | SW-CORE-2 |
| 40 | SW-CORE-2 | SW-CORE-1 |



## DHCP Helper Address

All SVIs on SW-CORE-1 and SW-CORE-2 use:

ip helper-address 172.16.2.193


All branch subinterfaces on R3-BR1 and R4-BR2 use:

ip helper-address 172.16.2.193


This forwards DHCP broadcast requests to R5-DC (172.16.2.193) which runs Cisco IOS DHCP server.



## Guest VLAN ACL

Applied inbound on SW-CORE-1 Vlan40 and SW-CORE-2 Vlan40:


ip access-list extended GUEST-ACL
 permit ip 172.16.0.0 0.0.0.127 host 172.16.0.1
 permit ip 172.16.0.0 0.0.0.127 host 172.16.0.2
 permit ip 172.16.0.0 0.0.0.127 host 172.16.0.3
 permit udp 172.16.0.0 0.0.0.127 host 172.16.1.134 eq 53
 permit tcp 172.16.0.0 0.0.0.127 host 172.16.1.134 eq 53
 deny ip 172.16.0.0 0.0.0.127 172.16.0.0 0.15.255.255
 permit ip any any
```

**Result:**
- Guest devices can reach their gateway ✅
- Guest devices can use DNS ✅
- Guest devices are blocked from all internal networks ❌
- Guest devices can reach internet ✅



*Shir Jafari · Carroll Community College · Cybersecurity AAS Capstone 2026*
