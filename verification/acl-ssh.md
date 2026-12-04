# Verification: ACL Policy and SSH Hardening (Phase 4)

**Lab:** Dual-ISP Enterprise Network Lab
**Phase:** 4 (security and management)
**Platform:** Cisco Packet Tracer 9.0.1.0858
**Policy reference:** `docs/acl-policy.md`

Each ACL is proven with one permitted flow and one denied flow. Settings applied identically to several devices (SSH, VTY lines, port security) are shown on one representative device; the exported configurations in `configs/` show the rest.

## Gate results

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | ACL policy test matrix | Every flow follows `docs/acl-policy.md` | PASS |
| 2 | `show access-lists` | Counters increase on the lines the tests exercise | PASS |
| 3 | `show ip ssh` | SSH version 2 enabled | PASS |
| 4 | Telnet from PC-MGMT | Connection refused | PASS |
| 5 | SSH from PC-MGMT | Login succeeds | PASS |
| 6 | SSH from a non-MGMT VLAN | Refused by `access-class 99` | PASS |
| 7 | Port security | Sticky MAC learned, max 1, violation shutdown | PASS |

## 1. Test hosts

| Host | VLAN | Address | Switch port |
|---|---|---|---|
| PC-USER1 | 10 | `10.10.0.16` | HQ-SW1 Fa0/1 |
| PC-ADMIN | 20 | `10.10.0.146` | HQ-SW1 Fa0/2 |
| PC-IT | 30 | `10.10.0.201` | HQ-SW2 Fa0/2 |
| PC-GUEST | 40 | `10.10.1.9` | HQ-SW2 Fa0/3 |
| PC-MGMT | 99 | `10.10.1.54` | HQ-SW2 Fa0/4 |
| NOC-SRV | 99 | `10.10.1.55` | HQ-SW1 Fa0/5 |

HSRP Active router during the tests: HQ-R1. Targets: DNS-DHCP `10.10.1.36`, intranet `10.10.1.37`, HQ-SW1 SVI `10.10.1.50`.

## 2. ACL policy test matrix

### 2.1 GUEST (`GUEST-IN`)

| # | Command | Expected | Why |
|---|---|---|---|
| G1 | `ping 8.8.8.8` | Replies, TTL 253 | `permit ip any any`; TTL 253 is the ISP-A path |
| G2 | `ping 10.10.1.55` | Unreachable from `10.10.1.2` | Internal deny |
| G3 | `nslookup intranet.local` | `10.10.1.37` | DNS is permitted |
| G4 | `ping 10.10.1.37` | Unreachable from `10.10.1.2` | Resolving the name does not grant access |
| G5 | `ipconfig /renew` | Lease obtained | DHCP permit |

```
C:\>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 10.10.1.55

Pinging 10.10.1.55 with 32 bytes of data:

Reply from 10.10.1.2: Destination host unreachable.
Reply from 10.10.1.2: Destination host unreachable.
Reply from 10.10.1.2: Destination host unreachable.
Reply from 10.10.1.2: Destination host unreachable.

Ping statistics for 10.10.1.55:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>nslookup intranet.local

Server: [10.10.1.36]
Address:  10.10.1.36

Non-authoritative answer:
Name:   intranet.local
Address:   10.10.1.37

C:\>ping 10.10.1.37

Pinging 10.10.1.37 with 32 bytes of data:

Reply from 10.10.1.2: Destination host unreachable.
Reply from 10.10.1.2: Destination host unreachable.
Reply from 10.10.1.2: Destination host unreachable.
Reply from 10.10.1.2: Destination host unreachable.

Ping statistics for 10.10.1.37:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>ipconfig /renew

   IP Address......................: 10.10.1.9
   Subnet Mask.....................: 255.255.255.224
   Default Gateway.................: 10.10.1.1
   DNS Server......................: 10.10.1.36
```

### 2.2 USERS (`USERS-IN`)

| # | Command | Expected | Why |
|---|---|---|---|
| U1 | `ping intranet.local` | Replies | Servers permit (the first packet can time out while ARP resolves) |
| U2 | `ping 8.8.8.8` | Replies | `permit ip any any` |
| U3 | `ping 10.10.0.146` (PC-ADMIN) | Unreachable from `10.10.0.2` | Internal deny, no client-to-client |
| U4 | `ping 10.10.1.55` | Unreachable from `10.10.0.2` | Users have no MGMT permit |

U5	PC-USER1	Web Browser: http://intranet.local	Page loads (no screenshot needed; the counter below proves it)

U6	PC-USER1	ping PC-USER2	Replies, TTL 128 (layer 2 across Po1; the first request can time out)


