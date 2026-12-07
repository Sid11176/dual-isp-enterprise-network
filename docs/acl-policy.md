# ACL Policy

**Lab:** Dual-ISP Enterprise Network Lab
**Scope:** Inter-VLAN access control and management-plane restriction at HQ (Phase 4)
**Platform:** Cisco Packet Tracer 9.0.1.0858

## 1. Purpose and principles

The policy separates the HQ VLANs by trust level and gives the management VLAN the widest reach.

- **Everyone reaches the Internet.** Every client ACL ends with `permit ip any any`.
- **Default deny for internal networks.** Each client VLAN first denies `10.0.0.0/8`, so a VLAN reaches an internal destination only through an explicit permit placed above that deny.
- **Services before denies.** DHCP and DNS are permitted first, because a client with no lease or no name resolution cannot use the network at all.
- **Permit services, not reachability.** Untrusted and general-user VLANs get the specific application ports they need. They get no ICMP toward internal hosts, so they cannot ping or probe the internal network.
- **Least privilege by role.** USERS reach the intranet web server and DNS. ADMIN and IT also reach the SERVERS subnet and may ping MGMT. GUEST reaches DNS only.
- **MGMT is the highest-privilege zone.** It has no inbound ACL and is the only source allowed to open SSH sessions to network devices. Each client ACL permits the ICMP echo replies returning to the MGMT subnet, so MGMT can ping every VLAN.
- **Two layers on management.** The ACLs decide which traffic reaches the MGMT subnet. `access-class 99` on the VTY lines decides who can log in. A device must pass both to manage a switch or router.
- **Same policy on both routers.** HQ-R1 and HQ-R2 carry identical ACLs, so an HSRP failover does not change what is allowed.

## 2. Zones

| VLAN | Name | Subnet | Inbound ACL on router subinterface |
|---|---|---|---|
| 10 | USERS | `10.10.0.0/25` | `USERS-IN` |
| 20 | ADMIN | `10.10.0.128/26` | `ADMIN-IN` |
| 30 | IT | `10.10.0.192/27` | `IT-IN` |
| 40 | GUEST | `10.10.1.0/27` | `GUEST-IN` |
| 50 | SERVERS | `10.10.1.32/28` | none (DNS-DHCP `.36`, intranet `.37`) |
| 99 | MGMT | `10.10.1.48/28` | none (PC-MGMT `.54`, NOC-SRV `.55`, switch SVIs `.50`/`.51`) |

An inbound ACL filters traffic as it **enters** the router from that VLAN. Traffic **to** a VLAN with no ACL (50, 99) is not filtered on the way in from there, which matters for return traffic (section 7).

## 3. Policy matrix

| From \ To | Internet | SERVERS (VLAN 50) | MGMT (VLAN 99) | Other client VLANs |
|---|---|---|---|---|
| USERS | Permit | DNS (UDP 53 to `.36`) and intranet web (TCP 80/443 to `.37`) only; ping denied | Deny (echo reply only) | Deny |
| ADMIN | Permit | Permit | ICMP only | Deny |
| IT | Permit | Permit | ICMP only | Deny |
| GUEST | Permit | DNS only (UDP 53 to `.36`) | Deny (echo reply only) | Deny |
| MGMT | Permit | Permit | n/a | Ping permitted to every VLAN |

Hosts in the **same VLAN** are switched at layer 2 and never reach the router, so no ACL applies between them. PC-USER1 and PC-USER2 (both VLAN 10, on different switches) reach each other across Po1.

### Authority by role

| Role | Data-plane reach | Management plane |
|---|---|---|
| MGMT | Pings every VLAN; unrestricted to SERVERS | SSH to every managed device |
| ADMIN, IT | Full access to SERVERS; ping to MGMT | None (SSH refused by `access-class 99`) |
| USERS | DNS and intranet web only | None |
| GUEST | DNS only | None |

Reasoning:

- **GUEST** is untrusted. It gets DHCP, DNS and the Internet. It can resolve `intranet.local` but cannot connect to it.
- **USERS** need the intranet and name resolution, not administrative devices, other departments, or the ability to ping internal hosts.
- **ADMIN and IT** are operational roles. Their access to MGMT is ICMP only: NOC-SRV also holds the TFTP configuration backups, and TFTP has no authentication, so no other protocol toward the MGMT subnet is permitted from a client VLAN.
- **MGMT** needs to see every segment to troubleshoot it, and to administer the devices.
- **No client VLAN reaches another client VLAN.** This keeps a compromised or misused workstation from moving sideways.

