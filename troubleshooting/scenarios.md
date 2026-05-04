# Troubleshooting Scenarios
## Capstone Enterprise Network — Shir Jafari 


## Scenario 1 — OSPF Link Failure and Recovery

### Description
Simulates a WAN link failure between HQ and Branch 1. Demonstrates OSPF convergence and automatic rerouting.

### Steps to Break
On R1-HQ:

configure terminal
interface Serial1/0
 shutdown
exit
show ip ospf neighbor
show ip route


### Expected Result
- R3-BR1 (192.168.0.3) disappears from OSPF neighbor table
- Routes to Branch 1 (172.16.2.64/26 and 172.16.3.0/26) are removed
- Network reconverges automatically

### Steps to Fix

configure terminal
interface Serial1/0
 no shutdown
exit
show ip ospf neighbor


### Expected Result After Fix
- R3-BR1 returns as OSPF neighbor in FULL state
- Branch 1 routes reappear in routing table
- Full connectivity restored



## Scenario 2 — HSRP Failover

### Description
Simulates SW-CORE-1 becoming unavailable for VLAN 10. Demonstrates HSRP failover to SW-CORE-2.

### Steps to Break
On SW-CORE-1:

configure terminal
interface Vlan10
 standby 10 priority 50
exit
show standby brief


### Expected Result
- SW-CORE-2 becomes Active for VLAN 10
- End devices continue to reach gateway via SW-CORE-2
- No manual intervention required

### Steps to Fix

configure terminal
interface Vlan10
 standby 10 priority 110
 standby 10 preempt
exit
show standby brief


### Expected Result After Fix
- SW-CORE-1 reclaims Active role for VLAN 10
- HSRP returns to normal state

