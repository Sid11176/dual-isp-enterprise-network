# Test 04 — HQ Primary Switch Failure

| | |
|---|---|
| **Fault** | All in-use HQ-SW1 ports shut and held down for the whole measurement: `int range f0/1-5`, `int range f0/23-24`, `int g0/1` (Packet Tracer cannot power off a switch) |
| **Probe** | PC-MGMT → 10.10.1.49 (VLAN 99 HSRP VIP), `ping -t` |
| **Expected** | HQ-SW2 becomes STP root; HQ-R2 becomes HSRP Active; both roles return after HQ-SW1 is restored |
| **Lost replies** | Failover: **3** · Failback: **6** |
| **Verdict** | **Pass** |

Failover and failback are recorded as separate events in a single run.

**Probe choice.** The ping comes from PC-MGMT because of the security design: USERS-IN, ADMIN-IN, IT-IN and GUEST-IN deny internal destinations (`deny ip any 10.0.0.0 0.255.255.255`) after a few permits (DHCP, DNS, server and management subnets), so a user VLAN cannot probe its own gateway. The VLAN 99 subinterface has no ACL, and `10.10.1.49` is its HSRP VIP, so the probe depends only on layer 2 and HSRP, not on the ISP or NAT. The ACLs and their subinterface bindings are identical on HQ-R1 and HQ-R2, so security policy is unchanged when HQ-R2 takes over.

## Baseline
```text
HQ-SW2#show spanning-tree vlan 10
  Root ID    Priority    24586   (HQ-SW1, 0007.EC39.9425)
             Cost        12
             Port        27(Port-channel1)
  Bridge ID  Priority    28682   (HQ-SW2, 0001.C902.B83A)
Interface        Role Sts Cost      Prio.Nbr Type
Po1              Root FWD 12        128.27   P2p
```
```text
HQ-R2#show standby brief      (Standby on all six groups; Active = HQ-R1)
Gig         10   100   Standby  10.10.0.2       local           10.10.0.1
  ... groups 20, 30, 40, 50 identical in pattern ...
Gig         99   100   Standby  10.10.1.52      local           10.10.1.49
```

## Failover
```text
C:\>ping -t 10.10.1.49      (excerpt)
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255     (x9)
Request timed out.                                    (x3)
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255     (x8)

Packets: Sent = 20, Received = 17, Lost = 3 (15% loss)
```
Replies resumed while HQ-SW1 was still down.

```text
HQ-SW2#show spanning-tree vlan 10
  Root ID    Priority    28682
             Address     0001.C902.B83A
             This bridge is the root

HQ-R2#show standby brief
Gig         10   100   Active   local           unknown         10.10.0.1
  ... groups 20, 30, 40, 50 identical in pattern ...
Gig         99   100   Active   local           unknown         10.10.1.49
```

## Failback (HQ-SW1 ports `no shut`)
The ping was started with HQ-SW1 still down, then the ports were restored.
```text
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255     (x12)
Request timed out.                                    (x6)
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255     (x6)

Packets: Sent = 24, Received = 18, Lost = 6 (25% loss)
```
```text
HQ-SW2#show spanning-tree vlan 10
  Root ID    Priority    24586   (HQ-SW1, 0007.EC39.9425)
             Cost        12
             Port        27(Port-channel1)
Interface        Role Sts Cost      Prio.Nbr Type
Po1              Root FWD 12        128.27   P2p
```
`show standby brief` on HQ-R2: Standby on all six groups, Active column back to HQ-R1's interface addresses (`10.10.0.2`, `10.10.0.130`, `10.10.0.194`, `10.10.1.2`, `10.10.1.34`, `10.10.1.52`).

## Result
| Event | Lost replies | Observed behaviour |
|---|---|---|
| Failover: STP reconvergence and HSRP takeover | 3 | HQ-SW2 became root; HQ-R2 Active on all six groups; traffic resumed with HQ-SW1 still down |
| Failback: STP, Po1 and HSRP preempt | 6 | HQ-SW1 root again (priority 24586, root port Po1); HQ-R1 Active again, HQ-R2 back to Standby |

## Supplement: STP-only event

The combined measurement above cannot separate STP from HSRP, so a forced root change was run with no HSRP change. PC-USER2 (HQ-SW2) pinged PC-USER1 (HQ-SW1), both in VLAN 10, so the path is layer 2 only. On HQ-SW2, `spanning-tree vlan 10 priority 4096` made it the root, then `spanning-tree vlan 10 priority 28672` returned the root to HQ-SW1. The routers and their trunks were not touched.

```text
HQ-SW2#show spanning-tree vlan 10      (priority 4096)
  Root ID    Priority    4106
             Address     0001.C902.B83A
             This bridge is the root

HQ-SW1#show spanning-tree vlan 10      (priority restored on HQ-SW2)
  Root ID    Priority    24586
             Address     0007.EC39.9425
             This bridge is the root
```
```text
C:\>ping -t 10.10.0.16      (excerpt; two bursts of Request timed out)
Reply from 10.10.0.16: bytes=32 time<1ms TTL=128     (x21)
Request timed out.                                   (x5, root moves to HQ-SW2)
Reply from 10.10.0.16: bytes=32 time<1ms TTL=128     (x60)
Request timed out.                                   (x5, root returns to HQ-SW1)
Reply from 10.10.0.16: bytes=32 time<1ms TTL=128     (x21)

Packets: Sent = 112, Received = 102, Lost = 10 (9% loss)
```

| Component | Source | Lost replies |
|---|---|---|
| STP only: root moves to HQ-SW2 | Supplement | 5 |
| STP only: root returns to HQ-SW1 | Supplement | 5 |
| HSRP only: Active router shutdown / preempt back | `verification/hsrp.md` section 3.4 (VIP ping) | 0 / 1 |
| Combined failover / failback | This test | 3 / 6 |

- **STP and HSRP are now recorded separately.** The HSRP component is 0 and 1 lost replies; a forced STP root change costs 5 each way. HSRP failback took 8 to 10 s in Test 02.
- **A forced root change is not a link failure.** Changing the priority makes both switches re-run the root election on live links, which cost more replies than the combined link-down failover (5 against 3). The two events are comparable but not identical, and the reason for the gap is not isolated here.

## Findings
- **Failback cost twice the replies of failover (6 against 3).** Restoration was also the more disruptive event in Test 03 (6 lost replies on member rejoin, 0 on member failure). In both layer 2 tests, the planned return of a component interrupts traffic more than its loss.
- **Attribution.** A single ping cannot separate STP, Po1 and HSRP, so the failover and failback rows are combined interruptions. The supplement measures STP and HSRP on their own, as above. The failback count equals the layer 2 rejoin loss in Test 03.

## Limitations
- The fault is held by shutting ports, not a reload, so no switch boot time is included.
- Lost replies are counts, not seconds; the ping interval was not recorded.
- The STP-only supplement used a priority change, not a failure, and was run once in each direction.
- Scope is layer 2 and the gateway (HSRP), not the Internet path. Internet reachability while HQ-R2 is Active is covered by Test 02.
- HQ-R1 outputs were not captured; its role is shown through HQ-R2's Standby and Active columns.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
