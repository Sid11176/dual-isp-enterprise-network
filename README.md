# Dual-ISP Enterprise Network Lab

A dual-homed, two-site enterprise network built in Cisco Packet Tracer. An HQ and a branch connect to two simulated ISPs over eBGP, with HSRP gateway redundancy, OSPF internally, LACP EtherChannel, role-based ACL segmentation, SSH-only management, and centralized syslog, NTP and TFTP. Every feature is verified with saved command output. Failures are injected, measured, and written up as NOC-style incident reports and runbooks.

![Topology](docs/images/topology.png)

> **Status:** Tier 1 complete (Phases 0 to 5). The IPsec site-to-site VPN (Phase 6) and branch wireless (Phase 7) are not built; nothing in this repository claims them.

## Project status

| Phase | Scope | Status |
|---|---|---|
| 0 | IP plan, topology, design decisions, feature tests | Complete |
| 1 | VLANs, trunks, LACP EtherChannel, RSTP | Complete |
| 2 | HSRP gateways, OSPF | Complete |
| 3 | ISP edge, eBGP, NAT, DHCP, DNS | Complete |
| 4 | SSH hardening, ACL policy, port security, syslog/NTP/TFTP | Complete |
| 5 | Failover tests, incident reports, runbooks | Complete |
| 6 | IPsec site-to-site VPN (HQ to branch) | Not started |
| 7 | Branch wireless, optional | Not started |

## Skills demonstrated

| Area | What was built and verified |
|---|---|
| Addressing | VLSM plan: HQ `10.10.0.0/23`, branch `10.10.2.0/24`, infrastructure `10.10.255.0/24`, six provider `/30` links |
| Layer 2 | VLANs, 802.1Q trunks with native VLAN 998, Rapid PVST+ root placement, LACP Po1, PortFast, BPDU Guard, sticky port security, unused ports parked in VLAN 999 |
| First-hop redundancy | HSRP v2 on every HQ VLAN, preempt on HQ-R1, aligned with the STP root |
| Interior routing | Single-area OSPF with passive interfaces |
| Exterior routing | eBGP to two ISPs; inbound path for the shared prefix set by AS-path length (ISP-B-UP upstream); per-router `/32` advertisements so replies return to the router that translated them; outbound by HSRP plus a floating static default (AD 250) |
| Services | DHCP with relay, DNS, PAT on both edges |
| Security | Role-based extended ACLs, SSH v2 only with a management-subnet source restriction, Telnet disabled |
| Operations | Syslog, NTP and TFTP backup to NOC-SRV; five failover tests; seven incident reports; three runbooks |

## Design summary

- **Company:** fictional logistics firm with an HQ in Cebu and one branch, dual-homed to ISP-A (primary) and ISP-B (backup).
- **Autonomous systems (documentation range):** company 64500, ISP-A 64496, ISP-B 64497, simulated Internet 64498, ISP-B upstream 64499.
- **Public block:** `192.0.2.0/24`, advertised to both ISPs, plus each router's NAT address as a `/32` (`192.0.2.1` on HQ-R1, `192.0.2.2` on HQ-R2). Outbound uses ISP-A because HQ-R1 is the HSRP active router; a floating static default covers an ISP-A failure. Inbound prefers ISP-A because the ISP-B path crosses one extra AS.
- **Internal addressing:** three blocks inside `10.10.0.0/16`, allocated by VLSM: HQ `/23`, branch `/24`, infrastructure `/24`. See [`docs/ip-plan.md`](docs/ip-plan.md).
- **OSPF scope:** internal reachability only. BGP carries everything external and is not redistributed into OSPF.
- **Branch:** single uplink to ISP-B, local DHCP and PAT.

Details and trade-offs: [`docs/design-decisions.md`](docs/design-decisions.md). Topology and link table: [`docs/topology.md`](docs/topology.md). Phase 0 feature tests: [`docs/phase0-feature-tests.md`](docs/phase0-feature-tests.md).

## Security model

Six HQ VLANs are separated by named extended ACLs on both HQ routers. Client VLANs get services, not reachability: they cannot ping internal hosts. The management VLAN has the widest reach and is the only source that can open SSH sessions.

| From | Internet | SERVERS | MGMT | Other client VLANs |
|---|---|---|---|---|
| USERS | Yes | DNS and intranet web only | No | No |
| GUEST | Yes | DNS only | No | No |
| IT, ADMIN | Yes | Yes | Ping only | No |
| MGMT | Yes | Yes | n/a | Ping to every VLAN |

Hosts in the same VLAN reach each other at layer 2. SSH to any device is accepted only from the MGMT subnet. Rule order, stateless-ACL behavior and test evidence: [`docs/acl-policy.md`](docs/acl-policy.md) and [`verification/acl-ssh.md`](verification/acl-ssh.md).

## Key results

Measured with a continuous ping and `show` output. Lab figures only; Packet Tracer does not simulate real timers.

