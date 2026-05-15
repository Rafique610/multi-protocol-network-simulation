# 📸 Screenshots Guide — What to Capture & Where to Save

Follow this checklist to gather all screenshots needed for a complete GitHub portfolio.
Every screenshot should be **clear, full-window, and taken after protocols converge** (wait ~60s after opening the .pkt file).

---

## 📁 screenshots/ (root level)

### `topology_overview.png`
- **What**: Full Packet Tracer canvas showing the entire network
- **How**: Zoom out until the entire topology is visible → take screenshot
- **Tip**: Use Ctrl+Shift+- to zoom out in Packet Tracer

---

## 📁 screenshots/routing/

### `ospf_area1_routes.png`
- **Device**: Any router inside OSPF Area 1 (Block 1, Row 1) — e.g., Router 3
- **Command**: `show ip route ospf`
- **What to show**: OSPF routes prefixed with `O` and `O IA`

### `eigrp_routes.png`
- **Device**: Router 10 or any router inside EIGRP block
- **Command**: `show ip route eigrp`
- **What to show**: Routes prefixed with `D` (EIGRP)

### `rip_routes.png`
- **Device**: Any router in RIP domain
- **Command**: `show ip route rip`
- **What to show**: Routes prefixed with `R`

### `ospf_area2_routes.png`
- **Device**: Router 7 or 8 (inside OSPF Area 2)
- **Command**: `show ip route ospf`
- **What to show**: OSPF routes for Network L

### `ospf_neighbors.png`
- **Device**: Router 1 or Router 4
- **Command**: `show ip ospf neighbor`
- **What to show**: Neighbor table with State = FULL

### `eigrp_neighbors.png`
- **Device**: Router 1 or Router 10
- **Command**: `show ip eigrp neighbors`
- **What to show**: Neighbor entries with Uptime

### `redistribution_full_route_table.png`
- **Device**: Router 1 (knows routes from all domains via redistribution)
- **Command**: `show ip route`
- **What to show**: Mix of O, D, R prefixes — proof that redistribution works

### `redistribution_ping_test.png`
- **Device**: PC in OSPF Area 1 (e.g., in Network A or B)
- **Command**: `ping [IP of a host in RIP or EIGRP domain]`
- **What to show**: Successful ping across routing domains (!!!!! output)

---

## 📁 screenshots/dhcp/

### `dhcp_server_pools.png`
- **Device**: Click DHCP Server 2 (in EIGRP block) → Services → DHCP
- **What to show**: All configured pools (one per network), showing network/gateway/mask

### `dhcp_ip_assigned.png`
- **Device**: Any PC that gets IP via DHCP → Desktop → IP Configuration
- **What to show**: IP address, subnet mask, default gateway filled in automatically
- **Tip**: Set PC to DHCP, wait a few seconds, then screenshot

### `dhcp_server1_pools.png`
- **Device**: DHCP Server 1 (in OSPF Area 2 block) → Services → DHCP
- **What to show**: Pools for Network L, M, N

### `helper_address_config.png`
- **Device**: Any router that relays DHCP → CLI
- **Command**: `show running-config | include helper`
- **What to show**: `ip helper-address [dhcp_server_ip]` lines

---

## 📁 screenshots/nat/

### `nat_translations.png`
- **Device**: Router 10 → CLI
- **Command**: `show ip nat translations`
- **What to show**: Active translation entries (Inside Local → Inside Global)
- **Tip**: First ping from a host in Network G to trigger a translation entry

### `nat_statistics.png`
- **Device**: Router 10 → CLI
- **Command**: `show ip nat statistics`
- **What to show**: Total active translations, inside/outside interface confirmation

### `nat_interfaces.png`
- **Device**: Router 10 → CLI
- **Command**: `show ip interface brief`
- **What to show**: Both interfaces visible; confirm which is inside/outside

### `nat_ping_from_networkG.png`
- **Device**: A PC inside Network G → Desktop → Command Prompt
- **Command**: `ping [any external IP, e.g., a host in Network A]`
- **What to show**: Successful ping (proves NAT is translating outbound traffic)

---

## 📁 screenshots/acl/

### `acl_block_L_verified.png`
- **Device**: The specific blocked PC in Network L → Desktop → Command Prompt
- **Command**: `ping [WebServer_ip]`
- **What to show**: FAILED ping — `Request timed out` or `U.U.U.`

### `acl_permit_L_verified.png`
- **Device**: A DIFFERENT (non-blocked) PC in Network L → ping Web Server
- **What to show**: SUCCESSFUL ping — `!!!!!`

### `acl_block_E_verified.png`
- **Device**: Blocked PC in Network E → ping Data Server
- **What to show**: FAILED ping

### `acl_block_A_to_tftp.png`
- **Device**: Any PC in Network A → ping TFTP Server
- **What to show**: FAILED ping (entire Network A is blocked)

### `acl_permit_A_other_traffic.png`
- **Device**: Same PC in Network A → ping something that is NOT the TFTP server
- **What to show**: SUCCESSFUL ping (proving only TFTP traffic is blocked, not all traffic)

### `acl_show_accesslists.png`
- **Device**: Router where ACL is applied → CLI
- **Command**: `show access-lists`
- **What to show**: Hit counters incrementing on deny statements

---

## 📁 screenshots/vlsm/

### `vlsm_tree.png`
- **What**: Photo of your handwritten VLSM chart/paper
- **Tip**: Good lighting, flat surface, capture the full tree clearly
- **Alternative**: If you made a digital version, export it as PNG

---

## 📁 screenshots/connectivity/

### `end_to_end_ping_row1_to_row2.png`
- **Device**: PC in Row 1 (e.g., Network A) → ping PC in Row 2 (e.g., Network L or M)
- **What to show**: Successful cross-row connectivity

### `end_to_end_all_protocols.png`
- **Device**: PC in OSPF Area 1 → ping PC in EIGRP → ping PC in RIP
- **What to show**: Three successful pings in one terminal session

---

## Quick Screenshot Tips

1. **Wait for convergence** — open the .pkt file, wait 60 seconds, then verify with `show ip route` that all routes are present before screenshotting
2. **Use Simulation mode** carefully — Realtime mode is better for screenshots of final state
3. **Crop tightly** — focus on the relevant part of the CLI or topology
4. **Naming matters** — use the exact filenames listed above so README.md links work automatically
5. **Resolution** — Packet Tracer CLI screenshots should be legible; zoom in on the CLI window if needed
