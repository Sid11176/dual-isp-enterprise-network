# Topology

Source diagram: `docs/topology.drawio` (draw.io / diagrams.net), exported to `docs/images/topology.png`. The Mermaid version below renders on GitHub and doubles as a reference. NOC-SRV (VLAN 99, HQ-SW1 Fa0/5, added in Phase 4) is included in the diagram and in the Mermaid version below. The IPsec tunnel, the two branch access points and their test laptops were added in Phases 6 and 7.

```mermaid
flowchart TB
  WEB["Public web server<br/>203.0.113.18"]
  INET(("INET AS 64498<br/>Lo0 8.8.8.8"))
  ISPA["ISP-A AS 64496"]
  ISPB["ISP-B AS 64497"]
  UPB["ISP-B-UP AS 64499"]
  R1["HQ-R1 AS 64500<br/>Lo0 10.10.255.1"]
  R2["HQ-R2 AS 64500<br/>Lo0 10.10.255.2"]
  BR["BR-R1<br/>Lo0 10.10.255.3"]
  SW1["HQ-SW1 (STP root)"]
  SW2["HQ-SW2 (STP secondary)"]
  BSW["BR-SW"]
  NOC["NOC-SRV 10.10.1.55<br/>VLAN 99"]
  PCM["PC-MGMT 10.10.1.54<br/>VLAN 99"]
  AP1["AP-STAFF<br/>BR-STAFF-WLAN"]
  AP2["AP-GUEST<br/>BR-GUEST-WLAN"]
  LP1["Staff laptop"]
  LP2["Guest laptop"]

  INET ---|"Gi0/2 - .18"| WEB
  ISPA ---|"Gi0/1 - Gi0/0"| INET
  ISPB ---|"Gi0/2 - Gi0/0"| UPB
  UPB ---|"Gi0/1 - Gi0/1"| INET
  ISPA ---|"Gi0/0 - Gi0/1"| R1
  ISPB ---|"Gi0/0 - Gi0/1"| R2
  ISPB ---|"Gi0/1 - Gi0/1"| BR
  R1 ---|"Gi0/2 - Gi0/2 transit 10.10.255.64/30"| R2
  R1 ---|"Gi0/0 - Gi0/1 trunk"| SW1
  R2 ---|"Gi0/0 - Gi0/1 trunk"| SW2
  SW1 ===|"Fa0/23-24 LACP Po1"| SW2
  BR ---|"Gi0/0 - Gi0/1 trunk"| BSW
  SW1 ---|"Fa0/5 access 99"| NOC
  SW2 ---|"Fa0/4 access 99"| PCM
  BSW ---|"Fa0/3 access 110"| AP1
  BSW ---|"Fa0/4 access 140"| AP2
  AP1 -.-|"WPA2-PSK"| LP1
  AP2 -.-|"WPA2-PSK"| LP2
  R2 -.-|"IPsec tunnel over ISP-B"| BR
```

## Link table

| Link | Side A | Side B | Type |
|---|---|---|---|
| HQ-R1 to HQ-SW1 | HQ-R1 Gi0/0 | HQ-SW1 Gi0/1 | trunk (subinterfaces) |
| HQ-R2 to HQ-SW2 | HQ-R2 Gi0/0 | HQ-SW2 Gi0/1 | trunk (subinterfaces) |
| HQ-SW1 to HQ-SW2 | Fa0/23-24 | Fa0/23-24 | LACP Po1 trunk |
| HQ-R1 to HQ-R2 | Gi0/2 | Gi0/2 | routed transit, OSPF |
| HQ-R1 to ISP-A | HQ-R1 Gi0/1 | ISP-A Gi0/0 | eBGP |
| HQ-R2 to ISP-B | HQ-R2 Gi0/1 | ISP-B Gi0/0 | eBGP, IPsec peer |
| BR-R1 to ISP-B | BR-R1 Gi0/1 | ISP-B Gi0/1 | static default, IPsec peer |
| BR-R1 to BR-SW | BR-R1 Gi0/0 | BR-SW Gi0/1 | trunk (subinterfaces) |
| ISP-A to INET | ISP-A Gi0/1 | INET Gi0/0 | eBGP |
| ISP-B to ISP-B-UP | ISP-B Gi0/2 | ISP-B-UP Gi0/0 | eBGP |
| ISP-B-UP to INET | ISP-B-UP Gi0/1 | INET Gi0/1 | eBGP |
| INET to web server | INET Gi0/2 | server NIC | routed |
| HQ-SW1 to NOC-SRV | HQ-SW1 Fa0/5 | server NIC | access VLAN 99 |
| HQ-SW2 to PC-MGMT | HQ-SW2 Fa0/4 | PC NIC | access VLAN 99 |
| BR-SW to AP-STAFF | BR-SW Fa0/3 | AP-STAFF | access VLAN 110, SSID `BR-STAFF-WLAN` |
| BR-SW to AP-GUEST | BR-SW Fa0/4 | AP-GUEST | access VLAN 140, SSID `BR-GUEST-WLAN` |
| HQ-R2 to BR-R1 | HQ-R2 Gi0/1 | BR-R1 Gi0/1 | IPsec tunnel over ISP-B |

## Routing at a glance

- OSPF process 1, area 0: HQ-R1 and HQ-R2 only (HQ subnets, loopbacks, transit). Branch is not in OSPF.
- BGP: each HQ router runs eBGP only to its own ISP. Packet Tracer 9 does not support iBGP. Loopbacks are router IDs only.
- BGP is never redistributed into OSPF.
- IPsec: HQ-R2 and BR-R1 form the tunnel over ISP-B. Static routes carry `10.10.2.0/24` (HQ-R2 via ISP-B with a floating Null0 discard route at AD 250, HQ-R1 via HQ-R2) and `10.10.0.0/23` (BR-R1 via ISP-B); none is redistributed.
- Inbound: INET prefers ISP-A for 192.0.2.0/24 because the ISP-B path (through ISP-B-UP, AS 64499) is one AS hop longer.
- Outbound: HQ-R1 is the HSRP active router and uses ISP-A. If ISP-A is lost, a floating static default (AD 250) on HQ-R1 sends traffic across the transit link to HQ-R2 and out ISP-B.
- Packet Tracer has no route-map, weight, local-pref, update-source, default-originate or iBGP, so none of them are used.
