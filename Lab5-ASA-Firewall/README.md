# ASA Firewall with 3-Zone Segmentation

## TechNova GmbH — Lab 5

## Topology

[Open the Packet Tracer project](ASA-Firewall.pkt). Configuration and traffic screenshots are in [Screenshots](Screenshots/).

| Device | Role |
|---|---|
| ASA1 (5505) | Firewall — Inside/DMZ/Outside segmentation |
| Switch0 (2960) | Inside LAN switch |
| Switch1 (2960) | DMZ switch |
| Switch2 (2960) | Outside network switch |
| PC0–PC4 | Inside LAN hosts |
| WEB, DNS, DHCP, EMAIL Servers | DMZ hosts |
| PC5, PC6, XYZ Server | Outside hosts |

## Interface / Security Plan

| ASA Port | VLAN | Zone | Security Level | Gateway IP |
|---|---|---|---|---|
| Ethernet0/0 | VLAN 1 | Inside | 100 | 192.168.10.1 |
| Ethernet0/1 | VLAN 2 | DMZ | 50 | 192.168.20.1 |
| Ethernet0/2 | VLAN 3 | Outside | 0 | 192.168.30.1 |

## IP Plan

| Zone | Subnet | Host Range |
|---|---|---|
| Inside | 192.168.10.0/24 | PC0–PC4: .10–.14 |
| DMZ | 192.168.20.0/24 | Web=.10, DNS=.11, DHCP=.12, Email=.13 |
| Outside | 192.168.30.0/24 | PC5=.10, PC6=.11, XYZ=.12 |

The web server has a static address translation to `192.168.30.20`. The [NAT screenshot](Screenshots/04-nat-rules.png) shows an address mapping, not port-only NAT. The [outside ACL screenshot](Screenshots/08-acl-and-saved-config.png) shows a TCP/80 permit for that address. The recorded browser test reaches the server over HTTP; other inbound protocols have not been verified in the screenshots.

## Key Configuration Steps

1. Assigned static IPs and gateways to all 12 hosts.
2. Created VLAN interfaces 1/2/3 on the ASA and assigned `nameif`, security levels, and IPs (ASA 5505 requires VLAN interfaces — physical ports are switchports, not routable interfaces directly).
3. Assigned physical ports to their VLANs with `switchport access vlan X`.
4. Applied `no forward interface vlan 1` on the DMZ VLAN interface (Base license only permits 2 fully-forwarding named interfaces — this restriction also reinforces DMZ isolation from Inside).
5. Configured dynamic NAT (Inside→Outside, DMZ→Outside) and a static address translation for the web server (DMZ→Outside).
6. Applied an `OUTSIDE-IN` ACL with a TCP/80 permit for the translated web-server address, as shown in the saved screenshot. The screenshots do not establish every ACL entry or the behavior of all protocols.
7. Verified expected allow/deny behavior in both directions (see Testing below).
8. Saved configuration with `write memory`.

## Testing & Verification

| Test | Source → destination | Expected | Observed in screenshot | Evidence |
|---|---|---|---|---|
| Ping outside host | PC0 → 192.168.30.10 | Reply | Initial attempts timed out; later attempt received 4/4 replies | [Inside to outside](Screenshots/05-inside-to-outside-ping-success.png) |
| Ping inside host | PC5 → 192.168.10.10 | Blocked | 0/4 replies | [Outside to inside](Screenshots/06-outside-to-inside-ping-fail.png) |
| HTTP to translated web server | PC5 → 192.168.30.20:80 | Web page loads | Web page loaded | [Outside to DMZ](Screenshots/07-outside-to-dmz-http-success.png) |
| Ping inside host | WEB SERVER → 192.168.10.10 | Blocked | 0/4 replies | [DMZ to inside](Screenshots/09-dmz-to-inside-ping-fail.png) |

The failed pings are observations of those ICMP paths. They do not prove that every protocol between the same zones is blocked. To reproduce, open the `.pkt` file and repeat each source/destination check; inspect the active ACL, NAT table, and interface configuration before drawing broader policy conclusions.

## Skills Demonstrated
- ASA 5505 VLAN-based interface configuration
- Security levels and default traffic policy
- Static and dynamic NAT/PAT
- Access Control Lists (ACLs)
- Firewall policy verification — proving both allow and deny cases

---
*TechNova GmbH — Lab 5: ASA Firewall*
