# Test 06 — Branch VPN Tunnel Loss and Recovery

| | |
|---|---|
| **Fault** | `shutdown` on BR-R1 Gi0/1 (uplink to ISP-B), then `no shutdown` |
| **Probe** | PC-MGMT (HQ) → PC-BR-GUEST `10.10.2.135`, 4 pings per stage; `show crypto` on both peers |
| **Expected** | Traffic is encrypted at baseline; the tunnel drops when the uplink fails; the tunnel re-forms and traffic resumes after the uplink is restored |
| **Lost replies** | Fault: **4 of 4** · Recovery: **0 of 4**, after both peers were reloaded |
| **Verdict** | **Partial.** The tunnel did not re-form on its own after `no shutdown`; reloading HQ-R2 and BR-R1 restored it |

## Baseline
Traffic crosses the tunnel and both peers hold an active SA. Counters are shown on both peers (excerpt).
```text
C:\>ping 10.10.2.135

Reply from 10.10.2.135: bytes=32 time<1ms TTL=126
Reply from 10.10.2.135: bytes=32 time<1ms TTL=126
Reply from 10.10.2.135: bytes=32 time=10ms TTL=126
Reply from 10.10.2.135: bytes=32 time<1ms TTL=126

Ping statistics for 10.10.2.135:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

BR-R1#show crypto isakmp sa
dst             src             state          conn-id slot status
198.51.100.6    198.51.100.10   QM_IDLE           1000    0 ACTIVE

BR-R1#show crypto ipsec sa
   local  ident (addr/mask/prot/port): (10.10.2.0/255.255.255.0/0/0)
   remote  ident (addr/mask/prot/port): (10.10.0.0/255.255.254.0/0/0)
   #pkts encaps: 142, #pkts encrypt: 142, #pkts digest: 0
   #pkts decaps: 141, #pkts decrypt: 141, #pkts verify: 0

HQ-R2#show crypto ipsec sa
   local  ident (addr/mask/prot/port): (10.10.0.0/255.255.254.0/0/0)
   remote  ident (addr/mask/prot/port): (10.10.2.0/255.255.255.0/0/0)
   #pkts encaps: 143, #pkts encrypt: 143, #pkts digest: 0
   #pkts decaps: 144, #pkts decrypt: 144, #pkts verify: 0
```

## Fault
```text
BR-R1(config)#interface G0/1
BR-R1(config-if)#shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
```
```text
C:\>ping 10.10.2.135

Request timed out.   (x4)

Ping statistics for 10.10.2.135:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

HQ-R2#show crypto isakmp sa
dst             src             state          conn-id slot status

BR-R1#show crypto isakmp sa
dst             src             state          conn-id slot status
```
Both ISAKMP tables are empty.

## Recovery
```text
BR-R1(config)#interface g0/1
BR-R1(config-if)#no shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
```
After `no shutdown` no ISAKMP SA formed. Packet Tracer has no `clear crypto isakmp` or `clear crypto sa`, so HQ-R2 and BR-R1 were reloaded with the configuration unchanged. The outputs below were captured after the reload.
```text
C:\>ping 10.10.2.135

Reply from 10.10.2.135: bytes=32 time=11ms TTL=126
Reply from 10.10.2.135: bytes=32 time=5ms TTL=126
Reply from 10.10.2.135: bytes=32 time<1ms TTL=126
Reply from 10.10.2.135: bytes=32 time<1ms TTL=126

Ping statistics for 10.10.2.135:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

BR-R1#show crypto isakmp sa
dst             src             state          conn-id slot status
198.51.100.6    198.51.100.10   QM_IDLE           1026    0 ACTIVE

HQ-R2#show crypto isakmp sa
dst             src             state          conn-id slot status
198.51.100.10   198.51.100.6    QM_IDLE           1027    0 ACTIVE
```

## Result
| Stage | Lost replies | Evidence |
|---|---|---|
| Baseline | 0 of 4 | Replies, TTL 126; `QM_IDLE ACTIVE`; encaps and decaps non-zero on both peers |
| Fault | 4 of 4 | Timeouts; ISAKMP table empty on both peers |
| Recovery | 0 of 4 | After reload of both peers: `QM_IDLE ACTIVE` with new connection IDs |

| Expected | Observed |
|---|---|
| Traffic is encrypted at baseline | Met. Encaps and decaps are non-zero on both peers |
| SA is removed when the uplink fails | Met. Both ISAKMP tables are empty |
| Tunnel re-forms when the uplink returns | **Not met.** No SA formed after `no shutdown`; both peers had to be reloaded |
| Traffic resumes | Met after the reload, 0 of 4 lost |

## Findings
- **The tunnel did not recover on its own.** Restoring the interface brought the link up, but neither peer negotiated a new SA until both were reloaded. The reload used the same configuration, so the crypto configuration is not the cause.
- **Classified as a Packet Tracer limitation, not a design fault.** On Cisco IOS the next interesting packet starts a new negotiation once the peer is reachable again, and a stale SA is cleared with `clear crypto isakmp` and `clear crypto sa` or detected with dead peer detection (`crypto isakmp keepalive`). Packet Tracer provides no `clear crypto` command, so there was no way to reset the state without a reload. The two ISAKMP tables were empty after the fault, so a stale SA is not visible in the output; the simulator's internal cause was not isolated. Dead peer detection was not tested.

## Limitations
- Single run, 4-ping bursts per stage; recovery time was not measured because the recovery required a reload.
- The outputs in the Recovery section were captured after the reload. `show crypto ipsec sa` after the reload read 0 encaps and 0 decaps on both peers although the ping had succeeded; those readings are not used as evidence.
- The fault is a shutdown of the branch uplink, not a failure on the ISP side; the ISP-B side is covered by Test 07.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
