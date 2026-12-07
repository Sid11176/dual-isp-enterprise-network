# Verification: Branch Wireless (Phase 7)

**Lab:** Dual-ISP Enterprise Network Lab
**Phase:** 7 (branch WLAN, AP-STAFF and AP-GUEST on BR-SW)
**Platform:** Cisco Packet Tracer 9.0.1.0858, AccessPoint-PT and Laptop-PT
**Policy reference:** `docs/acl-policy.md`

## Gate results

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | SSID broadcasting | Both access points broadcast their SSIDs | PASS |
| 2 | Wireless association | Each laptop connects to its SSID | PASS |
| 3 | DHCP assignment | Each laptop receives an address from its VLAN | PASS |
| 4 | Network reachability | Each laptop pings a wired PC | PASS |

## 1. Design

| SSID | Access point | BR-SW port | VLAN | Subnet | Gateway | Security | Test client |
|---|---|---|---|---|---|---|---|
| `BR-STAFF-WLAN` | AP-STAFF | Fa0/3 | 110 | `10.10.2.0/25` | `10.10.2.1` | WPA2-PSK | Staff laptop |
| `BR-GUEST-WLAN` | AP-GUEST | Fa0/4 | 140 | `10.10.2.128/26` | `10.10.2.129` | WPA2-PSK | Guest laptop |

- Each access point is an access port, so the SSID maps to one VLAN and clients use the existing BR-R1 DHCP pool and `BR-STAFF-IN` or `BR-GUEST-IN` for that VLAN. Fa0/3 and Fa0/4 keep PortFast and BPDU Guard, and use sticky port security with a limit of 6 MAC addresses.
- Passphrases are not published. Access point settings are GUI-only in Packet Tracer and are held in the `.pkt` file, not in `configs/`.

## 2. Switch ports

```text
BR-SW#show vlan brief          (excerpt)
110  BR-STAFF   active    Fa0/1, Fa0/3
140  BR-GUEST   active    Fa0/2, Fa0/4

BR-SW#show interfaces status   (excerpt)
Port      Status       Vlan       Duplex  Speed Type
Fa0/3     connected    110        a-full  a-100 10/100BaseTX
Fa0/4     connected    140        a-full  a-100 10/100BaseTX
```

## 3. SSID broadcasting and association

![Wireless status of the staff and guest laptops](../docs/images/wlan-ssid-list.png)

Both laptops report an infrastructure connection with WPA2-Personal on their own SSID and a DHCP address from the matching VLAN.

## 4. DHCP and reachability

```text
Staff laptop
C:\>ipconfig /all          (Wireless0, excerpt)
   Connection-specific DNS Suffix..: BRANCH_STAFF
   Physical Address................: 0060.3E93.B1C9
   IPv4 Address....................: 10.10.2.12
   Subnet Mask.....................: 255.255.255.128
   Default Gateway.................: 10.10.2.1
   DHCP Servers....................: 10.10.2.1
   DNS Servers.....................: 10.10.1.36

C:\>ping 10.10.2.11         (PC-BR-STAFF)
Reply from 10.10.2.11: bytes=32 time=36ms TTL=128
Reply from 10.10.2.11: bytes=32 time=28ms TTL=128
Reply from 10.10.2.11: bytes=32 time=7ms TTL=128
Reply from 10.10.2.11: bytes=32 time=16ms TTL=128
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

```text
Guest laptop
C:\>ipconfig /all          (Wireless0, excerpt)
   Connection-specific DNS Suffix..: BRANCH_GUEST
   Physical Address................: 0001.4207.D738
   IPv4 Address....................: 10.10.2.136
   Subnet Mask.....................: 255.255.255.192
   Default Gateway.................: 10.10.2.129
   DHCP Servers....................: 10.10.2.129
   DNS Servers.....................: 10.10.1.36

C:\>ping 10.10.2.135        (PC-BR-GUEST)
Reply from 10.10.2.135: bytes=32 time=16ms TTL=128
Reply from 10.10.2.135: bytes=32 time=28ms TTL=128
Reply from 10.10.2.135: bytes=32 time=26ms TTL=128
Reply from 10.10.2.135: bytes=32 time=11ms TTL=128
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

| Laptop | SSID | Expected subnet | Lease | Result |
|---|---|---|---|---|
| Staff laptop | `BR-STAFF-WLAN` | `10.10.2.0/25` | `10.10.2.12` | PASS |
| Guest laptop | `BR-GUEST-WLAN` | `10.10.2.128/26` | `10.10.2.136` | PASS |

Each wired PC is in the same VLAN as its laptop, so the pings cross the access point and BR-SW at layer 2 and do not pass through `BR-STAFF-IN` or `BR-GUEST-IN`.

## 5. Scope and limitations

- **One SSID per access point.** Packet Tracer access points support a single SSID each, so staff and guest use two APs. A production network would use VLAN-mapped SSIDs on one AP or a controller over a trunk.
- **Port security on the AP ports.** Fa0/3 and Fa0/4 use sticky port security with a limit of 6 MAC addresses, because an AP presents every wireless client's MAC on its port. The gate used one laptop per AP; a seventh client behind one AP would trigger the violation action.
- **Shared PSK.** WPA2-PSK with one passphrase per SSID has no per-user identity; production staff access would use 802.1X.
- **Guest isolation relies on the router ACL.** `BR-GUEST-IN` permits DNS to `10.10.1.36` and Internet access, and denies all RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). No client isolation is configured within the guest SSID.

## 6. Conclusion

- **Configured:** two standalone access points on BR-SW Fa0/3 (VLAN 110) and Fa0/4 (VLAN 140), each with its own SSID and WPA2-PSK.
- **Verified:** both SSIDs broadcast, one laptop per SSID associated, each laptop took DHCP from the pool of its VLAN and reached a wired PC in the same VLAN.
- **Outside the gate:** wireless access to HQ services across the VPN, and roaming between access points.

*Lab figures only (Cisco Packet Tracer 9.0.1.0858).*
