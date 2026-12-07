# Incident Reports

Eight incidents, each injected on the lab, diagnosed from captured output, resolved, and written up in one format.

| ID | Phase | Severity | Fault and root cause | Domain |
|---|---|---|---|---|
| [INC-001](INC-001.md) | 1–2 | Sev 2 | VLAN 30 missing from the HQ-SW1 Gi0/1 trunk allowed list | Layer 2 |
| [INC-002](INC-002.md) | 2 | Sev 3 | HQ-R1 group 10 at priority 90 without preempt; HQ-R2 stayed Active | HSRP |
| [INC-003](INC-003.md) | 3 | Sev 3 | `remote-as 64494` instead of `64496`; ISP-A session never established | eBGP |
| [INC-004](INC-004.md) | 3 | Sev 1 (conditional) | `ip nat inside` missing on HQ-R2 Gi0/2; traffic blackholed during an ISP-A failure | NAT |
| [INC-005](INC-005.md) | 3 | Sev 2 | `ip helper-address` missing on the HSRP Active VLAN 10 gateway; no DHCP leases | DHCP |
| [INC-006](INC-006.md) | 4 | Sev 3 | VTY `access-class` rebound to a branch-only ACL; SSH lockout | Management plane |
| [INC-007](INC-007.md) | 4 | Sev 3 | Switch connected to a PortFast port; BPDU Guard err-disabled it | Layer 2 security |
| [INC-008](INC-008.md) | 6 | Sev 2 | BR-R1 crypto ACL 110 narrowed to `10.10.2.0/24` to `10.10.1.32/28`, not a mirror of HQ-R2; no ISAKMP or IPsec SA formed | IPsec VPN |

Severity scale (lab-defined): **Sev 1** = site or Internet outage; **Sev 2** = major service loss for a VLAN or function; **Sev 3** = minor, or redundancy reduced with service intact.

## Report format

Every report has ten sections: Summary, Severity, Impact, Timeline, Detection, Diagnosis, Root Cause, Resolution, Verification, Prevention. Commands and output are copied from the lab, not paraphrased.

## Related runbooks

- BGP session failures (INC-003): [`runbooks/bgp-session-down.md`](../runbooks/bgp-session-down.md)
- Err-disabled and flapping ports (INC-007): [`runbooks/interface-flapping.md`](../runbooks/interface-flapping.md)
- OSPF adjacency problems: [`runbooks/ospf-neighbor-down.md`](../runbooks/ospf-neighbor-down.md)
- IPsec tunnel failures (INC-008): [`runbooks/ipsec-tunnel-down.md`](../runbooks/ipsec-tunnel-down.md)
