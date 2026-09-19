# TechNova GmbH Networking Labs

Cisco Packet Tracer labs for a fictional small business network. The labs cover VLANs, inter-VLAN routing, DHCP relay, access control lists, a DMZ, and ASA firewall policies. Each lab is a separate simulation; VLAN numbers and subnets are reused with different roles across labs.

## Open a lab

Install Cisco Packet Tracer 8.x, download this repository, and open the linked `.pkt` file. The screenshots record selected configuration and traffic checks. They are evidence of those checks, not a substitute for inspecting the saved device configuration in Packet Tracer.

| Lab | Focus | Packet Tracer file | Documentation |
|---|---|---|---|
| Office network | IT and HR VLANs, router-on-a-stick, DHCP | [My net1.pkt](My%20net1.pkt) | This page |
| Lab 2 | Extended ACLs and a DMZ | [ACL-DMZ.pkt](Lab2-ACLs-DMZ/ACL-DMZ.pkt) | [Lab 2 README](Lab2-ACLs-DMZ/README.md) |
| Lab 3 | Three VLANs and centralized DHCP relay | [DHCP.pkt](Lab3-DHCP-InterVLAN/DHCP.pkt) | [Lab 3 README](Lab3-DHCP-InterVLAN/README.md) |
| Lab 5 | ASA inside, DMZ, and outside zones | [ASA-Firewall.pkt](Lab5-ASA-Firewall/ASA-Firewall.pkt) | [Lab 5 README](Lab5-ASA-Firewall/README.md) |

## Office network

The main simulation uses a Cisco ISR4331 router, a 3650 core switch, two 2960 access switches, a DHCP server, and four PCs. [The topology screenshot](Screenshots/05-Final-Topology.png) shows the device layout.

| VLAN | Role | Subnet | Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 99 | Management, listed in the original plan | 192.168.99.0/24 | 192.168.99.1 |

The screenshots show router subinterfaces, switch trunking, DHCP assignments, and a connectivity test. The management VLAN is included in the address plan, but its configuration and a management-host test are not demonstrated in the available screenshots.

## Verification recorded for the office network

| Source | Destination | Check | Observed result | Evidence |
|---|---|---|---|---|
| IT PC | 192.168.10.1 | ICMP ping to gateway | 4/4 replies | [Connectivity test](Screenshots/13-Connectivity-Test.png) |
| IT PC | 192.168.20.100 | ICMP ping across VLANs | 3/4 replies; first request timed out | [Connectivity test](Screenshots/13-Connectivity-Test.png) |
| IT and HR PCs | Their VLAN DHCP pools | Address assignment | Screenshots of assigned settings | [IT PC](Screenshots/09-IT-PC1-DHCP.png), [HR PC](Screenshots/11-HR-PC1-DHCP.png) |

For a fresh run, open the `.pkt` file and repeat these checks. Record the full packet count rather than only “success.”

## Evidence and limits

- [Office network screenshots](Screenshots/)
- [Lab 2 screenshots](Lab2-ACLs-DMZ/)
- [Lab 3 screenshots](Lab3-DHCP-InterVLAN/)
- [Lab 5 screenshots](Lab5-ASA-Firewall/Screenshots/)

Packet Tracer is needed to inspect and retest the `.pkt` files. The documented results are taken from the saved screenshots; they are not a new execution of the simulations.
