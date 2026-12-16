# IP Addressing Plan

This document distinguishes the course handout's addressing requirements from values available in the uploaded GNS3 archive.

## Requirements from the handout

- Nine LANs, one per router.
- LAN subnets: `192.168.1.0/24` through `192.168.9.0/24`.
- Point-to-point WAN links using `/30` subnets.
- Loopback router IDs: `1.1.1.1` through `9.9.9.9`.

## LAN addressing

| Router | Required LAN subnet | Router interface IP | VPCS IP | Default gateway |
|---|---|---|---|---|
| R1 | `192.168.1.0/24` | Not in archive | Not in archive | Not in archive |
| R2 | `192.168.2.0/24` | Not in archive | Not in archive | Not in archive |
| R3 | `192.168.3.0/24` | Not in archive | Not in archive | Not in archive |
| R4 | `192.168.4.0/24` | Not in archive | Not in archive | Not in archive |
| R5 | `192.168.5.0/24` | Not in archive | Not in archive | Not in archive |
| R6 | `192.168.6.0/24` | Not in archive | Not in archive | Not in archive |
| R7 | `192.168.7.0/24` | Not in archive | Not in archive | Not in archive |
| R8 | `192.168.8.0/24` | Not in archive | Not in archive | Not in archive |
| R9 | `192.168.9.0/24` | Not in archive | Not in archive | Not in archive |

The topology confirms router-to-switch and VPCS-to-switch cabling, but does not store their configured IP addresses.

## Router IDs and OSPF areas

| Router | Router ID required by handout | Configured Loopback | Configured OSPF area |
|---|---|---|---|
| R1 | `1.1.1.1` | Not in archive | Not in archive |
| R2 | `2.2.2.2` | Not in archive | Not in archive |
| R3 | `3.3.3.3` | Not in archive | Not in archive |
| R4 | `4.4.4.4` | Not in archive | Not in archive |
| R5 | `5.5.5.5` | Not in archive | Not in archive |
| R6 | `6.6.6.6` | Not in archive | Not in archive |
| R7 | `7.7.7.7` | Not in archive | Not in archive |
| R8 | `8.8.8.8` | Not in archive | Not in archive |
| R9 | `9.9.9.9` | Not in archive | Not in archive |

## Physical WAN links in the GNS3 project

| Link | Router A interface | Router B interface | `/30` subnet |
|---|---|---|---|
| R1–R3 | FastEthernet0/0 | FastEthernet0/0 | Not in archive |
| R2–R3 | FastEthernet0/0 | FastEthernet1/0 | Not in archive |
| R1–R2 | FastEthernet1/0 | FastEthernet1/0 | Not in archive |
| R3–R4 | FastEthernet1/1 | FastEthernet0/0 | Not in archive |
| R4–R5 | FastEthernet1/0 | FastEthernet0/0 | Not in archive |
| R5–R6 | FastEthernet1/0 | FastEthernet0/0 | Not in archive |
| R4–R6 | FastEthernet1/1 | FastEthernet1/0 | Not in archive |
| R5–R7 | FastEthernet1/1 | FastEthernet0/0 | Not in archive |
| R7–R8 | FastEthernet1/0 | FastEthernet0/0 | Not in archive |
| R8–R9 | FastEthernet1/0 | FastEthernet0/0 | Not in archive |
| R7–R9 | FastEthernet1/1 | FastEthernet1/0 | Not in archive |

The topology also connects R7, R8, and R9 to a shared segment through Switch10. Its addressing and intended role are not available in the archive.

## How to complete the actual values

Export each router's running configuration or capture:

```text
show running-config
show ip interface brief
show ip protocols
show ip ospf interface brief
```

Capture VPCS `show ip` output for PC addressing. Use these outputs to fill interface IPs, subnet masks, gateways, Loopback addresses, and OSPF areas. Do not infer them from the topology image.
