# Enterprise Network Topologies — Three-Tier Hierarchical Design

This project implements a large-scale corporate network using a **Three-Tier Hierarchical Architecture** (Core, Distribution, and Access layers) in Cisco Packet Tracer. The design emphasizes reliability, scalability, redundancy, and efficient IP address management through VLSM. Dynamic routing (OSPF) ensures failover resilience, while Spanning Tree Protocol (STP) provides loop-free redundancy at Layer 2.

---

## 🛠️ Environment & Tools

| Item | Detail |
| :--- | :--- |
| **Simulation Tool** | Cisco Packet Tracer |
| **Core Switches** | Cisco 3650 (Layer 3) |
| **Distribution Switches** | Cisco 3560 (Layer 3) |
| **Access Switches** | Cisco 2960 |
| **Routers (Branch Offices)** | Cisco 2911 |
| **Protocols / Features** | OSPF (Area 0), 802.1Q Trunking, VLANs, STP (PVST+), VLSM, EtherChannel |

---

## 📐 Network Architecture Overview

### Three-Tier Hierarchy

```
                    ┌─────────────────────┐
                    │    INTERNET / WAN    │
                    └─────────┬───────────┘
                              │
                    ┌─────────▼───────────┐
                    │   EDGE ROUTER       │
                    │   (Cisco 2911)      │
                    └─────────┬───────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
     ┌────────▼──────┐ ┌─────▼───────┐ ┌─────▼───────┐
     │  CORE SW-1    │ │ CORE SW-2   │ │  CORE SW-3  │
     │  (L3 - 3650)  │ │ (L3 - 3650) │ │ (L3 - 3650) │
     └───────┬───────┘ └──────┬──────┘ └──────┬──────┘
             │                │                │
     ┌───────┴───────┐┌──────┴──────┐ ┌──────┴──────┐
     │  DIST SW-A1   ││ DIST SW-A2  │ │ DIST SW-B1  │
     │  (L3 - 3560)  ││ (L3 - 3560) │ │ (L3 - 3560) │
     └───────┬───────┘└──────┬──────┘ └──────┬──────┘
             │               │                │
     ┌───────┴───────┐┌──────┴──────┐ ┌──────┴──────┐
     │ ACCESS SW-1   ││ ACCESS SW-2 │ │ ACCESS SW-3 │
     │  (2960)       ││  (2960)     │ │  (2960)     │
     └───────┬───────┘└──────┬──────┘ └──────┬──────┘
             │               │                │
        [VLAN 10]       [VLAN 20]        [VLAN 30]
        Engineering     Finance          HR
```

### Branch Office Connectivity

Each branch office connects to the Core layer via dedicated WAN links on Cisco 2911 routers. OSPF dynamically learns routes across all branches, ensuring traffic reroutes automatically if any single link fails.

---

## 🌐 IP Addressing Scheme (VLSM)

The enterprise uses the major network **10.0.0.0/8**, subdivided with VLSM to allocate addresses efficiently by department and link type.

### Department Subnets (VLANs)

| VLAN | Department | Subnet (VLSM) | Usable Hosts | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| 10 | Engineering | 10.1.10.0/24 | 254 | 10.1.10.1 |
| 20 | Finance | 10.1.20.0/24 | 254 | 10.1.20.1 |
| 30 | Human Resources | 10.1.30.0/24 | 254 | 10.1.30.1 |
| 40 | IT Management | 10.1.40.0/24 | 254 | 10.1.40.1 |
| 99 | Server Farm / DMZ | 10.1.99.0/24 | 254 | 10.1.99.1 |

### Point-to-Point WAN Links (/30)

| Link | Subnet (VLSM) | Router A IP | Router B IP |
| :--- | :--- | :--- | :--- |
| HQ ↔ Branch-A | 10.255.0.0/30 | 10.255.0.1 | 10.255.0.2 |
| HQ ↔ Branch-B | 10.255.0.4/30 | 10.255.0.5 | 10.255.0.6 |
| HQ ↔ Branch-C | 10.255.0.8/30 | 10.255.0.9 | 10.255.0.10 |

### Switch Management VLAN (VLAN 999)

| Purpose | Subnet | Gateway |
| :--- | :--- | :--- |
| Switch Management | 10.1.999.0/24 | 10.1.999.1 |

---

## 🚀 Implementation Steps

### Step 1: Access Layer — VLANs & Trunking

Configure each access switch with department VLANs and trunk uplinks to the distribution layer.

```cisco
enable
configure terminal
hostname AccessSW-1

! Create VLANs
vlan 10
 name Engineering
vlan 20
 name Finance
vlan 30
 name HR
vlan 40
 name IT_Management
vlan 99
 name Server_Farm
vlan 999
 name Management
exit

! Assign access ports to VLAN 10 (Engineering)
interface range fa0/1 - 10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit

! Assign access ports to VLAN 20 (Finance)
interface range fa0/11 - 15
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit

! Configure trunk uplinks to Distribution switches
interface range gig0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99,999
exit

! Management IP on VLAN 999
interface vlan 999
 ip address 10.1.999.11 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.999.1
```

