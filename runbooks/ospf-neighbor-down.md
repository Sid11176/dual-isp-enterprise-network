# Runbook: OSPF Neighbor Down or Unstable

| Field | Detail |
|---|---|
| **Scope** | OSPF adjacency between HQ-R1 and HQ-R2 over the transit link |
| **Trigger** | No neighbor in `show ip ospf neighbor`; neighbor stuck below `FULL`; `%OSPF-5-ADJCHG` messages; peer loopback missing from the routing table |
| **Environment** | Cisco Packet Tracer 9.0.1.0858 |
| **Related runbook** | `interface-flapping.md` |

## 1. Reference values

| Item | HQ-R1 | HQ-R2 |
|---|---|---|
| OSPF process / area | 1 / 0 | 1 / 0 |
| Transit interface | Gi0/2 `10.10.255.65/30` | Gi0/2 `10.10.255.66/30` |
| Network type | point-to-point | point-to-point |
| Loopback0 (router ID source) | `10.10.255.1/32` | `10.10.255.2/32` |
| Passive interfaces | `passive-interface default`; Gi0/2 is `no passive-interface` | same |

Expected state: neighbor `FULL`, and each router learns the peer's loopback with `show ip route ospf`. Branch router BR-R1 is not an OSPF neighbor.

## 2. Triage

**Step 1: Check adjacency state**

```text
show ip ospf neighbor
```

| State | Meaning | Next |
|---|---|---|
| `FULL` | Adjacency healthy | If routes are missing, go to Step 5 |
| No entry | No hellos are being exchanged | Steps 2–4 |
| `INIT` | Hellos received from the peer, but the peer is not seeing ours | Check passive state, ACLs and the peer's configuration (Steps 3–4) |
| `EXSTART` / `EXCHANGE` | Hellos accepted; database exchange failing | Check MTU and duplicate router IDs (Step 4) |
| Repeated up/down | Instability | Step 6 |

**Step 2: Check the link**

```text
show ip interface brief
ping <peer-transit-ip>
```

Gi0/2 must be `up/up` with an address in `10.10.255.64/30`. A failed ping to the peer indicates a Layer 1/2 or addressing fault; follow `interface-flapping.md`.

**Step 3: Check OSPF on the interface**

```text
show ip ospf interface g0/2
show ip protocols
```

- Area is 0, network type is `POINT_TO_POINT`, and the interface is not passive.
- Hello and dead timers are identical on both routers.
- The process lists Gi0/2 under the networks or interfaces it participates in.

**Step 4: Check the parameters that must match**

```text
show running-config | section router ospf
show running-config interface g0/2
```

| Mismatch | Effect |
|---|---|
| Interface passive | No hellos sent; no adjacency |
| Area ID | Adjacency will not form |
| Subnet or mask | Adjacency will not form |
| Hello or dead timers | Adjacency will not form |
| Network type (point-to-point required on both) | Adjacency fails or behaves inconsistently |
| Duplicate router ID | Adjacency stalls at `EXSTART` / `EXCHANGE` |
| MTU | Adjacency stalls at `EXSTART` / `EXCHANGE` |
| ACL or filter blocking OSPF (protocol 89, `224.0.0.5`) | Hellos not received |

**Step 5: Adjacency `FULL` but routes missing**

```text
show ip route ospf
show ip ospf database
```

- Confirm each router learns the peer loopback (`10.10.255.1/32` or `10.10.255.2/32`).
- Confirm the missing network has `ip ospf 1 area 0` on its interface.

**Step 6: Unstable adjacency**

```text
show logging | include OSPF|UPDOWN
show ip ospf neighbor        (watch the Up Time reset)
```

- `UPDOWN` messages before each `ADJCHG` indicate a link fault; follow `interface-flapping.md`.
- `ADJCHG` with a dead-timer expiry and no `UPDOWN` indicates hello loss: check the peer, ACLs and device load.

## 3. Remediation

| Finding | Action |
|---|---|
| Gi0/2 passive | `router ospf 1` then `no passive-interface g0/2` |
| Interface not in OSPF | `ip ospf 1 area 0` on the interface |
| Network type mismatch | `ip ospf network point-to-point` on Gi0/2 of both routers |
| Timer, area or mask mismatch | Align with Section 1 on the router that deviates |
| Duplicate router ID | Correct the Loopback0 address or set a unique `router-id`, then `clear ip ospf process` |
| Configuration matches the plan and the link is healthy, adjacency still down | Save the configuration, power-cycle one router (Packet Tracer state issue), then re-check `show ip ospf neighbor` |

## 4. Escalation

Escalate to Tier 2 when both routers match Section 1, the link is stable, and the adjacency still fails or flaps. Include:

- `show ip ospf neighbor`, `show ip ospf interface g0/2` and `show running-config | section router ospf` from both routers
- `show logging | include OSPF|UPDOWN` covering the failure period
- Result of the peer ping

## 5. Verification and closure

- `show ip ospf neighbor` shows `FULL` on both routers and the Up Time keeps increasing.
- `show ip route ospf` lists the peer loopback.
- Save the configuration after verification and record the cause and fix in the incident ticket.
