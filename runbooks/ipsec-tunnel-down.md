# Runbook: IPsec Tunnel Down (Branch VPN)

| Field | Detail |
|---|---|
| **Scope** | Site-to-site IPsec tunnel between HQ-R2 and BR-R1 over ISP-B |
| **Trigger** | Branch cannot reach `10.10.0.0/23` while branch Internet works; `show crypto isakmp sa` empty or not `QM_IDLE`; IPsec counters not rising |
| **Environment** | Cisco Packet Tracer 9.0.1.0858 (no `clear crypto`; recovery can need a reload) |
| **Related** | [INC-008](../incidents/INC-008.md): crypto ACL mismatch · [Test 06](../failover-tests/06-branch-vpn.md) · [Test 07](../failover-tests/07-isp-b-failure.md) · [`verification/ipsec-vpn.md`](../verification/ipsec-vpn.md) |

## 1. Reference values

| Item | HQ-R2 | BR-R1 |
|---|---|---|
| Tunnel endpoint | `198.51.100.6` (Gi0/1) | `198.51.100.10` (Gi0/1) |
| Peer | `198.51.100.10` | `198.51.100.6` |
| Crypto ACL 110 | `permit ip 10.10.0.0 0.0.1.255 10.10.2.0 0.0.0.255` | `permit ip 10.10.2.0 0.0.0.255 10.10.0.0 0.0.1.255` |
| Policy | ISAKMP 10: AES, pre-shared key, group 2 | same |
| Transform set / map | `VPN-TS` (`esp-aes esp-sha-hmac`) / `VPN-MAP 10` | same |
| Route to the other site | `10.10.2.0/24` via `198.51.100.5`; Null0 at AD 250 | `10.10.0.0/23` via `198.51.100.9` |

The two ACL 110 entries must be exact mirrors, and the NAT ACLs must deny the VPN networks before the permit.

## 2. Triage

**Step 1: Confirm the scope.** From a branch host, ping `10.10.1.37` and `8.8.8.8`. Internet working with HQ failing points at the tunnel; both failing points at the branch uplink (Step 2).

**Step 2: Check the underlay.**

```text
show ip interface brief
ping 198.51.100.9
```

Gi0/1 must be `up/up` on both peers. If HQ-R2's ISP-B link is down, the tunnel is expected to be down (Test 07); restore the link first and see `interface-flapping.md`.

**Step 3: Read the tunnel state.**

```text
show crypto isakmp sa
show crypto ipsec sa
```

| Observation | Meaning | Next |
|---|---|---|
| ISAKMP table empty | Phase 1 never formed or was removed | Steps 4 and 5 |
| `QM_IDLE ACTIVE`, counters at 0, no ESP SAs | Phase 1 up, phase 2 not built | Step 4 |
| `QM_IDLE ACTIVE`, encaps rising, decaps not | Return path or peer-side problem | Step 6 |
| `QM_IDLE ACTIVE`, both rising | Tunnel is healthy; check ACLs and routes at the endpoint | Step 6 |

**Step 4: Compare crypto ACL 110 on both peers.**

```text
show access-lists 110
```

Check that the permit lines mirror each other against Section 1. A non-mirror leaves no ESP SAs and zero counters (INC-008).

**Step 5: Compare the policy and the key.**

```text
show running-config | section crypto
```

Check the peer address, the policy parameters, the transform set and the crypto map against Section 1. The pre-shared key must be identical on both peers.

**Step 6: Check routes and NAT exemption.**

```text
show ip route 10.10.2.0
show ip route 10.10.0.0
show running-config | section ip access-list extended
```

Confirm the routes in Section 1 and that the `deny` line sits above the `permit` in `HQ-IPSEC-NAT` and `BR-IPSEC-NAT`.

## 3. Resolution

| Cause | Action |
|---|---|
| ACL 110 not mirrored | Restore the Section 1 entry on the faulty peer, then renegotiate |
| Policy, key or transform mismatch | Correct to the reference values on the faulty peer, then renegotiate |
| Crypto map missing on Gi0/1 | Reapply `crypto map VPN-MAP` to the interface |
| Missing route or NAT exemption | Restore the line from the reference configuration |
| Uplink restored but no SA | Renegotiate (below) |

**Renegotiate.** On Cisco IOS use `clear crypto isakmp` and `clear crypto sa`. Packet Tracer has neither: save the configuration and reload both peers (INC-008, Test 06).

## 4. Verification

```text
show crypto isakmp sa
show crypto ipsec sa
```

- Both peers show `QM_IDLE ACTIVE`.
- A branch-to-HQ ping that policy allows succeeds, and the encaps and decaps counters rise on BR-R1.

## 5. Escalation evidence

Attach the output of `show crypto isakmp sa`, `show crypto ipsec sa` and `show access-lists 110` from both peers, the underlay ping result, and the time the tunnel was last known good.