> **Repeat** similar configuration on AccessSW-2 and AccessSW-3, adjusting VLAN assignments and management IPs (`.12`, `.13`, etc.).

---

### Step 2: Distribution Layer — Inter-VLAN Routing & STP

Distribution switches handle Layer 3 routing for their respective access blocks and participate in OSPF with the Core. They also serve as STP root bridges for their VLANs.

```cisco
enable
configure terminal
hostname DistSW-A1

! Enable IP routing
ip routing

! Create VLAN SVIs (Switched Virtual Interfaces)
interface vlan 10
 ip address 10.1.10.1 255.255.255.0
 no shutdown
exit

interface vlan 20
 ip address 10.1.20.1 255.255.255.0
 no shutdown
exit

interface vlan 30
 ip address 10.1.30.1 255.255.255.0
 no shutdown
exit

interface vlan 40
 ip address 10.1.40.1 255.255.255.0
 no shutdown
exit

interface vlan 99
 ip address 10.1.99.1 255.255.255.0
 no shutdown
exit

interface vlan 999
 ip address 10.1.999.1 255.255.255.0
 no shutdown
exit

! Trunk downlinks to Access switches
interface range gig0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99,999
exit

! Uplinks to Core switches (routed ports — no switchport)
interface gig0/3
 no switchport
 ip address 10.255.1.1 255.255.255.252
 no shutdown
exit

interface gig0/4
 no switchport
 ip address 10.255.1.5 255.255.255.252
 no shutdown
exit

! ─── OSPF Configuration ───
router ospf 1
 router-id 2.2.2.1
 network 10.1.10.0 0.0.0.255 area 0
 network 10.1.20.0 0.0.0.255 area 0
 network 10.1.30.0 0.0.0.255 area 0
 network 10.1.40.0 0.0.0.255 area 0
 network 10.1.99.0 0.0.0.255 area 0
 network 10.1.999.0 0.0.0.255 area 0
 network 10.255.1.0 0.0.0.3 area 0
 network 10.255.1.4 0.0.0.3 area 0
exit

! ─── STP — Make this switch the primary root for VLANs 10 & 20 ───
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root primary
spanning-tree vlan 30 root secondary
spanning-tree vlan 40 root secondary
```

> **On DistSW-A2** (the paired distribution switch), swap the root priorities so it is primary for VLANs 30 & 40 and secondary for VLANs 10 & 20. This ensures load-balanced STP forwarding.

---

### Step 3: Core Layer — High-Speed Backbone & OSPF

Core switches provide high-throughput backbone connectivity and aggregate all distribution and WAN uplinks.

```cisco
enable
configure terminal
hostname CoreSW-1

! Enable IP routing
ip routing

! Routed uplinks to Distribution switches
interface gig0/1
 no switchport
 ip address 10.255.1.2 255.255.255.252
 no shutdown
exit

interface gig0/2
 no switchport
 ip address 10.255.1.9 255.255.255.252
 no shutdown
exit

! Routed uplink to Edge Router
interface gig0/3
 no switchport
 ip address 10.255.0.1 255.255.255.252
 no shutdown
exit

! ─── OSPF Configuration ───
router ospf 1
 router-id 1.1.1.1
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.1.0 0.0.0.3 area 0
 network 10.255.1.8 0.0.0.3 area 0
exit

! ─── STP — Core is root for Management & Server VLANs ───
spanning-tree vlan 99 root primary
spanning-tree vlan 999 root primary
```

> **On CoreSW-2**, use `router-id 1.1.1.2` and configure it as STP secondary root for VLANs 99 & 999 for redundancy.

---

### Step 4: WAN & Branch Office Routing (OSPF)

Each branch router connects to the Core via a serial/WAN link and runs OSPF to exchange routes dynamically.

#### HQ Edge Router

```cisco
enable
configure terminal
hostname HQ-Edge

! WAN link to Core
interface gig0/0
 ip address 10.255.0.2 255.255.255.252
 no shutdown
exit

! WAN link to Branch A
interface se0/0/0
 ip address 10.255.0.5 255.255.255.252
 clock rate 64000
 no shutdown
exit

! WAN link to Branch B
interface se0/0/1
 ip address 10.255.0.9 255.255.255.252
 clock rate 64000
 no shutdown
exit

! WAN link to Branch C
interface se0/1/0
 ip address 10.255.0.13 255.255.255.252
 clock rate 64000
 no shutdown
exit

! ─── OSPF ───
router ospf 1
 router-id 0.0.0.1
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 network 10.255.0.8 0.0.0.3 area 0
 network 10.255.0.12 0.0.0.3 area 0
exit
```

#### Branch-A Router

```cisco
enable
configure terminal
hostname Branch-A

! WAN uplink to HQ
interface se0/0/0
 ip address 10.255.0.6 255.255.255.252
 no shutdown
exit

! Local LAN
interface gig0/0
 ip address 10.2.10.1 255.255.255.0
 no shutdown
exit

! ─── OSPF ───
router ospf 1
 router-id 3.3.3.1
 network 10.255.0.4 0.0.0.3 area 0
 network 10.2.10.0 0.0.0.255 area 0
exit
```

