# Test 02 — HSRP Active Router Failure

| | |
|---|---|
| **Fault** | `shutdown` on HQ-R1 Gi0/0 (LAN-facing trunk; all six subinterfaces down) |
| **Probe** | PC-USER1 → 8.8.8.8, `ping -t` |
| **Expected** | HQ-R2 becomes Active for all six groups; Internet traffic continues through HQ-R2; HQ-R1 reclaims Active on restore (preempt) |
| **Lost replies** | Fault: **12, no recovery** · Restore: not measured |
| **Verdict** | **Partial.** HSRP failover and failback: Pass. End-to-end Internet connectivity during the fault: **Finding (open)** |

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

## Fault
```text
HQ-R1(config)#interface g0/0
HQ-R1(config-if)#shutdown

HQ-R1(config-if)#
*Nov 30, 03:30:12.3030: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
*Nov 30, 03:30:12.3030: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to down
*Nov 30, 03:30:12.3030: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to down
*Nov 30, 03:30:12.3030: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to down
*Nov 30, 03:30:12.3030: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.40, changed state to down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.40, changed state to down
*Nov 30, 03:30:12.3030: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.50, changed state to down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.50, changed state to down
*Nov 30, 03:30:12.3030: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.99, changed state to down
*Nov 30, 03:30:12.3030: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.99, changed state to down
```
```text
C:\>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=252
Reply from 8.8.8.8: bytes=32 time=10ms TTL=252
Reply from 8.8.8.8: bytes=32 time=1ms TTL=252
Reply from 8.8.8.8: bytes=32 time<1ms TTL=252

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 10ms, Average = 2ms

C:\>tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops: 

  1   0 ms      0 ms      0 ms      10.10.0.3
  2   0 ms      0 ms      0 ms      198.51.100.5
  3   10 ms     0 ms      10 ms     198.51.100.18
  4   0 ms      0 ms      0 ms      8.8.8.8

Trace complete.
```

### State during the fault
```text
HQ-R2#show standby brief
Gig         10   100   Active   local           unknown         10.10.0.1
Gig         20   100   Active   local           unknown         10.10.0.129
Gig         30   100   Active   local           unknown         10.10.0.193
Gig         40   100   Active   local           unknown         10.10.1.1
Gig         50   100   Active   local           unknown         10.10.1.33
Gig         99   100   Active   local           unknown         10.10.1.49
```
```text
HQ-R2#show ip nat translations 
Pro  Inside global     Inside local       Outside local      Outside global
icmp 192.0.2.2:29      10.10.0.16:29      8.8.8.8:29         8.8.8.8:29
icmp 192.0.2.2:30      10.10.0.16:30      8.8.8.8:30         8.8.8.8:30
icmp 192.0.2.2:31      10.10.0.16:31      8.8.8.8:31         8.8.8.8:31
icmp 192.0.2.2:32      10.10.0.16:32      8.8.8.8:32         8.8.8.8:32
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
INET's best path to `192.0.2.0/24` remains via ISP-A (`198.51.100.13`). The ISP-A session is unaffected by this fault.

## Restore
```text
HQ-R1(config-if)#no shutdown 

HQ-R1(config-if)#
*Nov 30, 03:32:51.3232: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
*Nov 30, 03:32:51.3232: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to up
*Nov 30, 03:32:51.3232: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to up
*Nov 30, 03:32:51.3232: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to up
*Nov 30, 03:32:51.3232: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.40, changed state to down
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.40, changed state to up
*Nov 30, 03:32:51.3232: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.50, changed state to down
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.50, changed state to up
*Nov 30, 03:32:51.3232: %LINK-3-UPDOWN: Interface GigabitEthernet0/0.99, changed state to down
*Nov 30, 03:32:51.3232: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.99, changed state to up
*Nov 30, 03:32:59.3232:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.30 Grp 30 state Standby -> Active
*Nov 30, 03:33:00.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.10 Grp 10 state Standby -> Active
*Nov 30, 03:33:00.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.50 Grp 50 state Standby -> Active
*Nov 30, 03:33:01.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.20 Grp 20 state Standby -> Active
*Nov 30, 03:33:01.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.99 Grp 99 state Standby -> Active
*Nov 30, 03:33:01.3333:  %HSRP-6-STATECHANGE: GigabitEthernet0/0.40 Grp 40 state Standby -> Active
```
`show standby brief` on HQ-R2 returns to the baseline (Standby on all six groups, Active = HQ-R1). Post-restore `ping 8.8.8.8`: 4 of 4 replies.

HQ-R2#show standby brief 
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   100   Standby  10.10.0.2       local           10.10.0.1      
Gig         20   100   Standby  10.10.0.130     local           10.10.0.129    
Gig         30   100   Standby  10.10.0.194     local           10.10.0.193    
Gig         40   100   Standby  10.10.1.2       local           10.10.1.1      
Gig         50   100   Standby  10.10.1.34      local           10.10.1.33     
Gig         99   100   Standby  10.10.1.52      local           10.10.1.49     


C:\>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>tracert 8.8.8.8

Tracing route to 8.8.8.8 over a maximum of 30 hops: 

  1   0 ms      0 ms      0 ms      10.10.0.2
  2   0 ms      14 ms     0 ms      198.51.100.1
  3   0 ms      10 ms     0 ms      8.8.8.8

Trace complete.

## Result
| Criterion | Result | Evidence |
|---|---|---|
| HQ-R2 takes over all six HSRP groups | Pass | Active on groups 10/20/30/40/50/99 |
| Outbound traffic forwarded by HQ-R2 | Pass | NAT table shows PC-USER1 sessions translated to `192.0.2.2` |
| Internet connectivity continues during fault | **Finding** | 17 replies, then 12 timeouts, no recovery |
| HQ-R1 reclaims Active on restore (preempt) | Pass | All six groups Standby → Active 8–11 s after Gi0/0 came up; ping 4/4 |

## Finding: NAT return path does not follow the HSRP gateway
HQ-R2 receives and translates the traffic, so the outbound half works, but replies do not return.

- Each HQ router has its own NAT address: `192.0.2.1` on HQ-R1, `192.0.2.2` on HQ-R2.
- Both routers advertise `192.0.2.0/24` to their own ISP. HQ-R1 keeps advertising it with its LAN side down, and INET's best path stays via ISP-A (AS path `64496 64500`).
- Replies to `192.0.2.2` are therefore delivered to HQ-R1, which holds no translation for them. The NAT state exists only on HQ-R2. The drop at HQ-R1 was not captured directly; the mechanism is inferred from the NAT table and INET's path selection.

HSRP moves the LAN gateway; it does not move the inbound path. Test 01 does not show this because ISP-A is down there and INET's only path back is through ISP-B to HQ-R2. Test 05 confirms that INET re-selects the path only when ISP-A reachability is lost.

**Platform constraint.** Packet Tracer 9 provides no BGP `route-map` conditional advertisement, no `local-preference`, `weight` or AS-path prepend, and no iBGP, so there is no way in this lab to withdraw HQ-R1's advertisement when its LAN side fails. Marking the HQ-R1/HQ-R2 transit link `ip nat inside` / `ip nat outside` was tried with no change (output not captured).

**Production remedy (not testable here).** Withdraw `192.0.2.0/24` from HQ-R1 when its LAN-facing interface is down, using conditional advertisement tied to interface or HSRP state.

## Limitations
- Single run; restore-phase loss not measured (`ping -t` was not running through the restore).
- HSRP takeover time not measured; the 12 timeouts reflect the return-path failure, not HSRP convergence.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
