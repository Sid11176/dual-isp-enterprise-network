# Test 05 — Inbound Path Check
**Fault:** `shutdown` on INET Gi0/0 (the interface facing ISP-A)  |  **Traffic:** PC-USER1 → 8.8.8.8, `ping -t` (secondary evidence)
**Expected:** INET moves the best path for 192.0.2.0/24 from the ISP-A path to the ISP-B-UP path, then back on restore.
This test proves inbound route selection (control plane). Client pings may still fail while ISP-A's default stays active; if so, record as a Finding, not a Fail.

## Baseline
INET: `show ip bgp` (full table used as evidence)
```
   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*  192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*>                   198.51.100.13            0     0     0 64496 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```
Both paths to 192.0.2.0/24 are present. INET prefers ISP-A (198.51.100.13, AS path length 2) over the longer ISP-B-UP path (198.51.100.21, length 3).

## Fault injected
INET: `interface g0/0` → `shutdown`
```
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%BGP-5-ADJCHANGE: neighbor 198.51.100.13 Down Interface flap
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
```
Ping from PC-USER1:
```
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253     (x4)
Reply from 198.51.100.1: Destination host unreachable.
Request timed out.
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252     (x5)

Packets: Sent = 11, Received = 9, Lost = 2 (19% loss)
```
Lost replies: **2** (one "Destination host unreachable" from ISP-A's 198.51.100.1, one timeout). Replies then resumed with TTL 252, one hop longer than before.

## During fault
INET: `show ip bgp` (path via ISP-B-UP)
```
   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*> 192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```
HQ-R1: `show ip route | include 0.0.0.0`
```
Gateway of last resort is 10.10.255.66 to network 0.0.0.0
S*   0.0.0.0/0 [250/0] via 10.10.255.66
```
HQ-R1 was left with only its floating static default (AD 250, via HQ-R2); no BGP-learned default from ISP-A is installed.

## Restored
INET: `interface g0/0` → `no shutdown`
```
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
%BGP-5-ADJCHANGE: neighbor 198.51.100.13 Up
```
Ping started while the fault was still in place, then restored:
```
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252     (x7, during fault)
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253     (x9, after restore)

Packets: Sent = 16, Received = 16, Lost = 0 (0% loss)
```
Lost replies: **0**. The TTL moving from 252 back to 253 marks the path returning to the shorter route.

INET: `show ip bgp`
```
   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*  192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*>                   198.51.100.13            0     0     0 64496 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```

## Result
| Lost replies (fault) | Lost replies (restore) | Mechanism confirmed | Verdict |
|---|---|---|---|
| 2 | 0 | INET path for 192.0.2.0/24 switched ISP-A → ISP-B-UP → ISP-A | **Pass** |

Finding: brief outbound loss through ISP-A while its INET link was down. ISP-A returned one "Destination host unreachable" and one probe timed out (2 lost replies). HQ-R1 then used its floating static default via HQ-R2 and replies resumed without intervention.

Lab figures only.