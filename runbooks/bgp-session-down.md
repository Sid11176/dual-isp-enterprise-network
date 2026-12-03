# Runbook: BGP Session Down

| Field | Detail |
|---|---|
| **Scope** | eBGP sessions from HQ-R1 and HQ-R2 to ISP-A and ISP-B |
| **Trigger** | Neighbor not `Established`; `%BGP-5-ADJCHANGE ... Down`; expected ISP prefixes missing; traffic on the floating-static path |
| **Environment** | Cisco Packet Tracer 9.0.1.0858 (eBGP only; no iBGP, route-maps or `update-source`) |
| **Related incident** | [INC-003](../incidents/INC-003.md): wrong `remote-as` |

## 1. Reference values

| Router | Local AS / Router ID | Neighbor | Remote AS | Expected best path to `8.8.8.8` | Fallback |
|---|---|---|---|---|---|
| HQ-R1 | 64500 / `10.10.255.1` | `198.51.100.1` (ISP-A) | 64496 | via `198.51.100.1`, path `64496 64498` | `0.0.0.0/0` via `10.10.255.66`, AD 250 |
| HQ-R2 | 64500 / `10.10.255.2` | `198.51.100.5` (ISP-B) | 64497 | via `198.51.100.5`, path `64497 64499 64498` | `0.0.0.0/0` via `10.10.255.65`, AD 250 |

HQ advertises `192.0.2.0/24` (originated from a Null0 static route).

## 2. Triage

**Step 1: Establish session state**

```text
show ip bgp summary
```

| State / PfxRcd | Meaning | Next |
|---|---|---|
| Number (e.g. `4`) | Established | If the count is 0 or lower than expected, go to Step 5 |
| `Active` | Connection attempts are not completing | Steps 2–4 |
| `Idle` | Router is not attempting or is in back-off | Steps 2–4; also check for `neighbor ... shutdown` |
| Neighbor missing | Not configured | Step 3 |

**Step 2: Check the link and reachability**

```text
show ip interface brief
ping <neighbor-ip>
```

- The ISP-facing interface (Gi0/1) must be `up/up` with the expected address.
- A failing ping to the directly connected peer indicates a Layer 1/2 or ISP-side problem; go to Section 4 (escalation) after confirming the interface and cabling.

**Step 3: Compare the configuration with the plan**

```text
show running-config | section router bgp
```

Check the neighbor IP, `remote-as`, local AS (64500) and the `network` statement against Section 1.

**Step 4: Read the logs**

```text
show logging | include BGP
```

| Message | Cause |
|---|---|
| `NOTIFICATION ... 2/2 (peer in wrong AS)` | Configured `remote-as` does not match the peer's AS |
| `NOTIFICATION ... 4/0` (hold time expired) | Keepalives lost: link instability or peer failure |
| `NOTIFICATION ... 6/x` (cease) | Peer closed the session administratively |
| `ADJCHANGE ... Down Interface flap` | Link went down; see `interface-flapping.md` |

**Step 5: Session up but routes missing**

```text
show ip bgp
```

- Compare the received prefixes and AS paths in the full table with Section 1. Packet Tracer has no `show ip bgp <prefix>` form, and its `show ip bgp summary` can under-report network entries, so use the full table as evidence.
- Missing prefixes with a healthy session point to the ISP side; escalate with the evidence below.

**Step 6: Assess service impact**

```text
show ip route 0.0.0.0
tracert 8.8.8.8        (from a client)
```

- `S* 0.0.0.0/0 [250/0]` in use: traffic is on the HQ-R1 to HQ-R2 failover path.
- If Internet access fails while on the fallback path, check NAT on the router that is forwarding (`show ip nat statistics`; see INC-004).

## 3. Remediation

| Finding | Action |
|---|---|
| Wrong `remote-as` or neighbor IP | `no neighbor <ip> remote-as <wrong>`, then `neighbor <ip> remote-as <correct>` |
| Missing `network 192.0.2.0` or Null0 route | Restore both per the reference configuration |
| Interface down | Resolve the link fault; follow `interface-flapping.md` |
| Configuration matches the plan and the link is healthy, session still down | Save the configuration, power-cycle the router (Packet Tracer state issue), then re-check `show ip bgp summary` |

Do not add route-maps, `update-source`, `default-originate`, `weight` or iBGP neighbors; they are outside the supported design.

## 4. Escalation

Escalate to the ISP NOC or Tier 2 when the local configuration matches Section 1, the interface is `up/up`, and the session is still not `Established` or the expected prefixes are missing. Include:

- Output of `show ip bgp summary`, `show running-config | section router bgp` and `show logging | include BGP`
- Ping result to the neighbor and the interface status
- Time the session dropped, from the syslog, and the current traffic path

## 5. Verification and closure

- `show ip bgp summary` shows `Established` with the expected prefix count.
- `show ip bgp` shows the best path (`>`) and AS path for `8.8.8.8/32` as in Section 1.
- `tracert 8.8.8.8` from a client exits through the primary ISP path.
- Save the configuration only after these checks pass, and record the cause and fix in the incident ticket.