## 4. ACL definitions

Rule order matters. The first matching line wins.

| Seq | Rule | Why it is placed here |
|---|---|---|
| 10 | `permit udp any eq bootpc any eq bootps` | DHCP discover (client port 68 to server port 67) must pass before any deny |
| 20 | `permit udp any host 10.10.1.36 eq domain` | DNS queries to the internal server (destination port 53) |
| 30, 40 | `permit tcp any host 10.10.1.37 eq www` / `eq 443` (USERS) | Intranet web only; no other protocol and no ICMP to the servers |
| 30 | `permit ip any 10.10.1.32 0.0.0.15` (ADMIN, IT) | Servers subnet, above the internal deny |
| next | `permit icmp any 10.10.1.48 0.0.0.15` (ADMIN, IT) | Ping to MGMT, and the echo replies to MGMT-initiated pings |
| next | `permit icmp any 10.10.1.48 0.0.0.15 echo-reply` (USERS, GUEST) | Only the replies to a ping that MGMT started; a client cannot start one |
| deny | `deny ip any 10.0.0.0 0.255.255.255` | Blocks every other internal destination |
| last | `permit ip any any` | Everything else is Internet-bound |

Final ACLs, identical on HQ-R1 and HQ-R2:

```
ip access-list extended USERS-IN
 permit udp any eq bootpc any eq bootps
 permit udp any host 10.10.1.36 eq domain
 permit tcp any host 10.10.1.37 eq www
 permit tcp any host 10.10.1.37 eq 443
 permit icmp any 10.10.1.48 0.0.0.15 echo-reply
 deny ip any 10.0.0.0 0.255.255.255
 permit ip any any
ip access-list extended ADMIN-IN
 permit udp any eq bootpc any eq bootps
 permit udp any host 10.10.1.36 eq domain
 permit ip any 10.10.1.32 0.0.0.15
 permit icmp any 10.10.1.48 0.0.0.15
 deny ip any 10.0.0.0 0.255.255.255
 permit ip any any
ip access-list extended IT-IN
 permit udp any eq bootpc any eq bootps
 permit udp any host 10.10.1.36 eq domain
 permit ip any 10.10.1.32 0.0.0.15
 permit icmp any 10.10.1.48 0.0.0.15
 deny ip any 10.0.0.0 0.255.255.255
 permit ip any any
ip access-list extended GUEST-IN
 permit udp any eq bootpc any eq bootps
 permit udp any host 10.10.1.36 eq domain
 permit icmp any 10.10.1.48 0.0.0.15 echo-reply
 deny ip any 10.0.0.0 0.255.255.255
 permit ip any any
```

Two details that cause real mistakes:

- The DNS rule matches the **destination** port 53 (`any host 10.10.1.36 eq domain`). Writing `eq domain` after `any` instead would match the source port and never fire.
- The DNS server `10.10.1.36` sits inside the servers subnet. For ADMIN and IT the servers permit already covers it, but the explicit DNS line is kept so the four client ACLs stay structurally identical. For USERS it is the only permit that reaches the DNS server.

## 5. Application

| Router | Interface | Direction | ACL |
|---|---|---|---|
| HQ-R1, HQ-R2 | Gi0/0.10 | in | `USERS-IN` |
| HQ-R1, HQ-R2 | Gi0/0.20 | in | `ADMIN-IN` |
| HQ-R1, HQ-R2 | Gi0/0.30 | in | `IT-IN` |
| HQ-R1, HQ-R2 | Gi0/0.40 | in | `GUEST-IN` |

VLANs 50 and 99 have no ACL. Both routers carry the ACLs because whichever router is HSRP Active forwards the traffic. In normal operation HQ-R1 is Active, so the test-specific counters move on HQ-R1 and stay near zero on HQ-R2 until a failover. The `permit ip any any` counters climb on both routers, because HSRP hellos from the peer arrive on every client subinterface.

### Branch (BR-R1, Phase 6)