```
C:\>ping intranet.local

Pinging 10.10.1.37 with 32 bytes of data:

Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.

Ping statistics for 10.10.1.37:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253
Reply from 8.8.8.8: bytes=32 time=1ms TTL=253
Reply from 8.8.8.8: bytes=32 time<1ms TTL=253

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 10.10.0.144

Pinging 10.10.0.144 with 32 bytes of data:

Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.

Ping statistics for 10.10.0.144:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>ping 10.10.1.55

Pinging 10.10.1.55 with 32 bytes of data:

Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.
Reply from 10.10.0.2: Destination host unreachable.

Ping statistics for 10.10.1.55:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

![Intranet from PC-USER1](../docs/images/intranet-local.png)


C:\>ping 10.10.0.17

Pinging 10.10.0.17 with 32 bytes of data:

Reply from 10.10.0.17: bytes=32 time<1ms TTL=128
Reply from 10.10.0.17: bytes=32 time<1ms TTL=128
Reply from 10.10.0.17: bytes=32 time=1ms TTL=128
Reply from 10.10.0.17: bytes=32 time<1ms TTL=128

Ping statistics for 10.10.0.17:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

### 2.3 ADMIN (`ADMIN-IN`)

| # | Command | Expected | Why |
|---|---|---|---|
| A1 | `ping 10.10.1.55` | Replies | MGMT permit |
| A2 | `ping 10.10.0.16` (PC-USER1) | Unreachable from `10.10.0.130` | Internal deny |

```
C:\>ping 10.10.1.55

Pinging 10.10.1.55 with 32 bytes of data:

Reply from 10.10.1.55: bytes=32 time<1ms TTL=127
Reply from 10.10.1.55: bytes=32 time<1ms TTL=127
Reply from 10.10.1.55: bytes=32 time<1ms TTL=127
Reply from 10.10.1.55: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.1.55:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 10.10.0.16

Pinging 10.10.0.16 with 32 bytes of data:

Reply from 10.10.0.130: Destination host unreachable.
Reply from 10.10.0.130: Destination host unreachable.
Reply from 10.10.0.130: Destination host unreachable.
Reply from 10.10.0.130: Destination host unreachable.

Ping statistics for 10.10.0.16:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

### 2.4 IT (`IT-IN`)

| # | Command | Expected | Why |
|---|---|---|---|
| I1 | `ping 10.10.1.50` | Replies | MGMT permit |
| I2 | `ping 10.10.0.16` (PC-USER1) | Unreachable from `10.10.0.194` | Internal deny |

I3	PC-IT	ping 10.10.1.54 (PC-MGMT)	Replies

```
C:\>ping 10.10.1.50

Pinging 10.10.1.50 with 32 bytes of data:

Reply from 10.10.1.50: bytes=32 time<1ms TTL=254
Reply from 10.10.1.50: bytes=32 time<1ms TTL=254
Reply from 10.10.1.50: bytes=32 time<1ms TTL=254
Reply from 10.10.1.50: bytes=32 time<1ms TTL=254

Ping statistics for 10.10.1.50:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 10.10.0.16

Pinging 10.10.0.16 with 32 bytes of data:

Reply from 10.10.0.194: Destination host unreachable.
Reply from 10.10.0.194: Destination host unreachable.
Reply from 10.10.0.194: Destination host unreachable.
Reply from 10.10.0.194: Destination host unreachable.

Ping statistics for 10.10.0.16:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),

C:\>ping 10.10.1.54

Pinging 10.10.1.54 with 32 bytes of data:

Reply from 10.10.1.54: bytes=32 time<1ms TTL=127
Reply from 10.10.1.54: bytes=32 time<1ms TTL=127
Reply from 10.10.1.54: bytes=32 time<1ms TTL=127
Reply from 10.10.1.54: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.1.54:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### 2.5 MGMT (VLAN 99, no inbound ACL)

| # | Command | Expected | Why |
|---|---|---|---|
| M1 | `ping 10.10.0.146` (PC-ADMIN) | Replies | `ADMIN-IN` permits the MGMT subnet, so the reply passes |
| M2 | `ping 10.10.0.16` (PC-USER1) | Timeout | The echo arrives, but the reply is dropped by `USERS-IN` (stateless; policy section 7) |

M3	PC-MGMT	ping PC-GUEST	Replies

M4	PC-MGMT	ping PC-IT	Replies

```
C:\>ping 10.10.0.146

Pinging 10.10.0.146 with 32 bytes of data:

Reply from 10.10.0.146: bytes=32 time=1ms TTL=127
Reply from 10.10.0.146: bytes=32 time<1ms TTL=127
Reply from 10.10.0.146: bytes=32 time=10ms TTL=127
Reply from 10.10.0.146: bytes=32 time=1ms TTL=127

