# Runbook: Interface Flapping and Err-Disabled Ports

| Field | Detail |
|---|---|
| **Scope** | HQ and branch switch ports, EtherChannel members, and router interfaces (ISP links, transit link) |
| **Trigger** | Repeated `%LINK-3-UPDOWN` / `%LINEPROTO-5-UPDOWN` messages; a port shown as `err-disabled`; a device behind a port offline |
| **Environment** | Cisco Packet Tracer 9.0.1.0858 |
| **Related incident** | [INC-007](../incidents/INC-007.md): BPDU Guard err-disable |

## 1. Reference values

| Port type | Expected configuration |
|---|---|
| Client access ports | Access VLAN, PortFast, BPDU Guard, port security (sticky, maximum 1, violation `shutdown`; AP ports Fa0/3 and Fa0/4 on BR-SW allow 6) |
| Unused ports | VLAN 999, administratively shut down (`disabled` in `show interfaces status`) |
| Po1 members (Fa0/23, Fa0/24) | Trunk, native VLAN 998, `switchport nonegotiate`, LACP `active`; `show etherchannel summary` shows `SU` with members `(P)` |
| Router uplinks | Gi0/1 to the ISP, Gi0/2 transit between HQ-R1 and HQ-R2 |

## 2. Triage

**Step 1: Identify the port and state**

```text
show interfaces status
show logging | include UPDOWN|CHANGED|ERR_DISABLE|SPANTREE|PM-4|PSECURE
```

| Status | Meaning | Next |
|---|---|---|
| `err-disabled` | A protection feature shut the port | Step 2 |
| `notconnect` | No link detected | Step 3 |
| `disabled` | Administratively shut down | Confirm against the change record and the unused-port plan |
| `connected` but state changes in the log | Intermittent link | Step 3 |

**Step 2: Read the err-disable cause from the log**

| Log message | Cause |
|---|---|
| `bpduguard error detected` (`SPANTREE-2-BLOCK_BPDUGUARD`) | BPDU received on a PortFast edge port: a switch or bridge is connected |
| `psecure-violation` (`PM-4-ERR_DISABLE` with port security) | More MAC addresses than allowed, or an unknown MAC on a sticky port |
| `link-flap` | Port exceeded the link-flap threshold; go to Step 3 |

**Step 3: Inspect the link**

```text
show interfaces <int>
```

- Check the `input errors`, `CRC`, `collisions` and `interface resets` counters. Run `clear counters` and re-check to see which are still increasing.
- Compare speed and duplex with the peer; both sides should be `auto` or both fixed to the same values.
- Check the cabling and whether the remote device reloaded.

**Step 4: EtherChannel members**

```text
show etherchannel summary
show interfaces trunk
```

- Po1 must show `SU` with both members `(P)`. A member shown as `(I)` or `(D)` is not bundled; check that the LACP mode and the trunk configuration match on both members and both switches.

**Step 5: Check for knock-on effects**

```text
show logging | include ADJCHG|BGP|HSRP
```

- OSPF or BGP changes: follow `ospf-neighbor-down.md` or `bgp-session-down.md`.
- HSRP state changes: confirm with `show standby brief` on both routers.

## 3. Remediation

| Cause | Action |
|---|---|
| BPDU Guard | Remove the BPDU source from the port first. Then `shutdown` and `no shutdown`. Bouncing the port with the device still connected re-triggers the guard. |
| Port-security violation | Identify the MAC with `show port-security interface <int>` and `show port-security address`. Remove the unauthorized device or replace the sticky entry as approved, then `shutdown` and `no shutdown`. |
| Cable or connector fault | Replace or reseat the cable. |
| Speed or duplex mismatch | Set both ends to the same values (preferably `auto`). |
| Unauthorized administrative shutdown | Compare with the change record, then `no shutdown` if approved. |
| Configuration correct and cause not found, port still unstable | Save the configuration, power-cycle the device (Packet Tracer state issue), and re-check. |

Do not enable automatic err-disable recovery for `bpduguard` on host ports.

## 4. Escalation

Escalate to Tier 2, or to the ISP NOC for Gi0/1 provider links, when the port still flaps after cabling, speed and duplex, and configuration checks; or when the flapping port is an inter-switch trunk, a Po1 member or a router uplink. Include:

- `show interfaces status` and `show interfaces <int>` output
- `show logging` covering the period of instability
- Actions already taken and their times

## 5. Verification and closure

- The port shows `connected` in the expected VLAN or as a trunk.
- No new state-change messages appear in `show logging` over an observation period (5 minutes suggested), and the `interface resets` counter stays constant.
- The device behind the port passes a reachability test to a destination permitted by policy.
- For err-disable events, confirm that port security and BPDU Guard are still present on the port with `show running-config interface <int>`.
- Save the configuration only after these checks pass, and record the cause and fix in the incident ticket.
