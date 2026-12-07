# Verification: Syslog, NTP, and TFTP Backup (Phase 4)

**Lab:** Dual-ISP Enterprise Network Lab
**Phase:** 4 (security and management)
**Platform:** Cisco Packet Tracer 9.0.1.0858
**Server:** NOC-SRV `10.10.1.55` (VLAN 99 MGMT)

The configuration is identical on every HQ device, so each service is proven on one representative device (two for NTP, to show a router and a switch).

## Gate results

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | `show logging` | Trap logging to `10.10.1.55`, message count rising | PASS |
| 2 | NOC-SRV syslog page | Device messages are listed | PASS |
| 3 | `show ntp status` | Synchronized, reference `10.10.1.55` | PASS |
| 4 | `copy running-config tftp` | Transfer succeeds | PASS |
| 5 | NOC-SRV TFTP file list | Backup files present | PASS |

## 1. How the three services fit together

NOC-SRV is the single management server in the MGMT VLAN. All three flows are started by the devices, not by clients, so the inbound client ACLs never see them.

| Service | Direction | Transport | Purpose |
|---|---|---|---|
| Syslog | device to NOC-SRV | UDP 514 | Central event record, used for incident timelines in Phase 5 |
| NTP | device asks NOC-SRV | UDP 123 | One clock for all devices, so log times line up |
| TFTP | device to NOC-SRV | UDP 69 | Off-box copy of each running configuration |

| Device | Syslog | NTP |
|---|---|---|
| HQ-R1, HQ-R2, HQ-SW1, HQ-SW2 | `logging 10.10.1.55` | `ntp server 10.10.1.55` |
| BR-R1, BR-SW | `logging 10.10.1.55`; not evidenced (section 5) | `ntp server 10.10.1.55`; not evidenced (section 5) |

NOC-SRV service settings:

![NOC-SRV Syslog service](../docs/images/syslog.png)
![NOC-SRV NTP service](../docs/images/ntp.png)

(The TFTP service is shown in the screenshot in section 4.)

## 2. Syslog

### 2.1 Trap logging to NOC-SRV

```
HQ-R2#show logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited,
          0 flushes, 0 overruns, xml disabled, filtering disabled)

    Console logging: level debugging, 107 messages logged, xml disabled,
          filtering disabled
    Buffer logging:  level debugging, 0 messages logged, xml disabled,
          filtering disabled

ESM: 0 messages dropped
    Trap logging: level informational, 107 message lines logged
        Logging to 10.10.1.55  (udp port 514,  audit disabled,
             authentication disabled, encryption disabled, link up),
             22 message lines logged,
             0 message lines rate-limited,
             0 message lines dropped-by-MD,
             xml disabled, sequence number disabled
             filtering disabled
```
Trap logging is at level informational and the server entry shows `link up` with 22 message lines sent to `10.10.1.55`.

### 2.2 Messages arrive on NOC-SRV

Entering and leaving configuration mode on a device produces `%SYS-5-CONFIG_I`, an informational message that is sent to the server.

```
%SYS-5-CONFIG_I: Configured from console by console
```
![NOC-SRV syslog page](../docs/images/syslog-log.png)

The entries come from `10.10.1.52` (HQ-R1) and `10.10.1.51` (HQ-SW2), so both a router and a switch reach the server.

### 2.3 Timestamps

Messages without timestamps are hard to use in a timeline. The HQ devices use `service timestamps log datetime msec`, so the entries carry the NTP-synchronized time (see the Time column above).

```
HQ-SW1#show running-config | include service timestamps
service timestamps log datetime msec
service timestamps debug datetime msec
```

## 3. NTP

```
HQ-R1#show ntp status
Clock is synchronized, stratum 2, reference is 10.10.1.55
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is EE8A6189.00000276 (23:32:25.630 UTC Mon Nov 30 2026)
clock offset is 0.00 msec, root delay is 1.00  msec
root dispersion is 10.78 msec, peer dispersion is 0.12 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s system poll interval is 4, last update was 14 sec ago.

HQ-R1#show ntp associations

address         ref clock       st   when     poll    reach  delay          offset            disp
*~10.10.1.55    127.127.1.1     1    64       16      260    0.00           0.00              0.12
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

HQ-SW2#show ntp status
Clock is synchronized, stratum 2, reference is 10.10.1.55
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is EE8A6359.00000344 (23:40:9.836 UTC Mon Nov 30 2026)
clock offset is 0.00 msec, root delay is 1.00  msec
root dispersion is 10.03 msec, peer dispersion is 0.00 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s system poll interval is 6, last update was 13 sec ago.
```
Both devices are synchronized at stratum 2 with `10.10.1.55` as their reference (the `*~` marks it as the selected, configured peer). Stratum 2 means NOC-SRV itself is the stratum 1 source.

## 4. TFTP configuration backup

```
HQ-R1#copy running-config tftp:
Address or name of remote host []? 10.10.1.55
Destination filename [HQ-R1-confg]? HQ-R1-running-config

Writing running-config...!!
[OK - 4710 bytes]

4710 bytes copied in 0 secs
```

The same copy was run on HQ-R2, HQ-SW1 and HQ-SW2 (`[OK]` on each). All four files are present on the server:

![NOC-SRV TFTP file list](../docs/images/tftp.png)

The backups contain the password hashes, so they stay on NOC-SRV. The repository holds only this screenshot and the redacted exports in `configs/`.

## 5. Scope and limitations

- **Branch devices (BR-R1, BR-SW):** they carry the same syslog and NTP settings as the verified HQ devices, and no branch capture is included. Before Phase 6 they could not reach `10.10.1.55`, because `10.0.0.0/8` is not routed across the simulated Internet; the Phase 6 IPsec tunnel now provides the path (`verification/ipsec-vpn.md`). Two Packet Tracer limits made a capture impractical:
  - **NTP:** devices sometimes fail to synchronize with the server even with a correct configuration, and synchronize most of the time, so a single `show ntp status` proves little in either direction.
  - **Syslog:** the Server-PT log view cannot be exported, and each entry shows as `...` until its cell is clicked, so branch messages cannot be collected as evidence efficiently.
  - BR-SW sources its traffic from `10.10.2.194`, which crypto ACL 110 matches; BR-R1 sources its own traffic from Gi0/1 by default, which the ACL does not match (see `verification/ipsec-vpn.md`, section 5).
  - TFTP backups were taken only for the HQ devices.
- **ISP and INET routers** are provider devices and are not managed from NOC-SRV.
- Syslog, NTP and TFTP run on Server-PT, a simplified implementation.

## 6. Conclusion

- **Configured:** syslog, NTP and TFTP backup from the HQ devices to NOC-SRV, with log timestamps enabled.
- **Verified:** the router sends informational messages that appear on NOC-SRV with NTP time; a router and a switch are both synchronized at stratum 2; all four HQ configurations were copied to the TFTP server.
- **Explained:** all three flows are device-initiated toward the MGMT VLAN, so the client ACLs do not affect them; the branch devices carry the same settings as HQ but are not evidenced, for the reasons in section 5.
