# Verification: Site-to-Site IPsec VPN (Phase 6)

**Lab:** Dual-ISP Enterprise Network Lab
**Phase:** 6 (IPsec VPN, HQ-R2 to BR-R1)
**Platform:** Cisco Packet Tracer 9.0.1.0858, Cisco 2911 routers
**Policy reference:** `docs/acl-policy.md`

The tunnel is proven with the ISAKMP state, the IPsec counters before and after traffic, and end-to-end reachability from both sites. Settings that are mirrored on the two peers are shown once; the exported configurations in `configs/ipsec-conf-changes/` hold the rest.

## Gate results

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | `show crypto isakmp sa` | `QM_IDLE` and `ACTIVE` on both peers | PASS |
| 2 | `show crypto ipsec sa` | Encaps and decaps non-zero and rising with traffic | PASS (BR-R1 encaps 65 to 71, decaps 62 to 68) |
| 3 | Branch-to-HQ connectivity | A branch host pings the intranet server `10.10.1.37` | PASS (PC-BR-MGMT) |

PC-BR-MGMT is a temporary test host added for Phase 6 (BR-SW Fa0/3, VLAN 199); the final topology has no host in the branch MGMT VLAN. It is needed because the branch ACLs deny ping to HQ servers from staff and guest by design. Gate 3 originally named any branch PC. The branch ACLs added after the first capture (`BR-STAFF-IN`, `BR-GUEST-IN`) now limit `10.10.1.37` to PC-BR-MGMT for ping and to web access for staff, so the matrix in section 4 shows the final behavior.

## 1. Design

| Parameter | Value |
|---|---|
| Peers | HQ-R2 `198.51.100.6` and BR-R1 `198.51.100.10`, over ISP-B |
| Protected networks | HQ `10.10.0.0/23` and branch `10.10.2.0/24` |
| Phase 1 (ISAKMP) | Policy 10: AES, pre-shared key, DH group 2 |
| Phase 2 (IPsec) | Transform set `VPN-TS`: `esp-aes esp-sha-hmac`, tunnel mode |
| Crypto map | `VPN-MAP 10`, applied to Gi0/1 on both peers |
| Interesting traffic | ACL `110`, mirrored on both peers |
| NAT exemption | `deny` for the VPN networks at the top of `HQ-IPSEC-NAT` and `BR-IPSEC-NAT` |
| Branch route to HQ | `10.10.0.0/23` via `198.51.100.9` (ISP-B) |
| HQ route to branch | HQ-R2: `10.10.2.0/24` via `198.51.100.5`, plus a floating `Null0` route (AD 250) that discards branch traffic while the ISP-B link is down. HQ-R1: static `10.10.2.0/24` via HQ-R2 `10.10.255.66`. Neither route is redistributed into OSPF |

## 2. Configuration

Prerequisite on both peers:

```text
license boot module c2900 technology-package securityk9
```

The crypto ACLs are exact mirrors, and the NAT exemption sits above the translation line:

```text
HQ-R2
access-list 110 permit ip 10.10.0.0 0.0.1.255 10.10.2.0 0.0.0.255
ip access-list extended HQ-IPSEC-NAT
 deny ip 10.10.0.0 0.0.1.255 10.10.2.0 0.0.0.255
 permit ip 10.10.0.0 0.0.1.255 any

BR-R1
access-list 110 permit ip 10.10.2.0 0.0.0.255 10.10.0.0 0.0.1.255
ip access-list extended BR-IPSEC-NAT
 deny ip 10.10.2.0 0.0.0.255 10.10.0.0 0.0.1.255
 permit ip 10.10.2.0 0.0.0.255 any
```

## 3. Tunnel state

### ISAKMP

```text
HQ-R2#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id slot status
198.51.100.10   198.51.100.6    QM_IDLE           1061    0 ACTIVE

BR-R1#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id slot status
198.51.100.6    198.51.100.10   QM_IDLE           1003    0 ACTIVE
```

### IPsec counters

`show crypto ipsec sa` on BR-R1, before and after a ping from PC-BR-MGMT to `10.10.1.37` (excerpt):

