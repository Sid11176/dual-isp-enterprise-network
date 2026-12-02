# Test 04 — HQ Primary Switch Failure
**Fault:** all in-use HQ-SW1 ports shut and held down for the whole measurement (`int range f0/1-5`, `int range f0/23-24`, `int g0/1`); Packet Tracer cannot power off a switch  |  **Traffic:** PC-MGMT → 10.10.1.49 (VLAN 99 HSRP VIP), `ping -t`
**Expected:** HQ-SW2 becomes STP root; HQ-R2 becomes HSRP Active; roles return after HQ-SW1 is restored.
Single clean run. Failover and failback are recorded as separate events.

**Probe choice.** The ping comes from PC-MGMT, not a user PC, because of the security design. USERS-IN, ADMIN-IN, IT-IN and GUEST-IN deny internal destinations (`deny ip any 10.0.0.0 0.255.255.255`) after a few permits (DHCP, DNS, and the server and management subnets), so a user VLAN cannot probe its own gateway. The VLAN 99 subinterface has no ACL, and 10.10.1.49 is its HSRP VIP, so this probe depends only on layer 2 and HSRP, not on the ISP or NAT. The ACLs and their subinterface bindings are identical on HQ-R1 and HQ-R2, so security policy does not change when HQ-R2 takes over.

## Baseline
HQ-SW2: `show spanning-tree vlan 10`
```
  Root ID    Priority    24586   (HQ-SW1, 0007.EC39.9425)
             Cost        12
             Port        27(Port-channel1)
  Bridge ID  Priority    28682   (HQ-SW2, 0001.C902.B83A)

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/1            Desg FWD 4         128.25   P2p
Po1              Root FWD 12        128.27   P2p
```
HQ-R2: `show standby brief`
```
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   100   Standby  10.10.0.2       local           10.10.0.1
Gig         20   100   Standby  10.10.0.130     local           10.10.0.129
Gig         30   100   Standby  10.10.0.194     local           10.10.0.193
Gig         40   100   Standby  10.10.1.2       local           10.10.1.1
Gig         50   100   Standby  10.10.1.34      local           10.10.1.33
Gig         99   100   Standby  10.10.1.52      local           10.10.1.49
```

## Fault injected
HQ-SW1 ports shut as above and held down. Ping run from PC-MGMT:
```
C:\>ping -t 10.10.1.49
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255   (x9, last one 9ms)
Request timed out.                                  (x3)
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255   (x8, first one 5ms)

Packets: Sent = 20, Received = 17, Lost = 3 (15% loss)
```
Lost replies until traffic resumes: **3**. Replies resumed while HQ-SW1 was still down.

## During fault
HQ-SW2: `show spanning-tree vlan 10`
```
  Root ID    Priority    28682
             Address     0001.C902.B83A
             This bridge is the root

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/1            Desg FWD 4         128.25   P2p
```
HQ-R2: `show standby brief`
```
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   100   Active   local           unknown         10.10.0.1
Gig         20   100   Active   local           unknown         10.10.0.129
Gig         30   100   Active   local           unknown         10.10.0.193
Gig         40   100   Active   local           unknown         10.10.1.1
Gig         50   100   Active   local           unknown         10.10.1.33
Gig         99   100   Active   local           unknown         10.10.1.49
```

## Restored (HQ-SW1 ports `no shut`)
Ping started while HQ-SW1 was still down, then the ports were restored:
```
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255   (x12)
Request timed out.                                  (x6)
Reply from 10.10.1.49: bytes=32 time<1ms TTL=255   (x6)

Packets: Sent = 24, Received = 18, Lost = 6 (25% loss)
```
Lost replies during failback: **6**.

HQ-SW2: `show spanning-tree vlan 10`
```
  Root ID    Priority    24586   (HQ-SW1, 0007.EC39.9425)
             Cost        12
             Port        27(Port-channel1)

Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/1            Desg FWD 4         128.25   P2p
Po1              Root FWD 12        128.27   P2p
```
HQ-R2: `show standby brief` (back to Standby on all six groups; Active column shows HQ-R1's interface addresses: 10.10.0.2, 10.10.0.130, 10.10.0.194, 10.10.1.2, 10.10.1.34, 10.10.1.52)

## Result
| Event | Lost replies | Observed behavior |
|---|---|---|
| Failover: STP reconvergence and HSRP takeover | 3 | HQ-SW2 became root; HQ-R2 Active on all six groups; traffic resumed with HQ-SW1 still down |
| Failback: STP, Po1 and HSRP preempt | 6 | HQ-SW1 root again (priority 24586, root port Po1); HQ-R1 Active again, HQ-R2 back to Standby |

Verdict: **Pass.** Finding: failback cost twice the replies of failover (6 against 3), and restoration was also the more disruptive event in Test 03 (6 lost replies). A single ping cannot separate STP, Po1 and HSRP, so the two events are measured as combined interruptions.

Notes:
- The fault was held by shutting ports, not a reload, so no switch boot time is included and the failed state lasted for the whole measurement.
- Lost replies are counts, not seconds; the ping interval was not recorded.
- This test covers layer 2 and the gateway (HSRP), not the internet path. Internet reachability while HQ-R2 is Active is the open return-path issue from Test 02.
- HQ-R1 outputs were not captured; its role is shown through HQ-R2's Standby and Active columns.
- Lab figures only.