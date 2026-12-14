# IP Addressing Plan

This document separates the addressing requirements in the course handout from the exact interface assignments used in the lab.

## 1. LAN addressing requirements

The handout specifies nine LANs, one per router, using the range `192.168.1.0/24` through `192.168.9.0/24`.

| Router | Required LAN subnet | Router LAN interface IP | VPCS IP | Default gateway |
|---|---|---|---|---|
| R1 | `192.168.1.0/24` | To be verified | To be verified | To be verified |
| R2 | `192.168.2.0/24` | To be verified | To be verified | To be verified |
| R3 | `192.168.3.0/24` | To be verified | To be verified | To be verified |
| R4 | `192.168.4.0/24` | To be verified | To be verified | To be verified |
| R5 | `192.168.5.0/24` | To be verified | To be verified | To be verified |
| R6 | `192.168.6.0/24` | To be verified | To be verified | To be verified |
| R7 | `192.168.7.0/24` | To be verified | To be verified | To be verified |
| R8 | `192.168.8.0/24` | To be verified | To be verified | To be verified |
| R9 | `192.168.9.0/24` | To be verified | To be verified | To be verified |

## 2. Router IDs and OSPF areas

The handout specifies Loopback-based router IDs from `1.1.1.1` through `9.9.9.9`. The area column below must be confirmed from the actual OSPF configuration.

| Router | Required Loopback / router ID | Configured OSPF area |
|---|---|---|
| R1 | `1.1.1.1` | To be verified |
| R2 | `2.2.2.2` | To be verified |
| R3 | `3.3.3.3` | To be verified |
| R4 | `4.4.4.4` | To be verified |
| R5 | `5.5.5.5` | To be verified |
| R6 | `6.6.6.6` | To be verified |
| R7 | `7.7.7.7` | To be verified |
| R8 | `8.8.8.8` | To be verified |
| R9 | `9.9.9.9` | To be verified |

## 3. WAN point-to-point links

The handout requires `/30` point-to-point networks between routers and allows the team to choose the subnet numbers.

| Link | Router A / interface / IP | Router B / interface / IP | `/30` network |
|---|---|---|---|
| WAN 1 | To be verified | To be verified | To be verified |
| WAN 2 | To be verified | To be verified | To be verified |
| WAN 3 | To be verified | To be verified | To be verified |
| WAN 4 | To be verified | To be verified | To be verified |
| WAN 5 | To be verified | To be verified | To be verified |
| WAN 6 | To be verified | To be verified | To be verified |
| WAN 7 | To be verified | To be verified | To be verified |
| WAN 8 | To be verified | To be verified | To be verified |
| Add rows for every remaining router-to-router link | | | |

## 4. How to complete the table

Use the running configuration and interface status on each router. Record the interface name, IP address, subnet mask, OSPF area, and neighbor at the other end of each WAN link. Check the values against `show ip interface brief`, `show ip protocols`, and `show ip ospf interface brief`.

**Important:** Do not infer interface names, WAN subnet numbers, gateway addresses, or OSPF area membership from the topology screenshot. Replace every 'To be verified' entry with values confirmed from the project.