> **Repeat** for Branch-B (`10.255.0.10`, LAN `10.3.10.0/24`) and Branch-C (`10.255.0.14`, LAN `10.4.10.0/24`) with unique router-ids.

---

### Step 5: Spanning Tree Protocol — Loop Prevention & Redundancy

STP is configured across the distribution and access layer to ensure loop-free Layer 2 topology while keeping backup links ready for failover.

#### Key Design Decisions

| Parameter | Setting | Rationale |
| :--- | :--- | :--- |
| **STP Mode** | PVST+ (default on Cisco) | Per-VLAN load balancing across redundant links |
| **Root Bridge** | Distribution switches (primary/secondary split) | Keeps root close to access layer |
| **PortFast** | Enabled on all access ports | Fast host connectivity on boot |
| **BPDU Guard** | Enabled on all access ports | Shuts port if rogue switch is connected |
| **EtherChannel** | LACP (active) between Distribution pairs | Aggregates bandwidth + hides STP topology changes |

#### BPDU Guard on Access Switches

```cisco
! Apply on all access switches
configure terminal
interface range fa0/1 - 24
 spanning-tree portfast
 spanning-tree bpduguard enable
exit
```

#### EtherChannel Between Distribution Pair (DistSW-A1 ↔ DistSW-A2)

```cisco
! On DistSW-A1
interface range fa0/23 - 24
 channel-group 1 mode active
exit

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99,999
exit

! On DistSW-A2 — same configuration
interface range fa0/23 - 24
 channel-group 1 mode active
exit

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99,999
exit
```

---

### Step 6: OSPF Verification & Failover Testing

OSPF ensures the network dynamically adapts if any link fails.

#### Verify OSPF Neighbors

```cisco
! Run on any router or L3 switch
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
```

#### Simulate Link Failure

1. Shut down the primary uplink between DistSW-A1 and CoreSW-1:

```cisco
! On DistSW-A1
interface gig0/3
 shutdown
exit
```

2. Verify traffic reroutes through the backup link via CoreSW-2:

```cisco
show ip route ospf
ping 10.1.99.1
```

3. Restore the link and confirm OSPF reconverges:

```cisco
interface gig0/3
 no shutdown
exit
show ip ospf neighbor
```

---

## 🧪 Verification & Testing Checklist

| # | Test | Expected Result | Command |
| :--- | :--- | :--- | :--- |
| 1 | **Inter-VLAN Routing** | PC in VLAN 10 can ping PC in VLAN 20 | `ping 10.1.20.10` from Engineering PC |
| 2 | **Cross-Branch Communication** | Branch-A PC can reach HQ Server Farm | `ping 10.1.99.10` from Branch-A |
| 3 | **OSPF Neighbor Adjacency** | All routers show FULL neighbor state | `show ip ospf neighbor` |
| 4 | **STP Root Verification** | Correct root bridge per VLAN | `show spanning-tree vlan 10` |
| 5 | **Redundancy Failover** | Traffic reroutes when primary link drops | Shut interface → `ping` still succeeds |
| 6 | **EtherChannel Status** | Port-channel shows "SU" (up, in use) | `show etherchannel summary` |
| 7 | **BPDU Guard** | Rogue switch connection shuts the port | `show spanning-tree inconsistentports` |
| 8 | **PortFast Verification** | Access ports show "edge" status | `show spanning-tree interface fa0/1 detail` |

---

## 📁 Repository Contents

| File | Description |
| :--- | :--- |
| `Enterprise_Network_Topology.pkt` | Cisco Packet Tracer lab file with full topology |
| `README.md` | This documentation file |

---

## 💡 Portfolio Summary

**Project: Enterprise Three-Tier Network Topology with Dynamic Routing & Redundancy**
**Tech Stack:** Cisco IOS, OSPF, STP (PVST+), VLANs, 802.1Q, VLSM, EtherChannel (LACP), Cisco Packet Tracer

**Overview:**
Designed and simulated a scalable, highly available enterprise network using the Cisco Three-Tier Hierarchical Model (Core, Distribution, Access). The architecture supports multiple branch offices interconnected via OSPF dynamic routing, ensuring automatic failover and route optimization across WAN links.

**Key Achievements:**
* Implemented a full Three-Tier hierarchical design (Core / Distribution / Access) using Cisco 3650, 3560, and 2960 switches to maximize scalability and fault isolation.
* Deployed OSPF across all routers and Layer 3 switches, enabling dynamic route convergence and seamless traffic rerouting upon link failure.
* Engineered Layer 2 redundancy using Spanning Tree Protocol (PVST+) with per-VLAN root bridge distribution and EtherChannel link aggregation for load-balanced, loop-free forwarding.
* Applied VLSM-based IP addressing to efficiently allocate subnets for departments, point-to-point WAN links, and management networks — minimizing address waste.
* Hardened access ports with PortFast and BPDU Guard to prevent topology disruption from unauthorized devices.
