<div align="center">

# 🌐 Enterprise Multi-Protocol Network Simulation

<p>
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white"/>
  <img src="https://img.shields.io/badge/OSPF-Multi--Area-0F6E56?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/EIGRP-AS%2011-185FA5?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/RIPv2-Dual--Domain-993C1D?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/NAT-PAT%20Overload-E07B00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/ACL-Extended-6A1B9A?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/DHCP-Centralized-2E7D32?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/VLSM-13%20Subnets-B71C1C?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge"/>
</p>

*A production-grade network simulation spanning five routing domains, three IGP protocols, centralized services, NAT boundaries, and host-level access control — built entirely in Cisco Packet Tracer.*

---

[![Topology](screenshots/topology_overview.png)](screenshots/topology_overview.png)

</div>

---

## 📋 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Routing Design](#-routing-design)
- [Redistribution Strategy](#-redistribution-strategy)
- [Network Segmentation (VLSM)](#-network-segmentation-vlsm)
- [Service Integration](#-service-integration)
- [Security Policy (ACLs)](#-security-policy-acls)
- [Verification & Testing](#-verification--testing)
- [How to Open](#-how-to-open)
- [Repository Structure](#-repository-structure)
- [License](#-license)

---

## 🏗 Architecture Overview

This simulation models a realistic multi-domain enterprise network — the kind that emerges when organizations grow organically, acquire other networks, or deliberately segment infrastructure by function. Three routing protocols operate within their own domains and are stitched together at controlled boundary points through policy-driven redistribution.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   OSPF Area 1            EIGRP AS 11              RIP (Row 1)           │
│   Networks A,B,C,D,E     Networks F,G,H            Networks I,J         │
│                                                                         │
│        R3 ─────────────── R1 ─────────────── R2                         │
│        │                  │                  │                          │
│   (OSPF↔RIP)        (OSPF↔EIGRP)        (EIGRP↔RIP)                   │
│                           │                                             │
│                           R4    (OSPF Area 1 ↔ OSPF Area 2)            │
│                           │                                             │
│   RIP (Row 2)             │             OSPF Area 2                     │
│   Networks M,N ───────────┘             Network L                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

| Domain | Protocol | Networks | Boundary Routers |
|:---|:---|:---|:---|
| 🟢 Core Enterprise | OSPF Area 1 | A, B, C, D, E | R1, R3 |
| 🔵 Transit / NAT Zone | EIGRP AS 11 | F, G, H | R1, R2, R10 |
| 🔴 Legacy / Edge (Row 1) | RIPv2 | I, J | R2, R5, R6 |
| 🟣 Remote Site | OSPF Area 2 | L | R4, R7, R8 |
| 🔴 Legacy / Edge (Row 2) | RIPv2 | M, N | R3, R9 |

> **13 networks · 10 routers · 4 redistribution boundaries · 262,142 addressable hosts**

---

## 🔀 Routing Design

### Why Three Protocols?

The multi-protocol design reflects real-world enterprise scenarios:

- **OSPF** at the core — fast convergence, link-state accuracy, and scalability for the densest subnet block
- **EIGRP** in the transit zone — Cisco's composite metric (bandwidth, delay, reliability, load, MTU) enables fine-grained traffic engineering beyond simple hop count
- **RIPv2** at the edges — simplicity is acceptable where the network is small, stable, and rarely changes

---

### OSPF — Multi-Area (Areas 1 and 2)

OSPF is split across two areas with **Router 4** acting as the Area Border Router (ABR). Area 1 carries the densest subnets (A through E), while Area 2 isolates Network L as a distinct administrative segment. The ABR summarizes inter-area routes, containing LSA flooding within each area independently.

```cisco
! Core routers — Area 1
router ospf 1
 network 172.21.0.0   0.0.127.255 area 1    ! Network A
 network 172.21.128.0 0.0.63.255  area 1    ! Network B
 network 172.22.112.0 0.0.7.255   area 1    ! Network C
 network 172.22.64.0  0.0.15.255  area 1    ! Network D
 network 172.22.80.0  0.0.15.255  area 1    ! Network E

! Router 4 (ABR) — bridges Area 1 and Area 2
router ospf 1
 network [r4_area1_link] [wildcard] area 1
 network [r4_area2_link] [wildcard] area 2
```

| Screenshot | Description |
|:---|:---|
| ![OSPF Area 1 Routes](screenshots/routing/ospf_area1_routes.png) | **OSPF Area 1** — routing table showing O-type prefixes for Networks A–E |
| ![OSPF Area 2 Routes](screenshots/routing/ospf_area2_routes.png) | **OSPF Area 2** — inter-area routes visible via the ABR |
| ![OSPF Neighbors](screenshots/routing/ospf_neighbors.png) | **OSPF Neighbor Table** — all adjacencies confirmed in FULL state |

---

### EIGRP — Autonomous System 11

EIGRP handles the transit block containing Networks F, G, and H. **Network G** is the NAT boundary — hosts use private RFC 1918 addressing internally but are translated before reaching the wider topology. `no auto-summary` prevents classful aggregation from hiding VLSM prefixes.

```cisco
router eigrp 11
 network 172.20.0.0   0.0.255.255   ! Network F
 network 172.22.0.0   0.0.63.255    ! Network G (NAT boundary)
 network 172.22.124.0 0.0.1.255     ! Network H
 no auto-summary
```

| Screenshot | Description |
|:---|:---|
| ![EIGRP Routes](screenshots/routing/eigrp_routes.png) | **EIGRP Routing Table** — D-type prefixes for Networks F, G, H |
| ![EIGRP Neighbors](screenshots/routing/eigrp_neighbors.png) | **EIGRP Neighbor Table** — peer adjacencies with uptime |

---

### RIPv2 — Dual Domain

RIP runs independently in two isolated domains — **Row 1** (Networks I, J) and **Row 2** (Networks M, N). They share the same protocol but have no direct adjacency; they connect only through redistribution at their respective boundary routers.

```cisco
router rip
 version 2
 network [network_address]
 no auto-summary     ! Critical — prevents classful masking of VLSM subnets
```

![RIP Routing Table](screenshots/routing/rip_routes.png)

---

## 🔁 Redistribution Strategy

Redistribution is the most architecturally significant element of this design. Four routers act as domain boundaries, each performing **bidirectional metric translation** between two protocols.

> **The core challenge:** OSPF uses cost (bandwidth-derived), EIGRP uses a composite metric (5 K-values), and RIP uses hop count. These are fundamentally incompatible — seed metrics must be assigned manually at every boundary.

```
R1:  OSPF Area 1  ◄──────────────────────►  EIGRP AS 11
R2:  EIGRP AS 11  ◄──────────────────────►  RIP (Row 1)
R3:  OSPF Area 1  ◄──────────────────────►  RIP (Row 2)
R4:  OSPF Area 1  ◄──────────────────────►  OSPF Area 2  (ABR — no metric translation)
```

---

### Router 1 — OSPF ↔ EIGRP

```cisco
router ospf 1
 redistribute eigrp 11 subnets metric-type 1

router eigrp 11
 redistribute ospf 1 metric 10000 100 255 1 1500
 ! bw=10000 kbps · delay=100 · reliability=255 · load=1 · MTU=1500
```

### Router 2 — EIGRP ↔ RIP (Row 1)

```cisco
router eigrp 11
 redistribute rip metric 10000 100 255 1 1500

router rip
 version 2
 redistribute eigrp 11 metric 5
```

### Router 3 — OSPF ↔ RIP (Row 2)

```cisco
router ospf 1
 redistribute rip subnets metric-type 1

router rip
 version 2
 redistribute ospf 1 metric 5
```

### Router 4 — OSPF Area 1 ↔ OSPF Area 2 (ABR)

Same protocol, same process ID — no metric translation needed. Router 4 advertises routes between areas, filtered by area boundaries.

```cisco
router ospf 1
 network [backbone_link] [wildcard] area 0
 network [area1_link]    [wildcard] area 1
 network [area2_link]    [wildcard] area 2
```

| Screenshot | Description |
|:---|:---|
| ![Redistribution Ping](screenshots/routing/redistribution_ping_test.png) | **Cross-domain reachability** — ping traversing protocol boundaries |
| ![Full Route Table](screenshots/routing/redistribution_full_route_table.png) | **Consolidated routing table** — O, D, and R prefixes coexisting post-convergence |

---

## 📐 Network Segmentation (VLSM)

All 13 named networks are carved from a single private block using **Variable Length Subnet Masking**, allocated largest-first to minimize wasted address space.

> **Private Block:** `172.20.0.0/14` — covers `172.20.0.0` through `172.23.255.255` · **262,142 usable hosts**

| Net | Hosts Needed | Prefix | Subnet | Mask | Usable Range | Broadcast |
|:---:|---:|:---:|:---|:---|:---|:---|
| **F** | 64,031 | /16 | 172.20.0.0 | 255.255.0.0 | .0.1 – .255.254 | 172.20.255.255 |
| **A** | 27,976 | /17 | 172.21.0.0 | 255.255.128.0 | .0.1 – .127.254 | 172.21.127.255 |
| **B** | 11,837 | /18 | 172.21.128.0 | 255.255.192.0 | .128.1 – .191.254 | 172.21.191.255 |
| **L** | 9,684 | /18 | 172.21.192.0 | 255.255.192.0 | .192.1 – .255.254 | 172.21.255.255 |
| **G** | 9,103 | /18 | 172.22.0.0 | 255.255.192.0 | .0.1 – .63.254 | 172.22.63.255 |
| **D** | 3,965 | /20 | 172.22.64.0 | 255.255.240.0 | .64.1 – .79.254 | 172.22.79.255 |
| **E** | 3,639 | /20 | 172.22.80.0 | 255.255.240.0 | .80.1 – .95.254 | 172.22.95.255 |
| **M** | 1,769 | /21 | 172.22.96.0 | 255.255.248.0 | .96.1 – .103.254 | 172.22.103.255 |
| **N** | 1,584 | /21 | 172.22.104.0 | 255.255.248.0 | .104.1 – .111.254 | 172.22.111.255 |
| **C** | 1,114 | /21 | 172.22.112.0 | 255.255.248.0 | .112.1 – .119.254 | 172.22.119.255 |
| **J** | 622 | /22 | 172.22.120.0 | 255.255.252.0 | .120.1 – .123.254 | 172.22.123.255 |
| **H** | 303 | /23 | 172.22.124.0 | 255.255.254.0 | .124.1 – .125.254 | 172.22.125.255 |
| **I** | 68 | /25 | 172.22.126.0 | 255.255.255.128 | .126.1 – .126.126 | 172.22.126.127 |
| Router links | 2 each | /30 | 172.22.126.128+ | 255.255.255.252 | — | — |
| R5–R9 LANs | — | /24s | 172.23.0.0/16 | — | spare block | — |

![VLSM Allocation Tree](screenshots/vlsm/vlsm_tree.png)

📄 Full binary tree and allocation working: [`docs/vlsm_calculations.md`](docs/vlsm_calculations.md)

---

## ⚙️ Service Integration

### DHCP — Centralized, Cross-Domain Delivery

Rather than running DHCP locally per subnet, **two centralized servers** handle dynamic addressing for the entire topology. Every router interface facing a client subnet uses `ip helper-address` to intercept broadcast DHCP Discovers and forward them as unicast to the appropriate server.

| Server | Location | Serves |
|:---|:---|:---|
| **DHCP Server 2** | EIGRP block | Row 1 — Networks A through J (OSPF + EIGRP + RIP) |
| **DHCP Server 1** | OSPF Area 2 | Row 2 — Networks L, M, N |

```cisco
! Applied on every router interface facing a client subnet
interface GigabitEthernet0/0
 ip helper-address [dhcp_server_ip]
```

Each server holds one pool per subnet, with the default gateway pointing back to the local router interface — ensuring return traffic routes correctly after address assignment.

| Screenshot | Description |
|:---|:---|
| ![DHCP Server Pools](screenshots/dhcp/dhcp_server_pools.png) | **DHCP Server 2 pools** — one pool per subnet, Row 1 |
| ![DHCP Server 1 Pools](screenshots/dhcp/dhcp_server1_pools.png) | **DHCP Server 1 pools** — one pool per subnet, Row 2 |
| ![IP Assigned via DHCP](screenshots/dhcp/dhcp_ip_assigned.png) | **Successful DHCP lease** — host receives IP, gateway, and DNS |
| ![Helper Address Config](screenshots/dhcp/helper_address_config.png) | **`ip helper-address`** relay configured on router interface |

---

### NAT — Address Translation at the EIGRP Boundary

Network G (`172.22.0.0/18`) uses private RFC 1918 addressing internally but communicates with the rest of the topology through **Router 10**, which performs **PAT (NAT Overload)**. All outbound sessions from Network G are translated to Router 10's outside interface IP, masking internal addressing from the wider network.

```cisco
! Step 1 — Define the inside address space to translate
access-list 10 permit 172.22.0.0 0.0.63.255

! Step 2 — Enable PAT: all sessions share the outside interface IP
ip nat inside source list 10 interface GigabitEthernet0/1 overload

! Step 3 — Mark the NAT boundary
interface GigabitEthernet0/0
 ip nat inside          ! Faces Network G (private)

interface GigabitEthernet0/1
 ip nat outside         ! Faces the rest of the topology
```

The NAT table maintains a stateful per-session mapping of each inside local (private IP + port) to the single inside global IP with a unique port — one public IP services all internal sessions simultaneously.

![NAT Translation Table](screenshots/nat/nat_translations.png)
![NAT Statistics](screenshots/nat/nat_statistics.png)

---

## 🔒 Security Policy (ACLs)

Three **extended ACLs** enforce host-level and network-level access restrictions. Each is applied **inbound** on the interface closest to the source — filtering traffic at the entry point before it traverses the network.

---

### ACL 1 — Network L → Web Server (Single Host Block)

A specific host in Network L is denied access to the Web Server. All other hosts on the same subnet remain unaffected — demonstrating surgical, per-host policy without disrupting surrounding traffic.

```cisco
ip access-list extended BLOCK_L_TO_WEB
 deny   ip host 172.21.192.[x] host [WebServer_ip]
 permit ip any any
```

| Screenshot | Description |
|:---|:---|
| ![ACL Block L](screenshots/acl/acl_block_L_verified.png) | **Blocked host** — Web Server unreachable (request timed out) |
| ![ACL Permit L](screenshots/acl/acl_permit_L_verified.png) | **Adjacent host** — Web Server reachable, confirming selective enforcement |

---

### ACL 2 — Network E → Data Server (Single Host Block)

One host in Network E is denied access to the Data Server in OSPF Area 1. The deny operates at the IP layer — blocking all protocol access to that destination, not just specific ports.

```cisco
ip access-list extended BLOCK_E_TO_DATA
 deny   ip host 172.22.80.[x] host [DataServer_ip]
 permit ip any any
```

![ACL Block E](screenshots/acl/acl_block_E_verified.png)

---

### ACL 3 — Network A → TFTP Server (Subnet-Wide Block)

The entire Network A (`172.21.0.0/17`) is blocked from reaching the TFTP Server. All other destinations remain accessible — the `permit ip any any` restricts only the specific server, not the subnet's broader outbound access.

```cisco
ip access-list extended BLOCK_A_TO_TFTP
 deny   ip 172.21.0.0 0.0.127.255 host [TFTPServer_ip]
 permit ip any any
```

| Screenshot | Description |
|:---|:---|
| ![ACL Block A TFTP](screenshots/acl/acl_block_A_to_tftp.png) | **Network A → TFTP Server** — blocked as expected |
| ![ACL Permit A Other](screenshots/acl/acl_permit_A_other_traffic.png) | **Network A → other destinations** — traffic flows normally |
| ![ACL Hit Counters](screenshots/acl/acl_show_accesslists.png) | **`show access-lists`** — incrementing hit counts confirm all rules are actively enforced |

---

## ✅ Verification & Testing

Full end-to-end reachability confirmed across all protocol boundaries after redistribution convergence.

### Connectivity Test Matrix

| Test | Source → Destination | Protocol Boundary Crossed | Result |
|:---|:---|:---|:---:|
| OSPF Area 1 → EIGRP | Network A → Network F | OSPF ↔ EIGRP | ✅ |
| EIGRP → RIP (Row 1) | Network G → Network I | EIGRP ↔ RIP | ✅ |
| OSPF Area 1 → RIP (Row 2) | Network B → Network M | OSPF ↔ RIP | ✅ |
| Row 1 → OSPF Area 2 | Network E → Network L | RIP → EIGRP → OSPF | ✅ |
| DHCP assignment across domains | All 13 networks | Cross-domain relay | ✅ |
| NAT translation active | Network G outbound | PAT at R10 | ✅ |
| ACL blocks enforced | L→Web, E→Data, A→TFTP | Per-host / per-subnet | ✅ |
| ACL selective — adjacent hosts pass | Same subnets as blocked hosts | — | ✅ |

### End-to-End Screenshots

| Screenshot | Description |
|:---|:---|
| ![End to End All Protocols](screenshots/connectivity/end_to_end_all_protocols.png) | **Full cross-protocol reachability** — pings succeeding across all five domains |
| ![End to End Row1 to Row2](screenshots/connectivity/end_to_end_ping_row1_to_row2.png) | **Row 1 → Row 2** — traffic traversing the complete redistribution chain |

### Key Verification Commands

```cisco
show ip route                     ! O, D, R prefixes confirm cross-domain learning
show ip ospf neighbor             ! Expected state: FULL on all adjacencies
show ip eigrp neighbors           ! Peer table with hold-time and uptime
show ip nat translations          ! Active PAT sessions from Network G
show access-lists                 ! Hit counters per deny/permit line
show ip dhcp binding              ! Active leases per pool
```

---

## 🚀 How to Open

**Requires:** [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) **v8.2.2 or later** *(free with a NetAcad account)*

```bash
git clone https://github.com/Rafique610/multi-protocol-network-simulation.git
cd multi-protocol-network-simulation
```

Open `enterprise-multiprotocol-network.pkt` in Packet Tracer.

> ⏳ **Allow 30–60 seconds** for protocol convergence after opening. Link lights will turn green and routing tables will fully populate across all domains — run verification tests only after convergence completes.

---

## 📁 Repository Structure

```
multi-protocol-network-simulation/
│
├── enterprise-multiprotocol-network.pkt     ← Main simulation file
│
├── docs/
│   └── vlsm_calculations.md                 ← Full binary tree & subnet working
│
├── configs/
│   ├── router1_config.txt                   ← OSPF ↔ EIGRP redistribution
│   ├── router2_config.txt                   ← EIGRP ↔ RIP redistribution
│   ├── router10_nat_config.txt              ← NAT overload (PAT) configuration
│   └── acl_configurations.txt               ← All three extended ACL policies
│
└── screenshots/
    ├── topology_overview.png
    ├── routing/
    │   ├── ospf_area1_routes.png
    │   ├── ospf_area2_routes.png
    │   ├── ospf_neighbors.png
    │   ├── eigrp_routes.png
    │   ├── eigrp_neighbors.png
    │   ├── rip_routes.png
    │   ├── redistribution_ping_test.png
    │   └── redistribution_full_route_table.png
    ├── dhcp/
    │   ├── dhcp_server_pools.png
    │   ├── dhcp_server1_pools.png
    │   ├── dhcp_ip_assigned.png
    │   └── helper_address_config.png
    ├── nat/
    │   ├── nat_translations.png
    │   └── nat_statistics.png
    ├── acl/
    │   ├── acl_block_L_verified.png
    │   ├── acl_permit_L_verified.png
    │   ├── acl_block_E_verified.png
    │   ├── acl_block_A_to_tftp.png
    │   ├── acl_permit_A_other_traffic.png
    │   └── acl_show_accesslists.png
    ├── vlsm/
    │   └── vlsm_tree.png
    └── connectivity/
        ├── end_to_end_all_protocols.png
        └── end_to_end_ping_row1_to_row2.png
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

You are free to use, reference, and build upon this work for educational and personal purposes, with attribution.

---

<div align="center">

**Muhammad Rafique**  
BS Computer Science · FAST NUCES Islamabad

[![GitHub](https://img.shields.io/badge/GitHub-Rafique610-181717?style=flat-square&logo=github)](https://github.com/Rafique610)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

</div>