| # | Test | Fault | Result | Verdict |
|---|---|---|---|---|
| 01 | ISP-A failure | Shut HQ-R1 link to ISP-A | 1 of 18 replies lost. Traffic left through HQ-R2 and ISP-B, translated to `192.0.2.2`. HQ-R1 returned to ISP-A on `no shutdown` | Pass |
| 02 | HSRP active failure | Shut HQ-R1 LAN interface | HQ-R2 became Active on all six groups and Internet traffic continued through it (replies returned, TTL 252). HQ-R1 reclaimed the groups 8 to 10 s after restore. A first run lost every reply; the cause was found and fixed (below) | Pass after fix |
| 03 | EtherChannel member failure | Shut one Po1 member | 0 replies lost on failure, 6 lost when the member rejoined | Pass |
| 04 | HQ primary switch failure | Hold all in-use HQ-SW1 ports down | Failover: 3 replies lost, HQ-SW2 became root and HQ-R2 became HSRP Active. Failback: 6 replies lost. A forced STP root change alone lost 5 each way; HSRP alone lost 0 and 1 | Pass |
| 05 | Inbound path check | Shut INET link to ISP-A | INET moved the best path for `192.0.2.0/24` to the ISP-B-UP path and back. 2 replies lost on failure, 0 on restore | Pass |

Test procedures and evidence: [`failover-tests/`](failover-tests/).

**What the tests found**

- **HSRP moved the gateway but not the return path (Test 02).** The first run lost every reply after HQ-R1's LAN side failed: HQ-R2 translated the traffic to `192.0.2.2`, but INET's best path for the shared `192.0.2.0/24` stayed via ISP-A, so replies most likely reached HQ-R1, which held no translation. Each router now also originates its own NAT address as a `/32`, so INET selects the return path by longest prefix. The re-run passed. This used no feature Packet Tracer lacks: gateway redundancy, failover and NAT return all work end to end.
- **Restoration costs more than failure at layer 2.** Member rejoin (Test 03) and switch failback (Test 04) each lost 6 replies, against 0 and 3 for the failures.
- **STP and HSRP separated (Test 04 supplement).** A forced root change lost 5 replies each way; HSRP lost 0 on takeover and 1 on preempt.

## Incidents and runbooks

- Seven incident reports in one format, each with captured evidence: [`incidents/README.md`](incidents/README.md)
- Runbooks: [`runbooks/bgp-session-down.md`](runbooks/bgp-session-down.md), [`runbooks/ospf-neighbor-down.md`](runbooks/ospf-neighbor-down.md), [`runbooks/interface-flapping.md`](runbooks/interface-flapping.md)

## Repository map

```
.
├── docs/              architecture, IP plan, topology (draw.io + PNG), design decisions, BGP and ACL policy, feature tests
├── pkt/               latest Packet Tracer file (includes all earlier phases)
├── configs/           one saved config per device (credentials redacted)
├── verification/      show-command evidence per feature
├── failover-tests/    fault injection with measured recovery
├── incidents/         NOC-style incident reports and index
└── runbooks/          BGP, OSPF, and interface-flapping procedures
```

## How to open the lab

1. Install Cisco Packet Tracer (built with version 9.0.1.0858).
2. Open the latest `.pkt` file in [`pkt/`](pkt/). It contains everything built through Phase 5.
3. Device configs are in [`configs/`](configs/) if you prefer reading to opening the lab.
4. Credentials in published configs are placeholders only.

## Known limitations

- **Packet Tracer BGP is basic, and the design works around it:** version 9.0.1.0858 has no route-map, weight, local-pref, update-source, default-originate or iBGP (confirmed in Phase 0 tests). Inbound steering for the shared prefix uses AS-path length through an extra upstream router; return traffic for each NAT address uses a `/32`; outbound uses HSRP plus a floating static default. HSRP, failover and NAT return were all verified working end to end (Tests 01, 02, 05). A real network would use iBGP between the edge routers and local preference. Measured times are lab figures, not production figures.
- **NAT state is not shared:** the two PAT instances are independent, so a reply must return through the router that translated it. The per-router `/32`s guarantee this for the pool addresses; a reply that arrived through the other ISP would still reach a router with no translation.
- **Stateless ACLs:** Packet Tracer provides no stateful inspection on these routers. MGMT can ping USERS and GUEST only because their ACLs explicitly permit ICMP echo replies toward the MGMT subnet; other MGMT-initiated sessions into those VLANs are not supported. See [`docs/acl-policy.md`](docs/acl-policy.md).
- **Branch management depends on a VPN that is not built:** BR-R1 and BR-SW are configured for syslog, NTP and SSH from HQ MGMT, but cannot reach NOC-SRV until a site-to-site tunnel exists.
- **Branch has no ACLs:** branch VLANs are not segmented from each other.
- **Simulator quirks:** occasional slow ping replies, settings not showing in `show` output, and pings failing despite correct configuration until devices are power-cycled. Save the running config before power-cycling.

## What I learned

<!-- Pol: write 3 to 5 sentences in your own words (what was hardest, what you would change, what you would add next). This section is for Phase 8; delete this heading if you ship before then. -->

## Author

Pol, licensed electrical engineer (Philippines) working toward a network engineering and NOC career. [LinkedIn](https://www.linkedin.com/in/john-paul-villaban-387429190/)
