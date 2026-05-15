# 🌐 Enterprise Multi-Protocol Network Simulation

![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocols](https://img.shields.io/badge/Protocols-OSPF%20%7C%20EIGRP%20%7C%20RIP-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-Computer%20Networks%20CL--3001-blue?style=for-the-badge)

> A fully simulated enterprise-grade network implementing multi-protocol routing, NAT, DHCP, ACLs, and VLSM subnetting across 5 routing domains — built in Cisco Packet Tracer.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Network Topology](#network-topology)
- [Addressing Scheme (VLSM)](#addressing-scheme-vlsm)
- [Routing Configuration](#routing-configuration)
- [Route Redistribution](#route-redistribution)
- [DHCP Configuration](#dhcp-configuration)
- [NAT Configuration](#nat-configuration)
- [Access Control Lists (ACLs)](#access-control-lists-acls)
- [Screenshots](#screenshots)
- [How to Run](#how-to-run)
- [Key Learnings](#key-learnings)

---

## Overview

This project simulates a **multi-site enterprise network** with heterogeneous routing environments — a common real-world scenario when companies merge, or when different departments run different routing protocols. The network spans **5 routing domains** connected via **route redistribution**, with centralized DHCP, NAT for a specific subnet, and Access Control Lists enforcing security policies.

### 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ROW 1 (Top)                                 │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐            │
│  │  OSPF Area 1 │   │   EIGRP 11   │   │     RIP      │            │
│  │  (Block 1)   │   │  (Block 2)   │   │  (Block 3)   │            │
│  │  Net A,B,C,  │   │  Net F,G,H   │   │  Net I,J     │            │
│  │  D,E         │   │  + NAT (R10) │   │              │            │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘            │
│         │    R3      R1    │    R2             │                    │
│         └──────────────────┴───────────────────┘                   │
│                         Redistribution                              │
└─────────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────────┐
│                         ROW 2 (Bottom)                              │
│  ┌──────────────┐                        ┌──────────────┐          │
│  │     RIP      │                        │  OSPF Area 2 │          │
│  │  (Block 1)   │      R4 connects       │  (Block 3)   │          │
│  │  Net M,N     │   ◄──────────────►     │  Net L       │          │
│  │  + TFTP Svr  │   OSPF A1 ↔ OSPF A2   │  + DHCP 1    │          │
│  └──────────────┘                        └──────────────┘          │
└─────────────────────────────────────────────────────────────────────┘
```

### ⚡ Feature Summary

| Feature | Details |
|---|---|
| **Routing Protocols** | OSPF (Area 0, 1, 2), EIGRP AS 11, RIPv2 |
| **Redistribution Points** | Router 1, 2, 3, 4 |
| **Subnetting** | VLSM across 14 named networks (A–N) |
| **DHCP** | 2 centralized servers covering all dynamic hosts |
| **NAT** | Overload (PAT) on Router 10 for Network G |
| **ACLs** | 3 security policies enforced |
| **Devices** | 10+ routers, 6 switches, 20+ end hosts, 4 servers |

---

## Network Topology

![Full Topology](screenshots/topology_overview.png)

The topology is divided into **5 functional blocks** across 2 rows:

| Block | Row | Protocol | Networks | Key Devices |
|---|---|---|---|---|
| Block 1 | Row 1 | OSPF Area 1 | A, B, C, D, E | Router 3, Web Server |
| Block 2 | Row 1 | EIGRP AS 11 | F, G, H | Router 10, DHCP 2 |
| Block 3 | Row 1 | RIP | I, J | Router 2, 5, 6, Data Server |
| Block 1 | Row 2 | RIP | M, N | Router 9, TFTP Server |
| Block 3 | Row 2 | OSPF Area 2 | L | Router 7, 8, DHCP 1 |

---

## Addressing Scheme (VLSM)

Variable Length Subnet Masking (VLSM) was applied to efficiently allocate IP space. Networks are ordered from **largest to smallest** host requirement before subnetting.

> 📄 See [`docs/vlsm_calculations.md`](docs/vlsm_calculations.md) for the full subnetting breakdown.

### Addressing Parameters

| Parameter | Value |
|---|---|
| **Public IP** | 52.155.254.115/13 |
| **Private Block (VLSM base)** | 172.20.0.0/14 |
| **Total usable hosts** | 262,142 |

### Network Summary — All Subnets

Networks allocated largest-first per VLSM rules. Base block `172.20.0.0/14` covers `172.20.0.0 – 172.23.255.255`.

| Net | Protocol Domain | Hosts Required | Prefix | Subnet Address | Subnet Mask | First Usable | Last Usable | Broadcast |
|---|---|---|---|---|---|---|---|---|
| **F** | EIGRP 11 | 64,031 | /16 | 172.20.0.0 | 255.255.0.0 | 172.20.0.1 | 172.20.255.254 | 172.20.255.255 |
| **A** | OSPF Area 1 | 27,976 | /17 | 172.21.0.0 | 255.255.128.0 | 172.21.0.1 | 172.21.127.254 | 172.21.127.255 |
| **B** | OSPF Area 1 | 11,837 | /18 | 172.21.128.0 | 255.255.192.0 | 172.21.128.1 | 172.21.191.254 | 172.21.191.255 |
| **L** | OSPF Area 2 | 9,684 | /18 | 172.21.192.0 | 255.255.192.0 | 172.21.192.1 | 172.21.255.254 | 172.21.255.255 |
| **G** | EIGRP 11 | 9,103 | /18 | 172.22.0.0 | 255.255.192.0 | 172.22.0.1 | 172.22.63.254 | 172.22.63.255 |
| **D** | OSPF Area 1 | 3,965 | /20 | 172.22.64.0 | 255.255.240.0 | 172.22.64.1 | 172.22.79.254 | 172.22.79.255 |
| **E** | OSPF Area 1 | 3,639 | /20 | 172.22.80.0 | 255.255.240.0 | 172.22.80.1 | 172.22.95.254 | 172.22.95.255 |
| **M** | RIP (Row 2) | 1,769 | /21 | 172.22.96.0 | 255.255.248.0 | 172.22.96.1 | 172.22.103.254 | 172.22.103.255 |
| **N** | RIP (Row 2) | 1,584 | /21 | 172.22.104.0 | 255.255.248.0 | 172.22.104.1 | 172.22.111.254 | 172.22.111.255 |
| **C** | OSPF Area 1 | 1,114 | /21 | 172.22.112.0 | 255.255.248.0 | 172.22.112.1 | 172.22.119.254 | 172.22.119.255 |
| **J** | RIP (Row 1) | 622 | /22 | 172.22.120.0 | 255.255.252.0 | 172.22.120.1 | 172.22.123.254 | 172.22.123.255 |
| **H** | EIGRP 11 | 303 | /23 | 172.22.124.0 | 255.255.254.0 | 172.22.124.1 | 172.22.125.254 | 172.22.125.255 |
| **I** | RIP (Row 1) | 68 | /25 | 172.22.126.0 | 255.255.255.128 | 172.22.126.1 | 172.22.126.126 | 172.22.126.127 |
| Router links | — | 2 each | /30 | 172.22.126.128+ | 255.255.255.252 | — | — | — |
| Spare (R5–R9 LANs) | — | — | /24s | 172.23.0.0/16 | — | — | — | — |

### VLSM Tree

![VLSM Tree](screenshots/vlsm/vlsm_tree.png)

The full binary allocation tree starting from `172.20.0.0/14`, split into two `/15` halves, then subdivided down to individual `/30` router links. See [`docs/vlsm_calculations.md`](docs/vlsm_calculations.md) for the complete working.

---

## Routing Configuration

### OSPF Area 1 — Block 1, Row 1

OSPF was configured with **Area 1** on all routers in the first block (Row 1). Router 1 and Router 3 serve as the boundary routers connecting to EIGRP and RIP domains respectively.

```cisco
! Example: Router in OSPF Area 1
router ospf 1
 network [network_address] [wildcard] area 1
 network [network_address] [wildcard] area 1
```

![OSPF Routing Table](screenshots/routing/ospf_area1_routes.png)

---

### EIGRP AS 11 — Block 2, Row 1

EIGRP Autonomous System **11** handles Networks F, G, and H. Router 10 sits inside this domain and performs NAT for Network G.

```cisco
! Example: Router in EIGRP 11
router eigrp 11
 network [network_address] [wildcard_mask]
 no auto-summary
```

![EIGRP Routing Table](screenshots/routing/eigrp_routes.png)

---

### RIP — Block 3 Row 1 & Block 1 Row 2

RIPv2 is used in two separate blocks. Both run the same protocol but are connected to different redistribution boundary routers.

```cisco
! Example: RIP configuration
router rip
 version 2
 network [network_address]
 no auto-summary
```

![RIP Routing Table](screenshots/routing/rip_routes.png)

---

### OSPF Area 2 — Block 3, Row 2

OSPF Area 2 handles Network L and connects back to OSPF Area 0 (backbone) via Router 4, which acts as the **ABR (Area Border Router)**.

```cisco
! Example: Router in OSPF Area 2
router ospf 1
 network [network_address] [wildcard] area 2
```

![OSPF Area 2 Routing Table](screenshots/routing/ospf_area2_routes.png)

---

## Route Redistribution

Redistribution is the most complex part of this project. Four routers act as boundaries between routing domains.

```
OSPF Area 1 ◄──── Router 1 ────► EIGRP 11
EIGRP 11    ◄──── Router 2 ────► RIP
OSPF Area 1 ◄──── Router 3 ────► RIP
OSPF Area 1 ◄──── Router 4 ────► OSPF Area 2
```

### Router 1 — EIGRP ↔ OSPF Area 1

```cisco
router ospf 1
 redistribute eigrp 11 subnets

router eigrp 11
 redistribute ospf 1 metric 10000 100 255 1 1500
```

### Router 2 — EIGRP ↔ RIP

```cisco
router eigrp 11
 redistribute rip metric 10000 100 255 1 1500

router rip
 version 2
 redistribute eigrp 11 metric 5
```

### Router 3 — OSPF Area 1 ↔ RIP

```cisco
router ospf 1
 redistribute rip subnets

router rip
 version 2
 redistribute ospf 1 metric 5
```

### Router 4 — OSPF Area 1 ↔ OSPF Area 2 (ABR)

```cisco
router ospf 1
 network [link_network] [wildcard] area 0
 network [area1_network] [wildcard] area 1
 network [area2_network] [wildcard] area 2
```

![Redistribution Verification](screenshots/routing/redistribution_ping_test.png)

---

## DHCP Configuration

Two centralized DHCP servers provide dynamic addressing to all hosts.

### DHCP Server 2 (EIGRP Block — serves Row 1)

Serves hosts in: **Networks A, B, C, D, E** (OSPF Area 1) + **Networks F, G, H** (EIGRP) + **Networks I, J** (RIP Row 1)

```
Pool Name     : [Network_Name]
Network       : [subnet_address]
Subnet Mask   : [mask]
Default GW    : [router_interface_ip]
DNS Server    : (optional)
```

### DHCP Server 1 (OSPF Area 2 Block — serves Row 2)

Serves hosts in: **Network L** (OSPF Area 2) + **Networks M, N** (RIP Row 2)

![DHCP Server Config](screenshots/dhcp/dhcp_server_pools.png)
![DHCP Lease Received](screenshots/dhcp/dhcp_ip_assigned.png)

> 🔁 **IP Helper Address** was configured on each router interface to forward DHCP requests across subnet boundaries:
> ```cisco
> interface [interface_id]
>  ip helper-address [dhcp_server_ip]
> ```

---

## NAT Configuration

**Network Address Translation (Overload / PAT)** is configured on **Router 10** for **Network G**.

- **Inside interface:** connects to Network G (private)
- **Outside interface:** connects toward the rest of the topology (public-facing)

```cisco
! Step 1: Define which addresses get translated
access-list 10 permit [network_G_address] [wildcard]

! Step 2: Create NAT pool or use interface overload
ip nat inside source list 10 interface [outside_interface] overload

! Step 3: Mark interfaces
interface [inside_interface]
 ip nat inside

interface [outside_interface]
 ip nat outside
```

### Verification

```cisco
show ip nat translations
show ip nat statistics
```

![NAT Translations](screenshots/nat/nat_translations.png)
![NAT Statistics](screenshots/nat/nat_statistics.png)

---

## Access Control Lists (ACLs)

Three security policies are enforced using **Extended ACLs**:

### ACL 1 — Block specific PC in Network L from Web Server

One PC in Network L is denied all access to the Web Server. All other hosts in Network L can still reach it.

```cisco
ip access-list extended BLOCK_L_TO_WEB
 deny   ip host [PC_L_ip] host [WebServer_ip]
 permit ip any any
```

| Test | Expected | Screenshot |
|---|---|---|
| Blocked PC → Web Server | ❌ Fail (U.U.U.) | below |
| Other PC → Web Server | ✅ Pass (!!!!!) | below |

![ACL block L verified](screenshots/acl/acl_block_L_verified.png)
![ACL permit L verified](screenshots/acl/acl_permit_L_verified.png)

---

### ACL 2 — Block specific PC in Network E from Data Server

One PC in Network E is denied access to the Data Server in Block 1. All other traffic from Network E is unaffected.

```cisco
ip access-list extended BLOCK_E_TO_DATA
 deny   ip host [PC_E_ip] host [DataServer_ip]
 permit ip any any
```

![ACL block E verified](screenshots/acl/acl_block_E_verified.png)

---

### ACL 3 — Block all Network A hosts from TFTP Server

Every host in Network A is blocked from reaching the TFTP Server. All other traffic from Network A (to any other destination) remains permitted — demonstrating that the ACL is surgically targeted, not a blanket block.

```cisco
ip access-list extended BLOCK_A_TO_TFTP
 deny   ip 172.21.0.0 0.0.127.255 host [TFTPServer_ip]
 permit ip any any
```

| Test | Expected | Screenshot |
|---|---|---|
| Any Network A host → TFTP Server | ❌ Fail (U.U.U.) | below |
| Any Network A host → other destination | ✅ Pass (!!!!!) | below |

![ACL block A to TFTP](screenshots/acl/acl_block_A_to_tftp.png)
![ACL permit A other traffic](screenshots/acl/acl_permit_A_other_traffic.png)

---

### ACL Hit Counter Verification

`show access-lists` confirms deny statements are incrementing — proving traffic is actually hitting the rules, not just bypassing them.

```cisco
show access-lists
```

![ACL show access-lists](screenshots/acl/acl_show_accesslists.png)

---

## Screenshots

### Connectivity Tests
| Test | Result |
|---|---|
| Cross-domain ping (OSPF ↔ EIGRP) | ✅ |
| Cross-domain ping (EIGRP ↔ RIP) | ✅ |
| Cross-domain ping (Row 1 ↔ Row 2) | ✅ |
| DHCP lease acquisition | ✅ |
| NAT translation active | ✅ |
| ACL blocks enforced | ✅ |

> 📁 All screenshots are organized in the [`screenshots/`](screenshots/) folder by category.

---

## How to Run

### Requirements
- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) **v8.2.2 or above**
- Free NetAcad account (to download Packet Tracer)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/Rafique610/multi-protocol-network-simulation.git

# 2. Open Packet Tracer
# 3. File → Open → select the .pkt file

# 4. Wait for all routing protocols to converge (~30–60 seconds)
#    Watch the link lights turn green

# 5. Open any PC → Desktop → Command Prompt
#    ping [destination_ip]   ← test connectivity

# 6. To verify routing tables:
#    Click any router → CLI → show ip route

# 7. To verify NAT:
#    Click Router 10 → CLI → show ip nat translations
```

### Useful Verification Commands

```cisco
show ip route                    ! Full routing table
show ip ospf neighbor            ! OSPF adjacencies
show ip eigrp neighbors          ! EIGRP neighbors
show ip rip database             ! RIP learned routes
show ip nat translations         ! Active NAT entries
show access-lists                ! ACL hit counts
show ip dhcp binding             ! DHCP leases
```

---

## Key Learnings

Working through this project built practical understanding of:

1. **VLSM** — allocating IP space efficiently by fitting subnets to actual host requirements rather than using fixed-length masks
2. **Protocol Differences** — OSPF's link-state vs EIGRP's hybrid vs RIP's distance-vector: each has real tradeoffs in convergence speed and scalability
3. **Route Redistribution** — connecting heterogeneous routing domains is non-trivial; metric translation between protocols (especially EIGRP's composite metric) requires careful planning
4. **OSPF Multi-Area** — Area Border Routers summarize routes between areas, reducing LSA flooding in large networks
5. **NAT/PAT** — how private RFC 1918 space maps to public addresses, and why `ip nat inside source list ... overload` is the most common enterprise deployment
6. **ACLs** — the importance of the implicit `deny any` at the end, and why `permit ip any any` must be explicit when you need it
7. **DHCP Relay** — `ip helper-address` is what makes centralized DHCP work across routed boundaries

---

## 📁 Repository Structure

```
.
├── README.md                        ← You are here
├── enterprise-multiprotocol-network.pkt  ← Packet Tracer simulation file
├── docs/
│   └── vlsm_calculations.md         ← Full VLSM working & subnet table
├── configs/
│   ├── router1_config.txt           ← Extracted router configs (optional)
│   ├── router2_config.txt
│   └── ...
└── screenshots/
    ├── topology_overview.png
    ├── routing/
    │   ├── ospf_area1_routes.png
    │   ├── eigrp_routes.png
    │   ├── rip_routes.png
    │   ├── ospf_area2_routes.png
    │   └── redistribution_ping_test.png
    ├── dhcp/
    │   ├── dhcp_server_pools.png
    │   └── dhcp_ip_assigned.png
    ├── nat/
    │   ├── nat_translations.png
    │   └── nat_statistics.png
    ├── acl/
    │   ├── acl_block_verified.png
    │   └── acl_permit_verified.png
    ├── vlsm/
    │   └── vlsm_tree.png
    └── connectivity/
        └── end_to_end_ping.png
```

---

## Author

**Muhammad Rafique** — 23I-0747  
BS Computer Science — FAST NUCES  
Course: Computer Networks (CL-3001) — Fall 2025

---

*Built with Cisco Packet Tracer 8.2.2*
