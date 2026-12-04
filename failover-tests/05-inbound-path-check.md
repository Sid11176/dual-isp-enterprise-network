# Test 05 — Inbound Path Check

| | |
|---|---|
| **Fault** | `shutdown` on INET Gi0/0 (interface facing ISP-A) |
| **Probe** | INET `show ip bgp` (primary, control plane); PC-USER1 → 8.8.8.8, `ping -t` (secondary) |
| **Expected** | INET moves the best path for `192.0.2.0/24` from the ISP-A path to the ISP-B-UP path, then back on restore |
| **Lost replies** | Fault: **2** · Restore: **0** |
| **Verdict** | **Pass** |

This test proves inbound route selection. Client pings are secondary evidence.

## Baseline
Both paths to `192.0.2.0/24` are present. INET prefers ISP-A (`198.51.100.13`, AS path length 2) over the ISP-B-UP path (`198.51.100.21`, length 3).
```text
INET#show ip bgp 
BGP table version is 14, local router ID is 8.8.8.8
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*  192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*>                   198.51.100.13            0     0     0 64496 64500 i
*> 192.0.2.1/32      198.51.100.13            0     0     0 64496 64500 i
*> 192.0.2.2/32      198.51.100.21            0     0     0 64499 64497 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```

## Fault
```text
INET(config)#interface g0/0
INET(config-if)#shutdown

INET(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%BGP-5-ADJCHANGE: neighbor 198.51.100.13 Down Interface flap

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
```
```text
C:\>ping -t 8.8.8.8      (excerpt)
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253                  (x4)
Reply from 198.51.100.1: Destination host unreachable.
Request timed out.
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252                  (x5)

Packets: Sent = 11, Received = 9, Lost = 2 (19% loss)
```
Replies resumed with TTL 252, one hop longer than before.

### State during the fault
```text
INET#show ip bgp 
BGP table version is 10, local router ID is 8.8.8.8
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*> 192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*> 192.0.2.2/32      198.51.100.21            0     0     0 64499 64497 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i

HQ-R1#show ip route | include 0.0.0.0
Gateway of last resort is 10.10.255.66 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 16 subnets, 6 masks
S*   0.0.0.0/0 [250/0] via 10.10.255.66
```
HQ-R1 holds only its floating static default (AD 250, via HQ-R2); no BGP-learned default is installed.

## Restore
```text
INET(config)#interface g0/0
INET(config-if)#no shutdown

INET(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```
```text
C:\>ping -t 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=10ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=20ms TTL=253
Reply from 8.8.8.8: bytes=32 time=10ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=11ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=12ms TTL=253
Request timed out.
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time=1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=13ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=17ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252

Ping statistics for 8.8.8.8:
    Packets: Sent = 108, Received = 107, Lost = 1 (1% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 20ms, Average = 2ms
```
```text
INET#show ip bgp 
BGP table version is 12, local router ID is 8.8.8.8
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*  192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*>                   198.51.100.13            0     0     0 64496 64500 i
*> 192.0.2.1/32      198.51.100.13            0     0     0 64496 64500 i
*> 192.0.2.2/32      198.51.100.21            0     0     0 64499 64497 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```

## Result
| Check | Result | Evidence |
|---|---|---|
| Best path for `192.0.2.0/24` moves to ISP-B-UP when the ISP-A link fails | Pass | Best path via `198.51.100.21`, AS path `64499 64497 64500` |
| Best path returns to ISP-A on restore | Pass | Best path via `198.51.100.13`, AS path `64496 64500`; ISP-B-UP retained as alternate |
| Outbound traffic recovers without intervention | Pass | 2 lost replies, then floating static via HQ-R2; TTL 252 |
| Restore is non-disruptive | Pass | 0 lost replies; TTL 252 → 253 marks the return to the shorter path |

## Findings
- **Inbound preference is set by AS-path length alone.** The ISP-B-UP transit router lengthens the ISP-B path to 3, so INET prefers ISP-A (2) and fails over to ISP-B-UP only when the ISP-A path disappears. No policy attributes are involved, because Packet Tracer 9 does not support them.
- **Brief outbound loss.** While INET's ISP-A link was down, ISP-A returned one "Destination host unreachable" and one probe timed out (2 lost replies). HQ-R1 then used its floating static default via HQ-R2 and replies resumed without intervention.
- **Relation to Test 02.** The inbound path moves here because ISP-A reachability is lost. In Test 02, HQ-R1's LAN-side failure leaves the ISP-A session and its advertisement intact, so INET does not re-select and the return path is not corrected.

## Limitations
- Single run.
- The failure is injected on the INET side of the ISP-A link; HQ-R1's BGP table was not captured during the fault (its default route output is used instead).

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