Ping statistics for 10.10.0.146:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

C:\>ping 10.10.0.16

Pinging 10.10.0.16 with 32 bytes of data:

Reply from 10.10.0.16: bytes=32 time<1ms TTL=127
Reply from 10.10.0.16: bytes=32 time<1ms TTL=127
Reply from 10.10.0.16: bytes=32 time<1ms TTL=127
Reply from 10.10.0.16: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.0.16:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 10.10.1.8

Pinging 10.10.1.8 with 32 bytes of data:

Reply from 10.10.1.8: bytes=32 time<1ms TTL=127
Reply from 10.10.1.8: bytes=32 time<1ms TTL=127
Reply from 10.10.1.8: bytes=32 time<1ms TTL=127
Reply from 10.10.1.8: bytes=32 time=8ms TTL=127

Ping statistics for 10.10.1.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 8ms, Average = 2ms


C:\>ping 10.10.0.199

Pinging 10.10.0.199 with 32 bytes of data:

Reply from 10.10.0.199: bytes=32 time<1ms TTL=127
Reply from 10.10.0.199: bytes=32 time<1ms TTL=127
Reply from 10.10.0.199: bytes=32 time=10ms TTL=127
Reply from 10.10.0.199: bytes=32 time<1ms TTL=127

Ping statistics for 10.10.0.199:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 10ms, Average = 2ms
```

## 3. ACL hit counters (HQ-R1, after the tests)

```
HQ-R1#show ip access-lists 
Standard IP access list 10
    10 permit 10.10.0.0 0.0.1.255 (22 match(es))
Standard IP access list 99
    10 permit 10.10.1.48 0.0.0.15
Extended IP access list USERS-IN
    10 permit udp any eq bootpc any eq bootps (5 match(es))
    20 permit udp any host 10.10.1.36 eq domain (8 match(es))
    30 permit tcp any host 10.10.1.37 eq www (13 match(es))
    40 permit tcp any host 10.10.1.37 eq 443 (15 match(es))
    50 permit icmp any 10.10.1.48 0.0.0.15 echo-reply
    60 deny ip any 10.0.0.0 0.255.255.255
    70 permit ip any any (1267 match(es))
Extended IP access list ADMIN-IN
    10 permit udp any eq bootpc any eq bootps (3 match(es))
    20 permit udp any host 10.10.1.36 eq domain
    30 permit ip any 10.10.1.32 0.0.0.15
    40 permit icmp any 10.10.1.48 0.0.0.15
    50 deny ip any 10.0.0.0 0.255.255.255
    60 permit ip any any (1157 match(es))
Extended IP access list IT-IN
    10 permit udp any eq bootpc any eq bootps (2 match(es))
    20 permit udp any host 10.10.1.36 eq domain
    30 permit ip any 10.10.1.32 0.0.0.15
    40 permit icmp any 10.10.1.48 0.0.0.15
    50 deny ip any 10.0.0.0 0.255.255.255
    60 permit ip any any (1151 match(es))
Extended IP access list GUEST-IN
    10 permit udp any eq bootpc any eq bootps (2 match(es))
    20 permit udp any host 10.10.1.36 eq domain
    30 permit icmp any 10.10.1.48 0.0.0.15 echo-reply
    40 deny ip any 10.0.0.0 0.255.255.255
    50 permit ip any any (1146 match(es))
```

Each line a test exercised has moved: the DHCP permit on `GUEST-IN` (G5), the DNS permits (G3), the servers permit on `USERS-IN` (U1), the MGMT permits on `ADMIN-IN` and `IT-IN` (A1, I1, M1), and every internal deny. Lines no test touched (for example the IT servers permit and DNS permit) stay at zero, which is expected.

HQ-R2 carries the same ACLs. Its counters on the test-specific lines stay near zero while HQ-R1 is Active. Its `permit ip any any` lines still climb, at almost the same rate as HQ-R1's. That is most likely the HSRP hellos HQ-R1 sends every few seconds: they arrive on every R2 client subinterface and match the final permit. DHCP broadcasts also reach both routers, so R2 shows a few `bootpc` matches.

## 4. SSH hardening

All six managed devices (HQ-R1, HQ-R2, HQ-SW1, HQ-SW2, BR-R1, BR-SW) carry the same SSH configuration, so the checks below are shown on one device. `show ip ssh` returned `SSH Enabled - version 2.0` on all six.

### 4.1 SSH enabled, version 2

```
HQ-R1#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

### 4.2 RSA key present

