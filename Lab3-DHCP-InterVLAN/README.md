# DHCP Server Configuration with Inter-VLAN Routing

## TechNova GmbH — Network Infrastructure Lab

### Overview
This lab simulates a segmented corporate network for TechNova GmbH, where three departments (Sales, IT, and HR) use separate VLAN broadcast domains on a single switch. A router performs inter-VLAN routing using Router-on-a-Stick (802.1Q sub-interfaces), and a centralized DHCP server automatically assigns IP addresses to each department's subnet via DHCP relay (IP helper). Routing between VLANs is enabled, so the VLANs alone do not restrict interdepartment traffic.

### Objective
To design and implement a multi-VLAN network where:
- Devices in different departments use separate VLANs for traffic management
- Hosts automatically receive IP configuration from a central DHCP server, regardless of which VLAN they belong to
- Routing between VLANs is enabled through router sub-interfaces

### Topology

[Open the Packet Tracer project](DHCP.pkt). The VLAN, trunk, router, and DHCP screenshots below show selected settings from the simulation.

| Device | Role |
|---|---|
| Router0 (2911) | Inter-VLAN routing (Router-on-a-Stick) |
| Switch0 (2960) | VLAN segmentation, trunking |
| Server0 | DHCP server |
| PC0, PC1, PC2 | End devices — one per VLAN |

### VLAN / Subnet Plan
| VLAN ID | Name | Subnet | Gateway | DHCP Pool Start |
|---|---|---|---|---|
| 10 | Sales | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.10 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.10 |
| 30 | HR | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 |

DHCP server static IP: `192.168.10.2` (VLAN 10), gateway `192.168.10.1`.

### Key Configuration Steps
1. Created VLANs 10, 20, and 30 on the switch and named them Sales, IT, and HR.
2. Assigned switch access ports to their respective VLANs.
3. Configured the switch port facing the router as a trunk (`switchport mode trunk`, allowed VLAN all).
4. Configured router sub-interfaces (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.30`) with 802.1Q encapsulation and gateway IPs for each VLAN.
5. Enabled the physical `Gi0/0` interface with `no shutdown`.
6. Configured the DHCP server with a static IP and created a DHCP pool per VLAN (gateway, start address, subnet mask, max users).
7. Configured `ip helper-address 192.168.10.2` on the VLAN 20 and 30 sub-interfaces so DHCP requests from those VLANs are relayed to the server (VLAN 10 reaches it directly, no relay needed there).
8. Set each PC's IP configuration to DHCP and verified assigned addresses with `ipconfig`.
9. Tested inter-VLAN connectivity with `ping` between hosts on different VLANs.

### Verification
- `ipconfig` on each PC confirms an IP address, subnet mask, and default gateway matching its VLAN's pool.
- Successful `ping` between PCs on different VLANs (e.g., VLAN 10 → VLAN 20) confirms inter-VLAN routing is working.
- `show vlan brief` on the switch confirms correct port-to-VLAN assignment.
- `show ip interface brief` on the router confirms all sub-interfaces are up/up.

### Recorded checks

| Source | Destination or setting | Expected | Observed in screenshot | Evidence |
|---|---|---|---|---|
| Router0 | Gi0/0.10, .20, .30 | Up/up with .10.1, .20.1, .30.1 gateways | All three shown up/up | [Router interfaces](04-router-subinterfaces.png) |
| PC0, PC1, PC2 | DHCP addresses | Address and gateway from each VLAN pool | IP configuration screenshots saved | [PC0](06-pc0-ipconfig.heic), [PC1](07-pc1-ipconfig.png), [PC2](08-pc2-ipconfig.png) |
| PC to another VLAN | ICMP ping | Replies | Ping screenshot saved | [Cross-VLAN ping](09-ping-crossvlan.heic) |

To reproduce, open `DHCP.pkt`, renew DHCP on each PC, inspect its address and gateway, then ping a host in another VLAN. Also check `show vlan brief` and `show interfaces trunk` on the switch and `show ip interface brief` on the router. The saved screenshots document selected checks; they do not establish every possible path or DHCP lease behavior.

### Skills Demonstrated
- VLAN creation and port assignment
- 802.1Q trunking
- Router-on-a-Stick inter-VLAN routing
- DHCP server pool configuration
- DHCP relay (IP helper-address)
- Network verification and troubleshooting (ipconfig, ping, show commands)

### Files in this Lab
- [DHCP.pkt](DHCP.pkt) — Packet Tracer project file
- [VLAN configuration](02-vlan-config.png), [trunk configuration](03-trunk-config.heic), and [DHCP pools](05-dhcp-pools.heic) — configuration evidence
- [PC address and ping screenshots](09-ping-crossvlan.heic) — selected traffic evidence

Some source images are HEIC files and have `.heic` extensions to match their actual format. A viewer with HEIC support may be needed to open them.

---
*Part of the TechNova GmbH networking lab series.*
