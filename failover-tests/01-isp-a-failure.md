# Test 01 — ISP-A Failure

| | |
|---|---|
| **Fault** | `shutdown` on HQ-R1 Gi0/1 (link to ISP-A) |
| **Probe** | PC-USER1 → 8.8.8.8, `ping -t`; PC-USER1 → `publicwebsite.com` |
| **Expected** | BGP session to ISP-A drops; traffic reaches the Internet through HQ-R2 via the AD 250 floating static, NAT'd to `192.0.2.2`; HQ-R1 returns to the ISP-A BGP routes on restore with no manual cleanup |
| **Lost replies** | Fault: **1 of 18** · Restore: not measured |
| **Verdict** | **Pass** |

## Baseline
HQ-R1 learns the Internet prefixes from ISP-A over eBGP; the floating static default is installed but not preferred.

```text
HQ-R1#show ip bgp 
BGP table version is 6, local router ID is 10.10.255.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        198.51.100.1             0     0     0 64496 64498 i
*> 192.0.2.0/24      0.0.0.0                  0     0     0 64500 i
*> 192.0.2.1/32      0.0.0.0                  0     0     0 64500 i
*> 198.51.100.8/30   198.51.100.1             0     0     0 64496 64498 64499 64497 i
*> 203.0.113.16/30   198.51.100.1             0     0     0 64496 64498 i

HQ-R1#show ip route | include 0.0.0.0
Gateway of last resort is 10.10.255.66 to network 0.0.0.0
     10.0.0.0/8 is variably subnetted, 16 subnets, 6 masks
S*   0.0.0.0/0 [250/0] via 10.10.255.66
```
```text
C:\>tracert 8.8.8.8
  1   0 ms      0 ms      0 ms      10.10.0.2
  2   10 ms     11 ms     0 ms      198.51.100.1
  3   0 ms      10 ms     0 ms      8.8.8.8
```

## Fault
```text
HQ-R1(config-if)# shutdown
*Nov 30, 01:27:01.2727: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
*Nov 30, 01:27:01.2727: BGP-5-ADJCHANGE: neighbor 198.51.100.1 Down Interface flap
```
```text
C:\>ping -t 8.8.8.8      (excerpt)
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253     (x6)
Request timed out.
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252     (x11)

Packets: Sent = 18, Received = 17, Lost = 1 (6% loss)
```

### State during the fault
```text
HQ-R1#show ip bgp 
BGP table version is 9, local router ID is 10.10.255.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 192.0.2.0/24      0.0.0.0                  0     0     0 64500 i
*> 192.0.2.1/32      0.0.0.0                  0     0     0 64500 i
```
```text
C:\>tracert 8.8.8.8
  1   0 ms      0 ms      0 ms      10.10.0.2        (HQ-R1)
  2   *         0 ms      0 ms      10.10.0.3        (HQ-R2)
  3   0 ms      10 ms     0 ms      198.51.100.5     (ISP-B)
  4   10 ms     0 ms      0 ms      198.51.100.18
  5   0 ms      0 ms      12 ms     8.8.8.8
```
```text
C:\>ping publicwebsite.com
Reply from 203.0.113.18: bytes=32 time=1ms TTL=124     (x4, 0% loss)

HQ-R2#show ip nat translations      (excerpt)
icmp 192.0.2.2:25      10.10.0.11:25      203.0.113.18:25    203.0.113.18:25
icmp 192.0.2.2:26      10.10.0.11:26      203.0.113.18:26    203.0.113.18:26
```

## Restore
```text
HQ-R1(config-if)# no shutdown
*Nov 30, 01:29:49.2929: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
```
```text
HQ-R1#show ip bgp 
BGP table version is 12, local router ID is 10.10.255.1
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        198.51.100.1             0     0     0 64496 64498 i
*> 192.0.2.0/24      0.0.0.0                  0     0     0 64500 i
*> 192.0.2.1/32      0.0.0.0                  0     0     0 64500 i
*> 198.51.100.8/30   198.51.100.1             0     0     0 64496 64498 64499 64497 i
*> 203.0.113.16/30   198.51.100.1             0     0     0 64496 64498 i

C:\>tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops: 

  1   4 ms      4 ms      4 ms      10.10.0.2
  2   6 ms      6 ms      6 ms      198.51.100.1
  3   8 ms      8 ms      8 ms      8.8.8.8

Trace complete.
```

## Result
| Check | Result | Evidence |
|---|---|---|
| BGP session to ISP-A drops; ISP-A routes withdrawn | Pass | Adjacency down log; BGP table reduced to the locally originated `192.0.2.0/24` and `192.0.2.1/32` |
| Internet reachable via HQ-R2 | Pass | 1 lost reply at cutover; tracert via `10.10.0.3` → ISP-B; TTL 253 → 252 |
| Source NAT'd to `192.0.2.2` | Pass | HQ-R2 translations for PC-USER1 sessions to `203.0.113.18` |
| Automatic return to ISP-A on restore | Pass | `no shutdown` only; BGP routes re-learned, tracert back via `198.51.100.1` |

## Findings
- **Extra hop during failover.** HSRP stays Active on HQ-R1, so traffic crosses PC → HQ-R1 → HQ-R2 → ISP-B instead of leaving directly from HQ-R2. Tracking the ISP-A uplink in HSRP would remove the hop; it is not configured in this design.
- **Detection method.** The fault is a local link-down, which tears the BGP session down immediately. A failure upstream with the link still up would be detected by the BGP hold timer; that case is not measured here.

## Limitations
- Single run; restore-phase loss not recorded.
- NAT evidence is taken from the `publicwebsite.com` sessions; path evidence for 8.8.8.8 is the tracert and TTL change.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