| Interface | Direction | ACL | Policy |
|---|---|---|---|
| Gi0/0.110 (BR-STAFF) | in | `BR-STAFF-IN` | DHCP; DNS to `10.10.1.36`; web 80/443 to `10.10.1.37`; echo-reply to both MGMT subnets; deny RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`); permit the rest |
| Gi0/0.140 (BR-GUEST) | in | `BR-GUEST-IN` | DHCP; DNS to `10.10.1.36`; echo-reply to both MGMT subnets; deny RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`); permit the rest |
| Gi0/0.199 (BR-MGMT) | none | none | Unrestricted, like HQ MGMT. No permanent host; a temporary PC was used for Phase 6 testing |

`BR-STAFF-IN` and `BR-GUEST-IN` mirror `USERS-IN` and `GUEST-IN`, with the echo-reply permit extended to the branch MGMT subnet `10.10.2.192/28`. In Phase 7 both gained denies for `172.16.0.0/12` and `192.168.0.0/16`, so the branch blocks all of RFC 1918. Wireless clients inherit the policy of their VLAN: `BR-STAFF-WLAN` clients sit in VLAN 110 and `BR-GUEST-WLAN` clients in VLAN 140. The access points bridge clients onto an access port, so no wireless-specific rule exists. Evidence: `verification/ipsec-vpn.md` section 4 and `verification/branch-wlan.md`.

## 6. Management plane

| Control | Setting |
|---|---|
| Protocol | SSH version 2 only (`ip ssh version 2`, `transport input ssh`) |
| Authentication | `login local`, account `netadmin` (privilege 15), `enable secret` |
| Keys | 2048-bit RSA, domain `noclab.local` |
| Source restriction | `access-class 99 in` on VTY 0-15, standard ACL 99 permits `10.10.1.48 0.0.0.15` |
| Branch devices | ACL 99 also permits `10.10.2.192 0.0.0.15` (BR-MGMT) |
| Telnet | Disabled |
| Banner and encryption | Login banner, `service password-encryption` |

Why the two layers matter: ADMIN and IT can **ping** the MGMT subnet, but their sessions to a VTY line are refused because their source address is outside ACL 99. Only hosts in the MGMT VLAN, in practice PC-MGMT, can log in.

## 7. Behavior to know

- **ACLs are stateless.** An inbound ACL judges each packet on its own and does not remember the request that caused a reply.
- **Return traffic into a filtered VLAN is judged too.** A MGMT-initiated ping to PC-USER1 or PC-GUEST succeeds only because `USERS-IN` and `GUEST-IN` permit `echo-reply` toward the MGMT subnet. Without that line the reply would hit the internal deny. The line matches reply packets only, so a USERS or GUEST host still cannot start a ping.
- **Ping is blocked, services are not.** A USERS host can load `intranet.local` over HTTP but cannot ping `10.10.1.37`. Both results come from the same ACL: the TCP 80/443 permit matches the web session, and no line matches ICMP to the server.
- **Clients cannot ping their own gateway.** The internal deny also matches the router's subinterface and HSRP addresses (`10.10.x.x`). The "Destination host unreachable" replies come from the subinterface that applied the ACL, which identifies the router that enforced the deny.
- **MGMT-initiated sessions other than ping are not supported into USERS and GUEST.** Return TCP and UDP traffic would hit the internal deny, and the stateless ACLs have no `established` permit for it.
- **DHCP relay is unaffected.** Relayed requests are generated by the router, and inbound ACLs do not filter router-originated traffic. Syslog, NTP and TFTP from devices to NOC-SRV are router-originated for the same reason.
- **HQ ACLs deny `10.0.0.0/8` only.** All HQ and branch internal addressing is inside it. The branch ACLs also deny `172.16.0.0/12` and `192.168.0.0/16` (Phase 7).
- **Branch flows follow the same rules and cross the tunnel.** The interface ACLs are applied before encryption, so a flow an ACL denies never reaches the tunnel. Crypto ACL 110 selects traffic by network only and does not replace them.

## 8. Limitations

- Packet Tracer has no stateful firewall (`ip inspect`/CBAC) on these routers, so the stateless behavior above is the available option.
- ACL logging keywords are not used. Evidence is the per-line match counters in `show access-lists`.
- Same-VLAN hosts are not isolated from each other. That needs port ACLs or private VLANs, which are outside this lab.

## 9. Evidence

Test matrix and counters: `verification/acl-ssh.md` sections 2 and 3.
SSH controls: `verification/acl-ssh.md` section 4.
