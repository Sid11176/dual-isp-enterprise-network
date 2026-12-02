# Test 01 — ISP-A Failure
**Fault:** `shutdown` on HQ-R1 Gi0/1 (link to ISP-A)  |  **Traffic:** PC-USER1 → 8.8.8.8, `ping -t`
**Expected:** BGP session to ISP-A drops; traffic reaches `8.8.8.8` and `publicwebsite.com` through HQ-R2 via the AD 250 floating static, NAT'd to `192.0.2.2`; HQ-R1 returns to the ISP-A BGP routes on restore with no manual cleanup.

## Baseline
HQ-R1: `show ip bgp`
```text
HQ-R1#show ip bgp
BGP table version is 4, local router ID is 10.10.255.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        198.51.100.1             0     0     0 64496 64498 i
*> 198.51.100.8/30   198.51.100.1             0     0     0 64496 64498 64499 64497 i
*> 203.0.113.16/30   198.51.100.1             0     0     0 64496 64498 i
```
HQ-R1: `show ip route | include 0.0.0.0` (floating static in place, unchanged through the test)
```text
HQ-R1#show ip route | include 0.0.0.0
Gateway of last resort is 10.10.255.66 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 16 subnets, 6 masks
S*   0.0.0.0/0 [250/0] via 10.10.255.66
```
PC-USER1: `tracert 8.8.8.8` (exits via ISP-A, `198.51.100.1`)
```text
C:\>tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      10.10.0.2
  2   10 ms     11 ms     0 ms      198.51.100.1
  3   0 ms      10 ms     0 ms      8.8.8.8

Trace complete.
```

## Fault injected
HQ-R1: `conf t` → `interface g0/1` → `shutdown`
Lost replies: 1
```text
*Nov 30, 01:27:01.2727: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
*Nov 30, 01:27:01.2727: BGP-5-ADJCHANGE: neighbor 198.51.100.1 Down Interface flap
*Nov 30, 01:27:01.2727: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
```
PC-USER1: `ping -t 8.8.8.8` (the single timeout is the cutover; TTL 253 → 252 shows the extra hop)
```text
C:\>ping -t 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Request timed out.
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=6ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time=11ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=15ms TTL=252

Ping statistics for 8.8.8.8:
    Packets: Sent = 18, Received = 17, Lost = 1 (6% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 15ms, Average = 2ms
```

## During fault
HQ-R1: `show ip bgp` (ISP-A routes withdrawn; only the locally originated prefix remains)
```text
HQ-R1#show ip bgp
BGP table version is 5, local router ID is 10.10.255.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 192.0.2.0/24      0.0.0.0                  0     0     0 64500 i
```
PC-USER1: `tracert 8.8.8.8` (HQ-R1 → HQ-R2 `10.10.0.3` → ISP-B `198.51.100.5`)
```text
C:\>tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      10.10.0.2
  2   *         0 ms      0 ms      10.10.0.3
  3   0 ms      10 ms     0 ms      198.51.100.5
  4   10 ms     0 ms      0 ms      198.51.100.18
  5   0 ms      0 ms      12 ms     8.8.8.8

Trace complete.
```
PC-USER1: `ping publicwebsite.com`
```text
C:\>ping publicwebsite.com

Pinging 203.0.113.18 with 32 bytes of data:

Reply from 203.0.113.18: bytes=32 time=1ms TTL=124
Reply from 203.0.113.18: bytes=32 time=10ms TTL=124
Reply from 203.0.113.18: bytes=32 time<1ms TTL=124
Reply from 203.0.113.18: bytes=32 time=11ms TTL=124

Ping statistics for 203.0.113.18:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```
HQ-R2: `show ip nat translations` (traffic now translated to `192.0.2.2`)
```text
HQ-R2#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 192.0.2.2:25      10.10.0.11:25      203.0.113.18:25    203.0.113.18:25
icmp 192.0.2.2:26      10.10.0.11:26      203.0.113.18:26    203.0.113.18:26
icmp 192.0.2.2:27      10.10.0.11:27      203.0.113.18:27    203.0.113.18:27
icmp 192.0.2.2:28      10.10.0.11:28      203.0.113.18:28    203.0.113.18:28
```

## Restored
HQ-R1: `no shutdown` on g0/1
Lost replies: not recorded
```text
*Nov 30, 01:29:49.2929: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
*Nov 30, 01:29:49.2929: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
```
HQ-R1: `show ip bgp` (ISP-A routes re-learned)
```text
HQ-R1#show ip bgp
BGP table version is 8, local router ID is 10.10.255.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        198.51.100.1             0     0     0 64496 64498 i
*> 192.0.2.0/24      0.0.0.0                  0     0     0 64500 i
*> 198.51.100.8/30   198.51.100.1             0     0     0 64496 64498 64499 64497 i
*> 203.0.113.16/30   198.51.100.1             0     0     0 64496 64498 i
```
PC-USER1: `tracert 8.8.8.8` (back on the ISP-A path)
```text
C:\>tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      10.10.0.2
  2   0 ms      0 ms      0 ms      198.51.100.1
  3   11 ms     11 ms     0 ms      8.8.8.8

Trace complete.
```

## Result
| Lost replies (fault) | Lost replies (restore) | Mechanism confirmed | Verdict |
|---|---|---|---|
| 1 of 18 (6%) | not recorded | BGP session down, ISP-A routes withdrawn; AD 250 static via HQ-R2 carries traffic with NAT `192.0.2.2`; ISP-A path and routes return on restore with only `no shutdown` | Pass |

**Finding:** HSRP stays Active on HQ-R1 throughout, so during the fault traffic goes PC → HQ-R1 → HQ-R2 → ISP-B, one extra hop compared with exiting directly on HQ-R2. Failover works, and the extra hop is the cost of not tracking the uplink in HSRP.

Lab figures only.
