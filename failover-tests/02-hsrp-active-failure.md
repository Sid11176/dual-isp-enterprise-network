# Test 02 — HSRP Active Router Failure

| | |
|---|---|
| **Fault** | `shutdown` on HQ-R1 Gi0/0 (LAN-facing trunk; all six subinterfaces down) |
| **Probe** | PC-USER1 → 8.8.8.8 (`ping`, `tracert`); HQ-R2 NAT table |
| **Expected** | HQ-R2 becomes Active for all six groups; Internet traffic continues through HQ-R2 and returns to it; HQ-R1 reclaims Active on restore (preempt) |
| **Lost replies** | Run 1 (before the fix): 12 consecutive, no recovery · Run 2 (after the fix): 0 of 4 once HQ-R2 was Active; loss during the cutover itself not measured |
| **Verdict** | **Pass after fix.** Run 1 exposed a NAT return-path defect; it was root-caused, fixed with per-router `/32` advertisements, and verified in Run 2 |

## Baseline
```text
HQ-R2#show standby brief
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   100   Standby  10.10.0.2       local           10.10.0.1
Gig         20   100   Standby  10.10.0.130     local           10.10.0.129
Gig         30   100   Standby  10.10.0.194     local           10.10.0.193
Gig         40   100   Standby  10.10.1.2       local           10.10.1.1
Gig         50   100   Standby  10.10.1.34      local           10.10.1.33
Gig         99   100   Standby  10.10.1.52      local           10.10.1.49
```

## Run 1: defect found
Same fault, with only the shared `192.0.2.0/24` advertised by both routers.

```text
C:\>ping -t 8.8.8.8      (excerpt)
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253     (x17)
Request timed out.                                (x12, no recovery; ping stopped)

INET#show ip bgp      (during the fault)
*> 192.0.2.0/24      198.51.100.13            0     0     0 64496 64500 i
```
HQ-R2 became Active on all six groups and translated the traffic to `192.0.2.2` (its NAT table showed the PC-USER1 sessions), so the outbound half worked. The replies did not return.

**Root cause.** Each HQ router has its own NAT address (`192.0.2.1` on HQ-R1, `192.0.2.2` on HQ-R2), but both advertised the same `/24`. HQ-R1 kept advertising it with its LAN side down, and INET's best path for the `/24` stayed via ISP-A. Replies to `192.0.2.2` were therefore delivered to HQ-R1, which holds no translation for them. The mechanism is inferred from the NAT table and INET's path selection; the drop at HQ-R1 was not captured.

HSRP moved the LAN gateway, but nothing moved the inbound path. Test 01 did not show the problem because ISP-A is down there and INET's only path back is through ISP-B to HQ-R2.

## Fix
Packet Tracer 9 has no `route-map`, `local-preference`, `weight` or AS-path prepend and no iBGP, so the shared `/24` cannot be withdrawn conditionally. Instead, each router also originates its own NAT address as a `/32`. INET then chooses the return path by longest prefix match for each NAT address, whatever it prefers for the `/24`.

```text
! HQ-R1
ip route 192.0.2.1 255.255.255.255 Null0
router bgp 64500
 network 192.0.2.1 mask 255.255.255.255
! HQ-R2
ip route 192.0.2.2 255.255.255.255 Null0
router bgp 64500
 network 192.0.2.2 mask 255.255.255.255
```
INET holds `192.0.2.1/32` via ISP-A and `192.0.2.2/32` via the ISP-B-UP path (`64499 64497 64500`); the tables are below and in the Test 05 baseline. The `/24` stays in place as the covering route.

## Run 2: fault
```text
HQ-R1(config)#interface g0/0
HQ-R1(config-if)#shutdown

*Nov 30, 03:30:12.3030: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
   ... subinterfaces Gi0/0.10, .20, .30, .40, .50, .99 also down ...
```
```text
C:\>ping 8.8.8.8

Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time=1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>tracert 8.8.8.8

  1   0 ms      0 ms      0 ms      10.10.0.3        (HQ-R2)
  2   0 ms      0 ms      0 ms      198.51.100.5     (ISP-B)
  3   10 ms     0 ms      10 ms     198.51.100.18
  4   0 ms      0 ms      0 ms      8.8.8.8
```
Replies return with TTL 252 (the ISP-B path) and the first hop is HQ-R2, which is now the gateway for PC-USER1.

