# Test 03 — EtherChannel Member Failure

| | |
|---|---|
| **Fault** | `shutdown` on HQ-SW1 Fa0/23 (one member of Po1, LACP) |
| **Probe** | PC-USER2 → 10.10.0.11, `ping -t` |
| **Expected** | Po1 stays up on Fa0/24 with traffic uninterrupted; Fa0/23 rejoins the bundle on restore |
| **Lost replies** | Fault: **0** · Restore: **6** (consecutive) |
| **Verdict** | **Pass** |

**Probe choice.** PC-USER2 is on HQ-SW2, so its traffic crosses Po1. `10.10.0.11` is reached at layer 2 (TTL 128, no router hop), so the result does not depend on HSRP, the ISP or BGP.

## Baseline
```text
HQ-SW1#show etherchannel summary
1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P)
```

## Fault
```text
HQ-SW1(config-if)# shutdown          (interface fa0/23)
*Nov 30, 02:51:41.5151: %LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down
```
Replies continued without a timeout: **0 lost**.

### State during the fault
```text
HQ-SW1#show etherchannel summary
1      Po1(SU)           LACP   Fa0/23(D) Fa0/24(P)

HQ-SW1#show spanning-tree vlan 10      (HQ-SW1 is root for VLAN 10, RSTP)
Interface        Role Sts Cost      Prio.Nbr Type
Po1              Desg FWD 19        128.27   P2p
```

## Restore
```text
HQ-SW1(config-if)# no shutdown       (interface fa0/23)
```
```text
C:\>ping -t 10.10.0.11      (excerpt)
Reply from 10.10.0.11: bytes=32 time<1ms TTL=128     (x3)
Request timed out.                                   (x6, during restoration)
Reply from 10.10.0.11: bytes=32 time<1ms TTL=128     (x4)
```
```text
HQ-SW1#show etherchannel summary
1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P)
```

## Result
| Check | Result | Evidence |
|---|---|---|
| Po1 survives loss of one member | Pass | `Po1(SU)` on Fa0/24 alone; 0 lost replies at the fault |
| Failed member rejoins the bundle | Pass | `Fa0/23(P)` after `no shutdown` |
| Restore is non-disruptive | **Finding** | 6 consecutive lost replies while Fa0/23 rejoined |

## Findings
- **The failure is absorbed inside the bundle; the rejoin is the disruptive event.** Po1 stayed `Desg FWD` on HQ-SW1 during the fault, with no STP role or state change observed.
- **Likely cause of the rejoin loss:** the returning member carries some flows before it is forwarding, so those packets are dropped until the bundle settles. This is not proven and may be a Packet Tracer behaviour that real LACP hardware does not show.

## Limitations
- Single-member failure only; loss of both members is not covered.
- Baseline STP state, the ping summary line and the `no shutdown` log lines were not captured; restore loss is stated from the 6 consecutive timeouts observed.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
