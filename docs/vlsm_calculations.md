# VLSM Calculations — Full Subnetting Documentation

## Your Assigned Parameters

| Parameter | Value |
|---|---|
| **Public IP** | 52.155.254.115/13 |
| **Private IP (for VLSM)** | 172.23.209.0 |
| **Host Requirements** | See table below |

---

## Host Requirements Per Network

| Network | Label | Hosts Required |
|---|---|---|
| A | Network A | 27,976 |
| B | Network B | 11,837 |
| C | Network C | 1,114 |
| D | Network D | 3,965 |
| E | Network E | 3,639 |
| F | Network F | 64,031 |
| G | Network G | 9,103 |
| H | Network H | 303 |
| I | Network I | 68 |
| J | Network J | 622 |
| L | Network L | 9,684 |
| M | Network M | 1,769 |
| N | Network N | 1,584 |

> Networks attached to Routers 5, 6, 7, 8, 9 are **unlabeled** — assign any remaining subnets from the VLSM tree.

---

## Step 1 — Determine the Base Network

Your private IP: **172.23.209.0**

Since host requirements go up to 64,031 (Network F), you need at least a **/16** block to fit all subnets.

Working base: `172.23.0.0/16` → 65,534 usable hosts total

> ⚠️ Network F requires 64,031 hosts → needs /16 (65,534 usable). 
> This means Network F alone consumes almost the full /16.
> **Adjustment required**: Expand your working block to a /14 or split across two /15s depending on your total host count.

**Total hosts required across all networks:**
```
27,976 + 11,837 + 1,114 + 3,965 + 3,639 + 64,031 + 9,103 
+ 303 + 68 + 622 + 9,684 + 1,769 + 1,584 = ~135,695 hosts
```

Minimum block needed: **/15** (131,070 hosts — not enough) → use **/14** (262,142 usable hosts) ✅

**Working block: `172.20.0.0/14`** (covers 172.20.0.0 – 172.23.255.255)

---

## Step 2 — Order Networks Largest to Smallest

Sort by host requirement (VLSM rule: always allocate largest first):

| Priority | Network | Hosts Needed | Hosts Required (2^n - 2) | Prefix |
|---|---|---|---|---|
| 1 | F | 64,031 | 65,534 (2^16 - 2) | /16 |
| 2 | A | 27,976 | 32,766 (2^15 - 2) | /17 |
| 3 | B | 11,837 | 16,382 (2^14 - 2) | /18 |
| 4 | L | 9,684 | 16,382 (2^14 - 2) | /18 |
| 5 | G | 9,103 | 16,382 (2^14 - 2) | /18 |
| 6 | D | 3,965 | 4,094 (2^12 - 2) | /20 |
| 7 | E | 3,639 | 4,094 (2^12 - 2) | /20 |
| 8 | M | 1,769 | 2,046 (2^11 - 2) | /21 |
| 9 | N | 1,584 | 2,046 (2^11 - 2) | /21 |
| 10 | C | 1,114 | 2,046 (2^11 - 2) | /21 |
| 11 | J | 622 | 1,022 (2^10 - 2) | /22 |
| 12 | H | 303 | 510 (2^9 - 2) | /23 |
| 13 | I | 68 | 126 (2^7 - 2) | /25 |

---

## Step 3 — VLSM Allocation Table

Starting from `172.20.0.0/14`:

| Network | Subnet Address | Prefix | Subnet Mask | First Usable | Last Usable | Broadcast | Hosts |
|---|---|---|---|---|---|---|---|
| **F** | 172.20.0.0 | /16 | 255.255.0.0 | 172.20.0.1 | 172.20.255.254 | 172.20.255.255 | 65,534 |
| **A** | 172.21.0.0 | /17 | 255.255.128.0 | 172.21.0.1 | 172.21.127.254 | 172.21.127.255 | 32,766 |
| **B** | 172.21.128.0 | /18 | 255.255.192.0 | 172.21.128.1 | 172.21.191.254 | 172.21.191.255 | 16,382 |
| **L** | 172.21.192.0 | /18 | 255.255.192.0 | 172.21.192.1 | 172.21.255.254 | 172.21.255.255 | 16,382 |
| **G** | 172.22.0.0 | /18 | 255.255.192.0 | 172.22.0.1 | 172.22.63.254 | 172.22.63.255 | 16,382 |
| **D** | 172.22.64.0 | /20 | 255.255.240.0 | 172.22.64.1 | 172.22.79.254 | 172.22.79.255 | 4,094 |
| **E** | 172.22.80.0 | /20 | 255.255.240.0 | 172.22.80.1 | 172.22.95.254 | 172.22.95.255 | 4,094 |
| **M** | 172.22.96.0 | /21 | 255.255.248.0 | 172.22.96.1 | 172.22.103.254 | 172.22.103.255 | 2,046 |
| **N** | 172.22.104.0 | /21 | 255.255.248.0 | 172.22.104.1 | 172.22.111.254 | 172.22.111.255 | 2,046 |
| **C** | 172.22.112.0 | /21 | 255.255.248.0 | 172.22.112.1 | 172.22.119.254 | 172.22.119.255 | 2,046 |
| **J** | 172.22.120.0 | /22 | 255.255.252.0 | 172.22.120.1 | 172.22.123.254 | 172.22.123.255 | 1,022 |
| **H** | 172.22.124.0 | /23 | 255.255.254.0 | 172.22.124.1 | 172.22.125.254 | 172.22.125.255 | 510 |
| **I** | 172.22.126.0 | /25 | 255.255.255.128 | 172.22.126.1 | 172.22.126.126 | 172.22.126.127 | 126 |
| Router Links | 172.22.126.128+ | /30 | 255.255.255.252 | — | — | — | 2 each |

