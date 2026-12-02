# Test 03 — EtherChannel Member Failure
**Fault:** `shutdown` on HQ-SW1 Fa0/23 (one member of Po1, LACP)  |  **Traffic:** PC-USER2 → 10.10.0.11, `ping -t`
**Expected:** Po1 stays up on Fa0/24 with traffic uninterrupted; Fa0/23 rejoins the bundle on restore.

**Probe choice.** PC-USER2 is on HQ-SW2, so its traffic crosses Po1. 10.10.0.11 is reached at layer 2 (TTL 128, no router hop), so the test does not depend on HSRP, the ISP or BGP.

## Baseline
HQ-SW1: `show etherchannel summary`
```
1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P)
```

## Fault injected
HQ-SW1: `interface fa0/23` → `shutdown`
```
*Nov 30, 02:51:41.5151: %LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down
*Nov 30, 02:51:41.5151: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down
```
Lost replies at the fault: **0**. Replies continued without a timeout.

## During fault
HQ-SW1: `show etherchannel summary`
```
1      Po1(SU)           LACP   Fa0/23(D) Fa0/24(P)
```
HQ-SW1: `show spanning-tree vlan 10` (HQ-SW1 is root for VLAN 10, RSTP)
```
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Po1              Desg FWD 19        128.27   P2p
Gi0/1            Desg FWD 4         128.25   P2p
```

## Restored
HQ-SW1: `interface fa0/23` → `no shutdown`

PC-USER2: `ping -t 10.10.0.11` (running across the fault and the restoration)
```
Reply from 10.10.0.11: bytes=32 time<1ms TTL=128   (x3)
Request timed out.                                 (x6, during restoration)
Reply from 10.10.0.11: bytes=32 time<1ms TTL=128
Reply from 10.10.0.11: bytes=32 time=1ms TTL=128   (x3)
```
Lost replies at the restore: **6** (consecutive).

HQ-SW1: `show etherchannel summary`
```
1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P)
```

## Result
| Lost replies (fault) | Lost replies (restore) | Mechanism confirmed | Verdict |
|---|---|---|---|
| 0 | 6 | Po1 stayed `SU` on Fa0/24; Fa0/23 rejoined with `P` | Pass |

Finding: the failure was absorbed inside the bundle, and the only outage came when Fa0/23 rejoined. The likely cause is that the returning member is used for some flows before it is forwarding, so those packets are dropped until the bundle settles. This is not proven and may be a Packet Tracer behaviour that real LACP hardware does not show. Po1 stayed `Desg FWD` at cost 19 throughout, so RSTP had nothing to reconverge.

Notes:
- Ping summary line and the `no shutdown` log lines were not captured; restore loss is stated from the 6 consecutive timeouts observed.
- Single-member failure only; loss of both members is not covered.
- Lab figures only.