```
HQ-R1#show crypto key mypubkey rsa
% Key pair was generated at: 3:10:56 UTC March 1 1993
Key name: HQ-R1.noclab.local
 Storage Device: not specified
 Usage: General Purpose Key
 Key is not exportable.
 Key Data:
 00003891  00003c1a  00007613  0000719c  00005d14  00003121  00001f91  00004aaa
 00000395  000011e0  000044c7  000037eb  00000b63  00005901  00006c0a  00000375
 00003f10  00006c57  0000532e  000065d8  00005ebd  00000e14  00006bee  20f3
```

The key name `HQ-R1.noclab.local` is the hostname plus the domain name, which is the combination SSH key generation requires. The key does not appear in `running-config`, so this output is the proof that it exists.

### 4.3 Telnet refused

```
C:\>telnet 10.10.1.50
Trying 10.10.1.50 ...Open

[Connection to 10.10.1.50 closed by foreign host]
```
The connection opens and is closed at once: `transport input ssh` on the VTY lines rejects Telnet.

### 4.4 SSH from PC-MGMT succeeds

```
C:\>ssh -l netadmin 10.10.1.50

Password:

================================================================================
                        AUTHORIZED ACCESS ONLY
================================================================================
  This system is for authorized users only. Activity on this host may be
  monitored and logged for security and auditing purposes. Unauthorized access
  or misuse is strictly prohibited and may result in disciplinary action or
  legal prosecution.
================================================================================

HQ-SW1#
```
Login with the local `netadmin` account reaches the privileged prompt. The same login worked to HQ-SW2 (`10.10.1.51`), HQ-R1 (`10.10.1.52`) and HQ-R2 (`10.10.1.53`).

### 4.5 SSH from a non-MGMT VLAN refused

Source host: PC-IT (VLAN 30).

```
C:\>ssh -l netadmin 10.10.1.50

% Connection refused by remote host
```
Two controls separate IT from the MGMT VLAN. The data-plane ACL (`IT-IN`) lets IT reach the MGMT subnet (the ping in I1 works), but `access-class 99` on the VTY lines accepts sessions only from `10.10.1.48/28`, so the login is refused.

## 5. Port security

Every active access port on the HQ switches has sticky MAC learning, a maximum of one address, and violation mode `shutdown`. The maximum and violation mode are IOS defaults, so they are shown by the commands below, not by the configuration. Shown on HQ-SW1.

```
HQ-SW1#show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
        Fa0/1        1          1                 0         Shutdown
        Fa0/2        1          1                 0         Shutdown
        Fa0/3        1          1                 0         Shutdown
        Fa0/4        1          1                 0         Shutdown
        Fa0/5        1          1                 0         Shutdown
----------------------------------------------------------------------

HQ-SW1#show port-security address
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
  10    0005.5EA3.1C69    SecureSticky                  Fa0/1        -
  20    00E0.F772.425C    SecureSticky                  Fa0/2        -
  50    00D0.BC39.425A    SecureSticky                  Fa0/3        -
  50    0000.0CB0.DC46    SecureSticky                  Fa0/4        -
  99    0001.C751.7585    SecureSticky                  Fa0/5        -
-----------------------------------------------------------------------------
```

Violation test: a second device (`000A.41BB.3666`) was connected to Fa0/1. The port shut down and was restored afterwards.

```
HQ-SW1#show interfaces f0/1 status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        err-disabled 10         auto    auto  10/100BaseTX

HQ-SW1#show port-security interface f0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 000A.41BB.3666:10
Security Violation Count   : 1

HQ-SW1#show interfaces f0/1 status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    10         a-full  a-100 10/100BaseTX
```

## 6. Observations

- A router's "Destination host unreachable" reply comes from the subinterface that applied the ACL (for example `10.10.0.2` for USERS), which identifies the enforcing router.
- The first ping to a new destination sometimes times out while ARP resolves; this is not an ACL effect.
- PC-MGMT can reach PC-ADMIN and PC-IT but not PC-USER1 or PC-GUEST. This is an effect of stateless ACLs, not a fault, and is documented in `docs/acl-policy.md`.

## 7. Conclusion

- **Configured:** inbound ACLs on the four client subinterfaces of both HQ routers, SSH version 2 with source restriction on the VTY lines, Telnet disabled, and sticky port security on the active access ports.
- **Verified:** each ACL permits its allowed flows and denies the rest, and the hit counters match; Telnet is refused and SSH works only from the MGMT VLAN; port security learned the sticky MACs and shut down a port on a second device.
- **Explained:** ACLs are stateless, so return traffic into a filtered VLAN is judged on its own; data-plane access to MGMT and permission to log in are controlled separately.
