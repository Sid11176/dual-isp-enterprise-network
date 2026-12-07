# Test 07 — ISP-B Failure

| | |
|---|---|
| **Fault** | `shutdown` on HQ-R2 Gi0/1 (HQ-R2 link to ISP-B, the VPN peer interface) |
| **Probes** | A: PC-USER1 → `8.8.8.8` (HQ Internet) · B: PC-BR-MGMT (temporary test host) → `10.10.1.37` (VPN) · C: PC-BR-STAFF → `8.8.8.8` (branch Internet), 4 pings per stage |
| **Expected** | HQ Internet stays up; the branch VPN goes down (documented limitation); branch Internet is unaffected |
| **Lost replies** | A: fault **0**, restore **0** · B: fault **4**, restore **0** · C: fault **0**, restore **0** |
| **Verdict** | **Pass.** The VPN outage is the documented single-peer limitation; HQ and branch Internet access were unaffected |

PC-BR-MGMT is a temporary host in the branch MGMT VLAN; branch staff and guest cannot ping HQ servers by design, so it is the only branch source that can probe the tunnel with ping.

## Baseline
The HQ-R2 session to ISP-B is up and the tunnel is established. Probe A returns TTL 253, the path through HQ-R1 and ISP-A.
```text
HQ-R2#show ip bgp summary          (excerpt)
Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
198.51.100.5    4 64497      23      18        6    0    0 00:00:19        4

BR-R1#show crypto isakmp sa
dst             src             state          conn-id slot status
198.51.100.6    198.51.100.10   QM_IDLE           1082    0 ACTIVE
```
```text
A  PC-USER1 → 8.8.8.8:        Reply from 8.8.8.8: bytes=32 time<1ms TTL=253   (x4)   Lost = 0
B  PC-BR-MGMT → 10.10.1.37:   Reply from 10.10.1.37: bytes=32 time<1ms TTL=125 (x4)   Lost = 0
C  PC-BR-STAFF → 8.8.8.8:     Reply from 8.8.8.8: bytes=32 time<1ms TTL=252   (x4)   Lost = 0
```

## Fault
```text
HQ-R2(config)#interface G0/1
HQ-R2(config-if)#shutdown

*Dec 04, 16:05:33.055: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
*Dec 04, 16:05:33.055: BGP-5-ADJCHANGE: neighbor 198.51.100.5 Down Interface flap
*Dec 04, 16:05:33.055: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down

BR-R1#show crypto isakmp sa
dst             src             state          conn-id slot status

HQ-R1#show ip route | include 10.10.2.0
S       10.10.2.0/24 [1/0] via 10.10.255.66
```
```text
A  PC-USER1 → 8.8.8.8:        Reply from 8.8.8.8: bytes=32 time<1ms TTL=253   (x3, one at 6 ms)   Lost = 0
B  PC-BR-MGMT → 10.10.1.37:   Request timed out.                               (x4)                Lost = 4
C  PC-BR-STAFF → 8.8.8.8:     Reply from 8.8.8.8: bytes=32 time<1ms TTL=252   (x3, one at 10 ms)  Lost = 0
```

## Restore
```text
HQ-R2(config)#interface G0/1
HQ-R2(config-if)#no shutdown

*Dec 04, 16:09:33.099: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
*Dec 04, 16:09:33.099: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
*Dec 04, 16:09:34.099: BGP-5-ADJCHANGE: neighbor 198.51.100.5 Up

HQ-R2#show crypto isakmp sa
dst             src             state          conn-id slot status
198.51.100.10   198.51.100.6    QM_IDLE           1061    0 ACTIVE

BR-R1#show crypto isakmp sa
dst             src             state          conn-id slot status
198.51.100.6    198.51.100.10   QM_IDLE           1003    0 ACTIVE
```
```text
A  PC-USER1 → 8.8.8.8:        Reply from 8.8.8.8: bytes=32 time<1ms TTL=253   (x3, one at 10 ms)  Lost = 0
B  PC-BR-MGMT → 10.10.1.37:   Reply from 10.10.1.37: bytes=32 time<1ms TTL=125 (x4, first at 1 ms) Lost = 0
C  PC-BR-STAFF → 8.8.8.8:     Reply from 8.8.8.8: bytes=32 time<1ms TTL=252   (x4)                 Lost = 0
```

## Result
| Probe | Fault: lost | Restore: lost | Time to recover |
|---|---|---|---|
| A: HQ Internet | 0 of 4 | 0 of 4 | Not affected |
| B: VPN | 4 of 4 | 0 of 4 | Tunnel `QM_IDLE ACTIVE` at the first check after restore; time not measured |
| C: Branch Internet | 0 of 4 | 0 of 4 | Not affected |

| Expected | Observed |
|---|---|
| HQ Internet stays up | Met. Replies continued at TTL 253 |
| Branch VPN goes down | Met. ISAKMP table empty on BR-R1, probe B 4 of 4 lost |
| Branch Internet unaffected | Met. Replies continued at TTL 252 |
| Branch VPN returns on restore | Met. `QM_IDLE ACTIVE` on both peers, probe B 0 of 4 lost |

BGP to ISP-B went down at 16:05:33 and came back up at 16:09:34, one second after the interface returned (device-local clock).

## Findings
- **HQ-R2 is the only VPN termination point, and the branch has one ISP-B path.** When HQ-R2's ISP-B link fails, the branch loses every HQ private address while its own Internet access continues, because BR-R1 reaches ISP-B over its own link. No backup tunnel or path exists.
- **HQ Internet does not depend on ISP-B.** Probe A kept its path through HQ-R1 and ISP-A (TTL 253 before, during and after).
- **HQ-R1's route to the branch stays installed during the outage.** The static `10.10.2.0/24` via HQ-R2 remained in HQ-R1's table while the tunnel was down; it is not tracked and not withdrawn. HQ-R1 therefore keeps handing branch-bound traffic to HQ-R2 (see the follow-up).

## Follow-up: loop prevention on HQ-R2
With the ISP-B link down, HQ-R2's static route to `10.10.2.0/24` via `198.51.100.5` is withdrawn, and its remaining match for branch traffic would be the floating default via HQ-R1. HQ-R1's static route sends the same traffic back to HQ-R2, so the two routers would pass it between them until the TTL expires. HQ-R2 now holds a discard route beside the working one:

```text
ip route 10.10.2.0 255.255.255.0 198.51.100.5
ip route 10.10.2.0 255.255.255.0 Null0 250
```

The `/24` Null0 route at AD 250 is installed only when the AD 1 route is gone, and it wins over the default by prefix length, so branch-bound traffic is dropped at HQ-R2. Both routes are in `configs/HQ-R2.txt`.

## Limitations
- Single run, 4-ping bursts per stage; the VPN recovery time was not measured, and the capture does not record whether the peers were reloaded.
- `show ip bgp summary` captured during the fault still listed the neighbor, which conflicts with the `ADJCHANGE` message; the session state above is taken from the syslog.
- The failure is a shutdown of the HQ-R2 interface; an ISP-side failure was not tested.
- The Null0 route was added after this test and the fault was not re-run with it in place.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
