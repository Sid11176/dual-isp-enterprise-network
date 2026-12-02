# Test 02 — HSRP Active Router Failure
**Fault:** `shutdown` on HQ-R1 Gi0/0  |  **Traffic:** PC-USER1 → 8.8.8.8, `ping -t`
**Expected:** HQ-R2 becomes Active for all six groups; traffic keeps flowing through HQ-R2; HQ-R1 reclaims Active on restore (preempt).

## Baseline
HQ-R2: `show standby brief` (HQ-R1 Active, HQ-R2 Standby on every group)
```text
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
```

## Fault injected
HQ-R1: `conf t` → `interface g0/0` → `shutdown`
Lost replies: 12, no recovery (ping stopped after 12 consecutive timeouts)
```text
*Nov 30, 05:51:38.5151: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
*Nov 30, 05:51:38.5151: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
(subinterfaces Gi0/0.10, .20, .30, .40, .50, .99 also down)
```
PC-USER1: `ping -t 8.8.8.8`
```text
C:\>ping -t 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=27ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

## During fault
HQ-R2: `show standby brief` (HQ-R2 Active on all groups, no Standby)
```text
HQ-R2#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         10   100   Active   local           unknown         10.10.0.1
Gig         20   100   Active   local           unknown         10.10.0.129
Gig         30   100   Active   local           unknown         10.10.0.193
Gig         40   100   Active   local           unknown         10.10.1.1
Gig         50   100   Active   local           unknown         10.10.1.33
Gig         99   100   Active   local           unknown         10.10.1.49
```
HQ-R2: `show ip nat translations` (PC-USER1 traffic reaches HQ-R2 and is translated to `192.0.2.2`)
```text
HQ-R2#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 192.0.2.2:79      10.10.0.11:79      8.8.8.8:79         8.8.8.8:79
icmp 192.0.2.2:80      10.10.0.11:80      8.8.8.8:80         8.8.8.8:80
icmp 192.0.2.2:81      10.10.0.11:81      8.8.8.8:81         8.8.8.8:81
icmp 192.0.2.2:82      10.10.0.11:82      8.8.8.8:82         8.8.8.8:82
```

INET: `show ip bgp` (best path to `192.0.2.0/24` is via ISP-A `198.51.100.13`; the ISP-B-UP path is not best. ISP-A's session is unaffected by this fault, so this is the path replies take)
```text
INET#show ip bgp
BGP table version is 20, local router ID is 8.8.8.8
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete

   Network          Next Hop            Metric LocPrf Weight Path
*> 8.8.8.8/32        0.0.0.0                  0     0 32768 i
*  192.0.2.0/24      198.51.100.21            0     0     0 64499 64497 64500 i
*>                   198.51.100.13            0     0     0 64496 64500 i
*> 198.51.100.8/30   198.51.100.21            0     0     0 64499 64497 i
*> 203.0.113.16/30   0.0.0.0                  0     0 32768 i
```

## Restored
HQ-R1: `no shutdown` on g0/0
Lost replies: not measured (`ping -t` was not running through the restore); post-restore `ping 8.8.8.8`: 4 of 4 replies
```text
*Nov 30, 05:53:57.5353: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
*Nov 30, 05:53:57.5353: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
*Nov 30, 05:54:05.5454: %HSRP-6-STATECHANGE: GigabitEthernet0/0.30 Grp 30 state Standby -> Active
*Nov 30, 05:54:06.5454: %HSRP-6-STATECHANGE: GigabitEthernet0/0.10 Grp 10 state Standby -> Active
*Nov 30, 05:54:06.5454: %HSRP-6-STATECHANGE: GigabitEthernet0/0.50 Grp 50 state Standby -> Active
*Nov 30, 05:54:07.5454: %HSRP-6-STATECHANGE: GigabitEthernet0/0.40 Grp 40 state Standby -> Active
*Nov 30, 05:54:07.5454: %HSRP-6-STATECHANGE: GigabitEthernet0/0.99 Grp 99 state Standby -> Active
*Nov 30, 05:54:08.5454: %HSRP-6-STATECHANGE: GigabitEthernet0/0.20 Grp 20 state Standby -> Active
```
HQ-R2: `show standby brief` (HQ-R1 Active again, HQ-R2 Standby)
```text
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
```
PC-USER1: `ping 8.8.8.8`
```text
C:\>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

## Result
| Criterion | Result | Evidence |
|---|---|---|
| HQ-R2 takes over all six HSRP groups | PASS | During fault: Active on groups 10/20/30/40/50/99 |
| Outbound traffic is forwarded by HQ-R2 | PASS | HQ-R2 NAT table shows PC-USER1 sessions translated to `192.0.2.2` |
| Internet connectivity continues during fault | FINDING | 17 replies, then 12 timeouts with no recovery |
| HQ-R1 reclaims Active on restore (preempt) | PASS | All six groups Standby → Active 8–11 s after Gi0/0 came up; HQ-R2 back to Standby; ping 4/4 |

**Verdict:** Finding (simulator limitation). HSRP failover and failback work as designed, but end-to-end internet traffic does not recover while HQ-R1 is the failed gateway.

**Finding:** HQ-R2 receives and translates the traffic, so the outbound half works, but the replies never return. Each router has its own NAT address (`192.0.2.1` on HQ-R1, `192.0.2.2` on HQ-R2). HQ-R1 keeps advertising `192.0.2.0/24` to ISP-A even though its LAN side is down, and INET's best path to that prefix stays via ISP-A (`198.51.100.13`, AS path `64496 64500`, per the INET table above). Replies to `192.0.2.2` therefore arrive at HQ-R1, which holds no translation for them.

**Cause: Packet Tracer 9 limitation.** Because Packet Tracer 9 lacks BGP `route-map` conditional advertisement, BGP path-manipulation attributes (`local-preference`, `weight`, AS-path prepend), and iBGP, there is no automatic dynamic policy in the simulator to withdraw HQ-R1's advertisement or steer INET's inbound path when HQ-R1 `Gi0/0` fails. HSRP only moves the LAN gateway; it does not move the NAT return path.

Test 01 does not hit this because ISP-A is down there, so INET's only path back is through ISP-B to HQ-R2.
Also tried marking the HQ-R1/HQ-R2 transit link `ip nat inside` / `ip nat outside`: no change (not captured).

Lab figures only.