```text
BR-R1#show crypto ipsec sa          (before)
   local  ident (addr/mask/prot/port): (10.10.2.0/255.255.255.0/0/0)
   remote  ident (addr/mask/prot/port): (10.10.0.0/255.255.254.0/0/0)
   current_peer 198.51.100.6 port 500
   #pkts encaps: 65, #pkts encrypt: 65, #pkts digest: 0
   #pkts decaps: 62, #pkts decrypt: 62, #pkts verify: 0
   #send errors 1, #recv errors 0
     inbound esp sas:   spi: 0x8C7809D0   transform: esp-aes esp-sha-hmac   Status: ACTIVE
     outbound esp sas:  spi: 0x4C4AB9F3   transform: esp-aes esp-sha-hmac   Status: ACTIVE

BR-R1#show crypto ipsec sa          (after)
   #pkts encaps: 71, #pkts encrypt: 71, #pkts digest: 0
   #pkts decaps: 68, #pkts decrypt: 68, #pkts verify: 0
   #send errors 1, #recv errors 0
```

Both counters rose by 6. The identities are the original private networks, so the exempted traffic was not translated before encryption.

## 4. Reachability

| Source | Test | Expected | Result |
|---|---|---|---|
| PC-BR-MGMT (temporary) | `ping 10.10.1.37` | Replies | PASS |
| PC-BR-MGMT (temporary) | `http://intranet.local` | Page loads | PASS |
| PC-BR-STAFF | `ping 10.10.1.37` | Blocked by `BR-STAFF-IN` (unreachable from `10.10.2.1`) | PASS |
| PC-BR-GUEST | `http://intranet.local` | Fails | PASS |
| PC-BR-STAFF | `ping 8.8.8.8` | Replies | PASS |
| PC-MGMT (HQ) | `ping 10.10.2.195` (PC-BR-MGMT, temporary) | Replies | PASS |

```text
PC-BR-MGMT
C:\>ping 10.10.1.37

Reply from 10.10.1.37: bytes=32 time<1ms TTL=125   (x4)

Ping statistics for 10.10.1.37:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

![PC-BR-MGMT opening intranet.local](../docs/images/ipsec-pc-br-mgmt-intra.png)

```text
PC-BR-STAFF
C:\>ping 10.10.1.37

Reply from 10.10.2.1: Destination host unreachable.   (x4)

Ping statistics for 10.10.1.37:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>ping 8.8.8.8

Reply from 8.8.8.8: bytes=32 time<1ms TTL=252   (x4)

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

![PC-BR-GUEST failing to open intranet.local](../docs/images/ipsec-pc-guest-intra.png)

```text
PC-MGMT (HQ)
C:\>ping 10.10.2.195

Reply from 10.10.2.195: bytes=32 time<1ms TTL=126
Reply from 10.10.2.195: bytes=32 time=10ms TTL=126   (x3, 10 to 11 ms)

Ping statistics for 10.10.2.195:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

TTL 125 on the PC-BR-MGMT replies is three router hops from the server: the reply leaves VLAN 50 through HQ-R1 (HSRP Active), crosses to HQ-R2 on the static route, and enters the tunnel to BR-R1.

## 5. Scope and limitations

- **One peer, one path.** HQ-R2 is the only tunnel endpoint and the branch has a single ISP-B link, so the tunnel has no redundancy (Test 07).
- **Branch device management is not evidenced through the tunnel** (reasons in `verification/syslog-ntp-tftp.md`, section 5). By default BR-R1 sources its own syslog and NTP traffic from the egress interface (Gi0/1, `198.51.100.10`), which crypto ACL 110 does not match. BR-SW sources from `10.10.2.194`, which it does match. Neither was re-tested after the tunnel came up.
- **Recovery after an uplink failure needed a reload in Packet Tracer** (Test 06).

## 6. Conclusion

- **Configured:** ISAKMP and IPsec on HQ-R2 and BR-R1 with mirrored crypto ACL 110, NAT exemption, and static routes in both directions.
- **Verified:** `QM_IDLE ACTIVE` on both peers, IPsec counters rising in both directions, branch-to-HQ reachability that follows the ACL policy, and HQ-to-branch reachability from the MGMT VLAN.
- **Not verified:** branch syslog and NTP to NOC-SRV through the tunnel.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