### State during the fault
```text
HQ-R2#show standby brief
Gig         10   100   Active   local           unknown         10.10.0.1
Gig         20   100   Active   local           unknown         10.10.0.129
Gig         30   100   Active   local           unknown         10.10.0.193
Gig         40   100   Active   local           unknown         10.10.1.1
Gig         50   100   Active   local           unknown         10.10.1.33
Gig         99   100   Active   local           unknown         10.10.1.49

HQ-R2#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 192.0.2.2:29      10.10.0.16:29      8.8.8.8:29         8.8.8.8:29
icmp 192.0.2.2:30      10.10.0.16:30      8.8.8.8:30         8.8.8.8:30
icmp 192.0.2.2:31      10.10.0.16:31      8.8.8.8:31         8.8.8.8:31
icmp 192.0.2.2:32      10.10.0.16:32      8.8.8.8:32         8.8.8.8:32
```
```text
INET#show ip bgp
   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*  192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*>                   198.51.100.13            0     0     0 64496 64500 i
*> 192.0.2.1/32      198.51.100.13            0     0     0 64496 64500 i
*> 192.0.2.2/32      198.51.100.21            0     0     0 64499 64497 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```
INET's best path for the `/24` is still via ISP-A (`198.51.100.13`), since the ISP-A session is unaffected by this fault. The `/32` for HQ-R2's NAT address is learned only through the ISP-B-UP path (`198.51.100.21`, AS path `64499 64497 64500`), and the longer prefix wins, so replies to `192.0.2.2` go to HQ-R2.

## Run 2: restore
```text
HQ-R1(config-if)#no shutdown

*Nov 30, 03:32:51.3232: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
*Nov 30, 03:32:59.3232:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.30 Grp 30 state Standby -> Active
*Nov 30, 03:33:00.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.10 Grp 10 state Standby -> Active
*Nov 30, 03:33:00.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.50 Grp 50 state Standby -> Active
*Nov 30, 03:33:01.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.20 Grp 20 state Standby -> Active
*Nov 30, 03:33:01.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.99 Grp 99 state Standby -> Active
*Nov 30, 03:33:01.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.40 Grp 40 state Standby -> Active
```
```text
HQ-R2#show standby brief
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   100   Standby  10.10.0.2       local           10.10.0.1
Gig         20   100   Standby  10.10.0.130     local           10.10.0.129
Gig         30   100   Standby  10.10.0.194     local           10.10.0.193
Gig         40   100   Standby  10.10.1.2       local           10.10.1.1
Gig         50   100   Standby  10.10.1.34      local           10.10.1.33
Gig         99   100   Standby  10.10.1.52      local           10.10.1.49

C:\>ping 8.8.8.8
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253     (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>tracert 8.8.8.8
  1   0 ms      0 ms      0 ms      10.10.0.2        (HQ-R1)
  2   0 ms      14 ms     0 ms      198.51.100.1     (ISP-A)
  3   0 ms      10 ms     0 ms      8.8.8.8
```

## Result
| Criterion | Result | Evidence |
|---|---|---|
| HQ-R2 takes over all six HSRP groups | Pass | Active on groups 10/20/30/40/50/99 |
| Outbound traffic forwarded and translated by HQ-R2 | Pass | tracert via `10.10.0.3` → ISP-B; NAT table shows PC-USER1 translated to `192.0.2.2` |
| Replies return to HQ-R2 (Internet connectivity continues) | Pass after fix | Run 1: 12 timeouts, no recovery. Run 2: 4 of 4 replies, TTL 252 |
| HQ-R1 reclaims Active on restore (preempt) | Pass | All six groups Standby → Active 8 to 10 s after Gi0/0 came up; ping 4 of 4 via HQ-R1 and ISP-A |

## Findings
- **HSRP alone does not fix the inbound path.** HSRP moves the gateway; return traffic follows BGP. In a dual-homed design with independent NAT pools, each NAT address needs its own route toward the router that owns it.
- **The fix works within Packet Tracer's limits.** A longest-prefix `/32` per router gave the behavior that conditional advertisement would give in production, with no unsupported feature. A production network would normally use iBGP and local preference, or a shared NAT pool, instead.
- **Failback takes 8 to 10 s.** The six groups returned to HQ-R1 between 03:32:59 and 03:33:01, after the interface came up at 03:32:51.

## Limitations
- Run 2 used single `ping` and `tracert` captures after the takeover, not a continuous ping. Packet loss during the cutover and during the restore is not measured.
- HSRP takeover time is not measured (only failback, from the log timestamps).
- Single run for each of the two cases.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
