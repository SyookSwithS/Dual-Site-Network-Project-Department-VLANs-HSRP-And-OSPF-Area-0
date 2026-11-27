# Dual-Site Network: VLAN, HSRP and OSPF Area 0 with Palo Alto Firewalls

A two-site enterprise network lab built in **Network Emulator**. Each site has two access switches, two Layer 3 routers running **HSRP v1**, and a **Palo Alto PA-VM** firewall. Everything is connected with **OSPF Area 0**.

![Topology](images/topology.png)

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Addressing](#addressing)
- [Cabling](#cabling)
- [Configuration](#configuration)
- [Verification](#verification)
- [Verification Results](#verification-results)
- [HSRP failover test](#hsrp-failover-test)
- [Troubleshooting](#troubleshooting)
- [Repository structure](#repository-structure)

## Features

- 6 department VLANs (802.1Q trunks, router-on-a-stick)
- HSRP v1 per VLAN, preempt, 1s/3s timers, uplink tracking (`track 1 interface Ethernet0/1 line-protocol`)
- OSPF Area 0 across 4 routers and 2 firewalls, passive VLAN interfaces, point-to-point links
- OSPF cost matched to the HSRP-active router to avoid asymmetric routing through the stateful firewall
- Palo Alto Trust/Untrust zones with ALLOW-OSPF and ALLOW-ICMP rules

## Requirements

- EVE-NG with Cisco IOL L2 and L3 images
- Palo Alto PA-VM image
- Management network on Cloud0 (DHCP) and a **Bridge** network object for the WAN link between FW_1 eth1/2 and FW_2 eth1/1

## Addressing

| VLAN | Name | Subnet | VIP | Router A (.2) | Router B (.3) | HSRP active |
|---|---|---|---|---|---|---|
| 10 | SOC | 192.168.10.0/24 | .1 | L3-Site1-1 | L3-Site1-2 | L3-Site1-1 |
| 20 | IT | 192.168.20.0/24 | .1 | L3-Site1-1 | L3-Site1-2 | L3-Site1-2 |
| 30 | RED-TEAM | 192.168.30.0/24 | .1 | L3-Site1-1 | L3-Site1-2 | L3-Site1-1 |
| 40 | SERVER | 192.168.40.0/24 | .1 | L3-Site2-1 | L3-Site2-2 | L3-Site2-1 |
| 50 | FINANCE | 192.168.50.0/24 | .1 | L3-Site2-1 | L3-Site2-2 | L3-Site2-2 |
| 60 | HR | 192.168.60.0/24 | .1 | L3-Site2-1 | L3-Site2-2 | L3-Site2-1 |

| Link | Subnet | Router/Side A | Firewall/Side B |
|---|---|---|---|
| L3-Site1-1 to FW_1 eth1/1 | 10.0.1.0/30 | .2 | .1 |
| L3-Site1-2 to FW_1 eth1/3 | 10.0.1.4/30 | .6 | .5 |
| L3-Site2-1 to FW_2 eth1/2 | 10.0.2.0/30 | .2 | .1 |
| L3-Site2-2 to FW_2 eth1/3 | 10.0.2.4/30 | .6 | .5 |
| FW_1 eth1/2 to FW_2 eth1/1 | 172.16.0.0/30 | .1 | .2 |

Router IDs: L3-Site1-1 `1.1.1.1`, L3-Site1-2 `1.1.1.2`, L3-Site2-1 `2.2.2.1`, L3-Site2-2 `2.2.2.2`, FW_1 `9.9.9.1`, FW_2 `9.9.9.2`.

## Cabling

| Device | Port | Connects to |
|---|---|---|
| L2-Site1-1 | e0/0, e0/1, e0/2 | L3-Site1-1 e0/0, Splunk, L2-Site1-2 e0/3 |
| L2-Site1-2 | e0/0, e0/1, e0/2, e0/3 | L3-Site1-2 e0/0, Endpoint_5, Kali, L2-Site1-1 e0/2 |
| L2-Site2-1 | e0/0, e0/1, e0/2, e0/3 | L3-Site2-1 e0/0, Windows_AD, Endpoint_1, L2-Site2-2 e0/3 |
| L2-Site2-2 | e0/0, e0/1, e0/2, e0/3 | L3-Site2-2 e0/0, Endpoint_3, Endpoint_4, L2-Site2-1 e0/3 |
| L3-Site1-1 / L3-Site1-2 | e0/1 | FW_1 eth1/1 / eth1/3 |
| L3-Site2-1 / L3-Site2-2 | e0/1 | FW_2 eth1/2 / eth1/3 |

## Configuration

Paste in small chunks, or use SSH/PuTTY for the firewalls.

### L2-Site1-1
```
enable
configure terminal
hostname L2-Site1-1
vlan 10
 name SOC
vlan 20
 name IT
vlan 30
 name RED-TEAM
exit
interface Ethernet0/0
 description Trunk to L3-Site1-1 e0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
interface Ethernet0/1
 description Splunk
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface Ethernet0/2
 description Trunk to L2-Site1-2 e0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
write memory
```

**My configuration (screenshots):**

![L2-Site1-1 configuration 1](images/config/l2-site1-1-config-1.png)

![L2-Site1-1 configuration 2](images/config/l2-site1-1-config-2.png)

![L2-Site1-1 configuration 3](images/config/l2-site1-1-config-3.png)


### L2-Site1-2
```
enable
configure terminal
hostname L2-Site1-2
vlan 10
 name SOC
vlan 20
 name IT
vlan 30
 name RED-TEAM
exit
interface Ethernet0/0
 description Trunk to L3-Site1-2 e0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
interface Ethernet0/1
 description Endpoint_5
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
interface Ethernet0/2
 description Kali_Endpoint
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
interface Ethernet0/3
 description Trunk to L2-Site1-1 e0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
write memory
```

**My configuration (screenshots):**

![L2-Site1-2 configuration 1](images/config/l2-site1-2-config-1.png)

![L2-Site1-2 configuration 2](images/config/l2-site1-2-config-2.png)

![L2-Site1-2 configuration 3](images/config/l2-site1-2-config-3.png)


### L2-Site2-1
```
enable
configure terminal
hostname L2-Site2-1
vlan 40
 name SERVER
vlan 50
 name FINANCE
vlan 60
 name HR
exit
interface Ethernet0/0
 description Trunk to L3-Site2-1 e0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60
 no shutdown
interface Ethernet0/1
 description Windows_AD
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 no shutdown
interface Ethernet0/2
 description Endpoint_1
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 no shutdown
interface Ethernet0/3
 description Trunk to L2-Site2-2 e0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60
 no shutdown
end
write memory
```

**My configuration (screenshots):**

![L2-Site2-1 configuration 1](images/config/l2-site2-1-config-1.png)

![L2-Site2-1 configuration 2](images/config/l2-site2-1-config-2.png)

![L2-Site2-1 configuration 3](images/config/l2-site2-1-config-3.png)


### L2-Site2-2
```
enable
configure terminal
hostname L2-Site2-2
vlan 40
 name SERVER
vlan 50
 name FINANCE
vlan 60
 name HR
exit
interface Ethernet0/0
 description Trunk to L3-Site2-2 e0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60
 no shutdown
interface Ethernet0/1
 description Endpoint_3
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 no shutdown
interface Ethernet0/2
 description Endpoint_4
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
 no shutdown
interface Ethernet0/3
 description Trunk to L2-Site2-1 e0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60
 no shutdown
end
write memory
```

**My configuration (screenshots):**

![L2-Site2-2 configuration 1](images/config/l2-site2-2-config-1.png)

![L2-Site2-2 configuration 2](images/config/l2-site2-2-config-2.png)

![L2-Site2-2 configuration 3](images/config/l2-site2-2-config-3.png)


### L3-Site1-1
```
enable
configure terminal
hostname L3-Site1-1
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
interface Ethernet0/1
 description To FW_1 eth1/1
 ip address 10.0.1.2 255.255.255.252
 ip ospf network point-to-point
 no shutdown
interface Ethernet0/0
 no ip address
 no shutdown
exit
track 1 interface Ethernet0/1 line-protocol
interface Ethernet0/0.10
 description SOC
 encapsulation dot1Q 10
 ip address 192.168.10.2 255.255.255.0
 ip ospf cost 1
 standby version 1
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 timers 1 3
 standby 10 track 1 decrement 20
interface Ethernet0/0.20
 description IT
 encapsulation dot1Q 20
 ip address 192.168.20.2 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 20 ip 192.168.20.1
 standby 20 priority 100
 standby 20 preempt
 standby 20 timers 1 3
 standby 20 track 1 decrement 20
interface Ethernet0/0.30
 description RED-TEAM
 encapsulation dot1Q 30
 ip address 192.168.30.2 255.255.255.0
 ip ospf cost 1
 standby version 1
 standby 30 ip 192.168.30.1
 standby 30 priority 110
 standby 30 preempt
 standby 30 timers 1 3
 standby 30 track 1 decrement 20
exit
router ospf 1
 router-id 1.1.1.1
 passive-interface Ethernet0/0.10
 passive-interface Ethernet0/0.20
 passive-interface Ethernet0/0.30
 network 1.1.1.1 0.0.0.0 area 0
 network 10.0.1.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
end
write memory
```

**My configuration (screenshots):**

![L3-Site1-1 configuration 1](images/config/l3-site1-1-config-1.png)

![L3-Site1-1 configuration 2](images/config/l3-site1-1-config-2.png)

![L3-Site1-1 configuration 3](images/config/l3-site1-1-config-3.png)


### L3-Site1-2
```
enable
configure terminal
hostname L3-Site1-2
interface Loopback0
 ip address 1.1.1.2 255.255.255.255
interface Ethernet0/1
 description To FW_1 eth1/3
 ip address 10.0.1.6 255.255.255.252
 ip ospf network point-to-point
 no shutdown
interface Ethernet0/0
 no ip address
 no shutdown
exit
track 1 interface Ethernet0/1 line-protocol
interface Ethernet0/0.10
 description SOC
 encapsulation dot1Q 10
 ip address 192.168.10.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 10 ip 192.168.10.1
 standby 10 priority 100
 standby 10 preempt
 standby 10 timers 1 3
 standby 10 track 1 decrement 20
interface Ethernet0/0.20
 description IT
 encapsulation dot1Q 20
 ip address 192.168.20.3 255.255.255.0
 ip ospf cost 1
 standby version 1
 standby 20 ip 192.168.20.1
 standby 20 priority 110
 standby 20 preempt
 standby 20 timers 1 3
 standby 20 track 1 decrement 20
interface Ethernet0/0.30
 description RED-TEAM
 encapsulation dot1Q 30
 ip address 192.168.30.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 30 ip 192.168.30.1
 standby 30 priority 100
 standby 30 preempt
 standby 30 timers 1 3
 standby 30 track 1 decrement 20
exit
router ospf 1
 router-id 1.1.1.2
 passive-interface Ethernet0/0.10
 passive-interface Ethernet0/0.20
 passive-interface Ethernet0/0.30
 network 1.1.1.2 0.0.0.0 area 0
 network 10.0.1.4 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
end
write memory
```

**My configuration (screenshots):**

![L3-Site1-2 configuration 1](images/config/l3-site1-2-config-1.png)

![L3-Site1-2 configuration 2](images/config/l3-site1-2-config-2.png)

![L3-Site1-2 configuration 3](images/config/l3-site1-2-config-3.png)


### L3-Site2-1
```
enable
configure terminal
hostname L3-Site2-1
interface Loopback0
 ip address 2.2.2.1 255.255.255.255
interface Ethernet0/1
 description To FW_2 eth1/2
 ip address 10.0.2.2 255.255.255.252
 ip ospf network point-to-point
 no shutdown
interface Ethernet0/0
 no ip address
 no shutdown
exit
track 1 interface Ethernet0/1 line-protocol
interface Ethernet0/0.40
 description SERVER
 encapsulation dot1Q 40
 ip address 192.168.40.2 255.255.255.0
 ip ospf cost 1
 standby version 1
 standby 40 ip 192.168.40.1
 standby 40 priority 110
 standby 40 preempt
 standby 40 timers 1 3
 standby 40 track 1 decrement 20
interface Ethernet0/0.50
 description FINANCE
 encapsulation dot1Q 50
 ip address 192.168.50.2 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 50 ip 192.168.50.1
 standby 50 priority 100
 standby 50 preempt
 standby 50 timers 1 3
 standby 50 track 1 decrement 20
interface Ethernet0/0.60
 description HR
 encapsulation dot1Q 60
 ip address 192.168.60.2 255.255.255.0
 ip ospf cost 1
 standby version 1
 standby 60 ip 192.168.60.1
 standby 60 priority 110
 standby 60 preempt
 standby 60 timers 1 3
 standby 60 track 1 decrement 20
exit
router ospf 1
 router-id 2.2.2.1
 passive-interface Ethernet0/0.40
 passive-interface Ethernet0/0.50
 passive-interface Ethernet0/0.60
 network 2.2.2.1 0.0.0.0 area 0
 network 10.0.2.0 0.0.0.3 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
end
write memory
```

**My configuration (screenshots):**

![L3-Site2-1 configuration 1](images/config/l3-site2-1-config-1.png)


### L3-Site2-2
```
enable
configure terminal
hostname L3-Site2-2
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
interface Ethernet0/1
 description To FW_2 eth1/3
 ip address 10.0.2.6 255.255.255.252
 ip ospf network point-to-point
 no shutdown
interface Ethernet0/0
 no ip address
 no shutdown
exit
track 1 interface Ethernet0/1 line-protocol
interface Ethernet0/0.40
 description SERVER
 encapsulation dot1Q 40
 ip address 192.168.40.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 40 ip 192.168.40.1
 standby 40 priority 100
 standby 40 preempt
 standby 40 timers 1 3
 standby 40 track 1 decrement 20
interface Ethernet0/0.50
 description FINANCE
 encapsulation dot1Q 50
 ip address 192.168.50.3 255.255.255.0
 ip ospf cost 1
 standby version 1
 standby 50 ip 192.168.50.1
 standby 50 priority 110
 standby 50 preempt
 standby 50 timers 1 3
 standby 50 track 1 decrement 20
interface Ethernet0/0.60
 description HR
 encapsulation dot1Q 60
 ip address 192.168.60.3 255.255.255.0
 ip ospf cost 10
 standby version 1
 standby 60 ip 192.168.60.1
 standby 60 priority 100
 standby 60 preempt
 standby 60 timers 1 3
 standby 60 track 1 decrement 20
exit
router ospf 1
 router-id 2.2.2.2
 passive-interface Ethernet0/0.40
 passive-interface Ethernet0/0.50
 passive-interface Ethernet0/0.60
 network 2.2.2.2 0.0.0.0 area 0
 network 10.0.2.4 0.0.0.3 area 0
 network 192.168.40.0 0.0.0.255 area 0
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
end
write memory
```

**My configuration (screenshots):**

![L3-Site2-2 configuration 1](images/config/l3-site2-2-config-1.png)

![L3-Site2-2 configuration 2](images/config/l3-site2-2-config-2.png)

![L3-Site2-2 configuration 3](images/config/l3-site2-2-config-3.png)


### FW_1 (PAN-OS)
```
configure
set deviceconfig system hostname FW_1
set network profiles interface-management-profile ALLOW-PING ping yes
set network interface ethernet ethernet1/1 layer3 ip 10.0.1.1/30
set network interface ethernet ethernet1/1 layer3 interface-management-profile ALLOW-PING
set network interface ethernet ethernet1/3 layer3 ip 10.0.1.5/30
set network interface ethernet ethernet1/3 layer3 interface-management-profile ALLOW-PING
set network interface ethernet ethernet1/2 layer3 ip 172.16.0.1/30
set network interface ethernet ethernet1/2 layer3 interface-management-profile ALLOW-PING
set network interface loopback units loopback.1 ip 9.9.9.1/32
set zone Trust network layer3 [ ethernet1/1 ethernet1/3 loopback.1 ]
set zone Untrust network layer3 [ ethernet1/2 ]
set network virtual-router default interface ethernet1/1
set network virtual-router default interface ethernet1/3
set network virtual-router default interface ethernet1/2
set network virtual-router default interface loopback.1
set network virtual-router default protocol ospf router-id 9.9.9.1
set network virtual-router default protocol ospf enable yes
set network virtual-router default protocol ospf area 0.0.0.0 type normal
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/1 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/1 link-type p2p
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/3 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/3 link-type p2p
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/2 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/2 link-type p2p
set network virtual-router default protocol ospf area 0.0.0.0 interface loopback.1 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface loopback.1 passive yes
set rulebase security rules ALLOW-OSPF from [ Trust Untrust ] to [ Trust Untrust ] source any destination any application ospf service application-default action allow
set rulebase security rules ALLOW-ICMP from [ Trust Untrust ] to [ Trust Untrust ] source any destination any application [ icmp ping ] service application-default action allow
commit
```

**My configuration (screenshots):**

![FW_1 configuration 1](images/config/fw1-config-1.png)

![FW_1 configuration 2](images/config/fw1-config-2.png)

![FW_1 configuration 3](images/config/fw1-config-3.png)

![FW_1 configuration 4](images/config/fw1-config-4.png)


### FW_2 (PAN-OS)
```
configure
set deviceconfig system hostname FW_2
set network profiles interface-management-profile ALLOW-PING ping yes
set network interface ethernet ethernet1/2 layer3 ip 10.0.2.1/30
set network interface ethernet ethernet1/2 layer3 interface-management-profile ALLOW-PING
set network interface ethernet ethernet1/3 layer3 ip 10.0.2.5/30
set network interface ethernet ethernet1/3 layer3 interface-management-profile ALLOW-PING
set network interface ethernet ethernet1/1 layer3 ip 172.16.0.2/30
set network interface ethernet ethernet1/1 layer3 interface-management-profile ALLOW-PING
set network interface loopback units loopback.1 ip 9.9.9.2/32
set zone Trust network layer3 [ ethernet1/2 ethernet1/3 loopback.1 ]
set zone Untrust network layer3 [ ethernet1/1 ]
set network virtual-router default interface ethernet1/2
set network virtual-router default interface ethernet1/3
set network virtual-router default interface ethernet1/1
set network virtual-router default interface loopback.1
set network virtual-router default protocol ospf router-id 9.9.9.2
set network virtual-router default protocol ospf enable yes
set network virtual-router default protocol ospf area 0.0.0.0 type normal
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/2 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/2 link-type p2p
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/3 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/3 link-type p2p
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/1 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface ethernet1/1 link-type p2p
set network virtual-router default protocol ospf area 0.0.0.0 interface loopback.1 enable yes
set network virtual-router default protocol ospf area 0.0.0.0 interface loopback.1 passive yes
set rulebase security rules ALLOW-OSPF from [ Trust Untrust ] to [ Trust Untrust ] source any destination any application ospf service application-default action allow
set rulebase security rules ALLOW-ICMP from [ Trust Untrust ] to [ Trust Untrust ] source any destination any application [ icmp ping ] service application-default action allow
commit
```

**My configuration (screenshots):**

![FW_2 configuration 1](images/config/fw2-config-1.png)

![FW_2 configuration 2](images/config/fw2-config-2.png)

![FW_2 configuration 3](images/config/fw2-config-3.png)

![FW_2 configuration 4](images/config/fw2-config-4.png)


> If pasting the `[ ]` interface list into the firewall fails, add each interface to the virtual router on its own line.

## Verification

| Device | Commands |
|---|---|
| Switches | `show vlan brief`, `show interfaces trunk` |
| Routers | `show ip interface brief`, `show track`, `show standby brief`, `show ip ospf neighbor`, `show ip route ospf` |
| Firewalls | `show interface logical`, `show routing protocol ospf neighbor`, `show routing route` |

Test pings: Endpoint_5 to Splunk (192.168.10.10), Endpoint_1 to Endpoint_4 (192.168.60.10), Endpoint_1 to Splunk (inter-site).

## Verification Results

### Layer 2

#### L2-Site1-1

**show vlan brief**

![show vlan brief](images/verification/l2-site1-1-vlan.png)

**show interfaces trunk**

![show interfaces trunk](images/verification/l2-site1-1-trunk.png)

#### L2-Site1-2

**show vlan brief**

![show vlan brief](images/verification/l2-site1-2-vlan.png)

**show interfaces trunk**

![show interfaces trunk](images/verification/l2-site1-2-trunk.png)

#### L2-Site2-1

**show vlan brief**

![show vlan brief](images/verification/l2-site2-1-vlan.png)

**show interfaces trunk**

![show interfaces trunk](images/verification/l2-site2-1-trunk.png)

#### L2-Site2-2

**show vlan brief**

![show vlan brief](images/verification/l2-site2-2-vlan.png)

**show interfaces trunk**

![show interfaces trunk](images/verification/l2-site2-2-trunk.png)

### Layer 3 (HSRP and OSPF)

#### L3-Site1-1

**show ip interface brief**

![show ip interface brief](images/verification/l3-site1-1-ipbrief.png)

**show track**

![show track](images/verification/l3-site1-1-track.png)

**show standby brief**

![show standby brief](images/verification/l3-site1-1-standby.png)

**show running-config | section router ospf**

![show running-config | section router ospf](images/verification/l3-site1-1-ospf.png)

#### L3-Site1-2

**show ip interface brief**

![show ip interface brief](images/verification/l3-site1-2-ipbrief.png)

**show track**

![show track](images/verification/l3-site1-2-track.png)

**show standby brief**

![show standby brief](images/verification/l3-site1-2-standby.png)

**show running-config | section router ospf**

![show running-config | section router ospf](images/verification/l3-site1-2-ospf.png)

#### L3-Site2-1

**show ip interface brief**

![show ip interface brief](images/verification/l3-site2-1-ipbrief.png)

**show track**

![show track](images/verification/l3-site2-1-track.png)

**show standby brief**

![show standby brief](images/verification/l3-site2-1-standby.png)

#### L3-Site2-2

**show ip interface brief**

![show ip interface brief](images/verification/l3-site2-2-ipbrief.png)

**show track**

![show track](images/verification/l3-site2-2-track.png)

**show standby brief**

![show standby brief](images/verification/l3-site2-2-standby.png)

### Firewalls

#### FW_1

**show interface logical**

![show interface logical](images/verification/fw1-interfaces.png)

**show routing protocol ospf neighbor**

![show routing protocol ospf neighbor](images/verification/fw1-ospf-neighbor.png)

**show routing route**

![show routing route](images/verification/fw1-routes.png)

#### FW_2

**show interface logical**

![show interface logical](images/verification/fw2-interfaces.png)

**show routing protocol ospf neighbor**

![show routing protocol ospf neighbor](images/verification/fw2-ospf-neighbor.png)

**show routing route**

![show routing route](images/verification/fw2-routes.png)

### End-to-end connectivity

**Endpoint_5 to Splunk (192.168.10.10)**

![Endpoint_5 to Splunk (192.168.10.10)](images/verification/ping-endpoint5-splunk.png)

**Endpoint_1 (192.168.50.10) to Endpoint_4 (192.168.60.10)**

![Endpoint_1 (192.168.50.10) to Endpoint_4 (192.168.60.10)](images/verification/ping-endpoint1-endpoint4.png)

**Endpoint_1 (192.168.50.10) to Splunk, inter-site**

![Endpoint_1 (192.168.50.10) to Splunk, inter-site](images/verification/ping-endpoint1-splunk.png)

## HSRP failover test

1. Start a continuous ping from an endpoint to its VIP (for example `ping -t 192.168.10.1`).
2. Run `show standby brief` on the active router.
3. Shut `Ethernet0/1` on the active router (or shut the router).
4. The standby router becomes Active within about 3 seconds.
5. Re-enable the interface; the original router takes over again (preempt).

HSRP fails over in about 3 s, but the firewall OSPF dead timer (about 40 s) can delay return traffic until the neighbour is removed.

## Troubleshooting

| Problem | Fix |
|---|---|
| `standby N track` rejected | Create `track 1 interface Ethernet0/1 line-protocol` first, then `standby N track 1 decrement 20` |
| Garbled config when pasting | Paste small chunks or use SSH |
| PA-VM login incorrect | Wait for the `PA-VM login:` prompt (PA-HDF appears first) |
| Firewall has no management IP | Connect management to Cloud0 (DHCP), not an isolated bridge |
| FW_1 to FW_2 ping fails | Internet network object must be Bridge |
| Cannot reach other site | Wait for the FW_1/FW_2 OSPF adjacency to reach FULL |

## Repository structure

```
.
├── README.md
├── Dual-Site_Network_Report.docx
└── images/
    ├── topology.png
    ├── config/            (screenshots of my own configuration)
    └── verification/      (screenshots of show commands and ping tests)
```

## Documentation

Full write-up with screenshots: [`Dual-Site_Network_Report.docx`](Dual-Site_Network_Report.docx).

## Author

Muhamad Syukri bin Hasbullah