> 📝 Router-to-router point-to-point links use /30 subnets from the remaining space.

---

## Step 4 — Router Link Subnets (/30)

Each router-to-router serial or Ethernet link needs a /30 (2 usable addresses):

| Link | Subnet | Router A IP | Router B IP | Broadcast |
|---|---|---|---|---|
| R1 ↔ R3 | 172.22.126.128/30 | 172.22.126.129 | 172.22.126.130 | 172.22.126.131 |
| R1 ↔ R2 | 172.22.126.132/30 | 172.22.126.133 | 172.22.126.134 | 172.22.126.135 |
| R3 ↔ R9 | 172.22.126.136/30 | 172.22.126.137 | 172.22.126.138 | 172.22.126.139 |
| R4 ↔ R8 | 172.22.126.140/30 | 172.22.126.141 | 172.22.126.142 | 172.22.126.143 |
| R1 ↔ R4 | 172.22.126.144/30 | 172.22.126.145 | 172.22.126.146 | 172.22.126.147 |
| R2 ↔ R5 | 172.22.126.148/30 | 172.22.126.149 | 172.22.126.150 | 172.22.126.151 |
| R2 ↔ R6 | 172.22.126.152/30 | 172.22.126.153 | 172.22.126.154 | 172.22.126.155 |
| R10 (NAT outside) | 172.22.126.156/30 | 172.22.126.157 | 172.22.126.158 | 172.22.126.159 |

> Adjust these based on your actual topology connections.

---

## Step 5 — Unlabeled Network Allocation (Routers 5, 6, 7, 8, 9)

Remaining subnets from the VLSM tree are assigned to the unlabeled networks around Routers 5–9. Choose any reasonable size (e.g., /24 for small LAN segments):

| Router | Suggested Subnet | Size |
|---|---|---|
| Router 5 LAN | 172.22.127.0/24 | 254 hosts |
| Router 6 LAN | 172.23.0.0/24 | 254 hosts |
| Router 7 LAN | 172.23.1.0/24 | 254 hosts |
| Router 8 LAN | 172.23.2.0/24 | 254 hosts |
| Router 9 LAN | 172.23.3.0/24 | 254 hosts |

---

## VLSM Tree Diagram

```
172.20.0.0/14
├── 172.20.0.0/15
│   ├── 172.20.0.0/16 ──────────────────────── NET F  (65,534 hosts) ✅
│   └── 172.21.0.0/16
│       ├── 172.21.0.0/17 ───────────────────── NET A  (32,766 hosts) ✅
│       └── 172.21.128.0/17
│           ├── 172.21.128.0/18 ──────────────── NET B  (16,382 hosts) ✅
│           └── 172.21.192.0/18 ──────────────── NET L  (16,382 hosts) ✅
└── 172.22.0.0/15
    ├── 172.22.0.0/16
    │   ├── 172.22.0.0/17
    │   │   ├── 172.22.0.0/18 ────────────────── NET G  (16,382 hosts) ✅
    │   │   └── 172.22.64.0/18
    │   │       ├── 172.22.64.0/19
    │   │       │   ├── 172.22.64.0/20 ─────────── NET D  (4,094 hosts) ✅
    │   │       │   └── 172.22.80.0/20 ─────────── NET E  (4,094 hosts) ✅
    │   │       └── 172.22.96.0/19
    │   │           ├── 172.22.96.0/21 ──────────── NET M  (2,046 hosts) ✅
    │   │           ├── 172.22.104.0/21 ─────────── NET N  (2,046 hosts) ✅
    │   │           ├── 172.22.112.0/21 ─────────── NET C  (2,046 hosts) ✅
    │   │           ├── 172.22.120.0/22 ─────────── NET J  (1,022 hosts) ✅
    │   │           ├── 172.22.124.0/23 ─────────── NET H  (510 hosts)   ✅
    │   │           └── 172.22.126.0/24
    │   │               ├── 172.22.126.0/25 ──────── NET I  (126 hosts)   ✅
    │   │               └── 172.22.126.128/25 ─────── Router links (/30s)
    └── 172.23.0.0/16 ───────────────────────────── Unlabeled (R5-R9 LANs)
```

---

## Verification Checklist

- [ ] Each subnet contains enough usable IPs for required hosts
- [ ] No two subnets overlap
- [ ] Router interface IPs are from the first usable address of each subnet
- [ ] DHCP server excludes gateway IPs from the pool
- [ ] All /30 point-to-point links are from the remaining space
- [ ] VLSM tree is redrawn on chart paper (required for submission)
