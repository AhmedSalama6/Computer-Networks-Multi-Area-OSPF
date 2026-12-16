# IP Addressing Plan

This document records the actual interface addresses from the nine router running configurations supplied in `config.pdf`. It distinguishes configured values from the course handout's requirements.

## 1. LAN interfaces

The handout specifies LAN networks from `192.168.1.0/24` through `192.168.9.0/24`. In the supplied router configurations, LAN-facing interfaces use `/25` masks.

| Router | LAN interface | Configured address | Configured subnet |
|---|---|---|---|
| R1 | FastEthernet1/1 | 192.168.1.2/25 | 192.168.1.0/25 |
| R2 | FastEthernet1/1 | 192.168.2.1/25 | 192.168.2.0/25 |
| R3 | FastEthernet2/0 | 192.168.3.1/25 | 192.168.3.0/25 |
| R4 | FastEthernet2/0 | 192.168.4.1/25 | 192.168.4.0/25 |
| R5 | FastEthernet2/0 | 192.168.5.1/25 | 192.168.5.0/25 |
| R6 | FastEthernet1/1 | 192.168.6.1/25 | 192.168.6.0/25 |
| R7 | FastEthernet2/0 | 192.168.7.1/25 | 192.168.7.0/25 |
| R8 | FastEthernet1/1 | 192.168.8.1/25 | 192.168.8.0/25 |
| R9 | FastEthernet1/1 | 192.168.9.1/25 | 192.168.9.0/25 |

VPCS IP addresses and default gateways are not included in the supplied router running configurations.

## 2. Loopback addresses and OSPF areas

All routers use OSPF process ID 1 and a Loopback0 address as the OSPF router ID.

| Router | Loopback0 / Router ID | OSPF area membership |
|---|---|---|
| R1 | 1.1.1.1/32 | Area 1 |
| R2 | 2.2.2.2/32 | Area 1 |
| R3 | 3.3.3.3/32 | Area 1 and Area 0 (ABR) |
| R4 | 4.4.4.4/32 | Area 0 |
| R5 | 5.5.5.5/32 | Area 0 |
| R6 | 6.6.6.6/32 | Area 0 |
| R7 | 7.7.7.7/32 | Area 0 and Area 2 (ABR) |
| R8 | 8.8.8.8/32 | Area 2 |
| R9 | 9.9.9.9/32 | Area 2 |

R3 FastEthernet1/1 is explicitly assigned to Area 0. R7 FastEthernet0/0 is explicitly assigned to Area 0. These interface-level settings provide the backbone connections for the two ABRs.

## 3. Router-to-router links

| Link | Router A interface / address | Router B interface / address | Network |
|---|---|---|---|
| R1–R2 | R1 Fa1/0 — 192.168.1.129/30 | R2 Fa1/0 — 192.168.1.130/30 | 192.168.1.128/30 |
| R1–R3 | R1 Fa0/0 — 192.168.1.133/30 | R3 Fa0/0 — 192.168.1.134/30 | 192.168.1.132/30 |
| R2–R3 | R2 Fa0/0 — 192.168.2.129/30 | R3 Fa1/0 — 192.168.2.130/30 | 192.168.2.128/30 |
| R3–R4 | R3 Fa1/1 — 192.168.3.129/30 | R4 Fa0/0 — 192.168.3.130/30 | 192.168.3.128/30 |
| R4–R5 | R4 Fa1/0 — 192.168.4.129/30 | R5 Fa0/0 — 192.168.4.130/30 | 192.168.4.128/30 |
| R5–R6 | R5 Fa1/0 — 192.168.5.129/30 | R6 Fa0/0 — 192.168.5.130/30 | 192.168.5.128/30 |
| R4–R6 | R4 Fa1/1 — 192.168.2.10/24 | R6 Fa1/0 — 192.168.2.11/24 | 192.168.2.0/24 |
| R5–R7 | R5 Fa1/1 — 192.168.5.133/30 | R7 Fa0/0 — 192.168.5.134/30 | 192.168.5.132/30 |
| R7–R8 | R7 Fa1/0 — 192.168.7.129/30 | R8 Fa0/0 — 192.168.7.130/30 | 192.168.7.128/30 |
| R7–R9 | R7 Fa1/1 — 192.168.7.133/30 | R9 Fa1/0 — 192.168.7.134/30 | 192.168.7.132/30 |
| R8–R9 | R8 Fa1/0 — 192.168.8.129/30 | R9 Fa0/0 — 192.168.8.130/30 | 192.168.8.128/30 |

## 4. Important addressing issue

The R4–R6 link is configured with `192.168.2.10/24` and `192.168.2.11/24`. This `192.168.2.0/24` network overlaps with:
- R2 LAN: `192.168.2.0/25`.
- R2–R3 transit link: `192.168.2.128/30`.

This overlap should be corrected by assigning the R4–R6 link a unique transit subnet and updating the OSPF advertisement accordingly. The table records the supplied configuration and does not silently alter it.

## 5. Additional shared segment

The GNS3 topology connects R7, R8, and R9 to Switch10. Their corresponding interfaces are shown in the supplied configurations as:
- R7 FastEthernet2/1 — shutdown, no IP address.
- R8 FastEthernet2/0 — shutdown, no IP address.
- R9 FastEthernet2/0 — shutdown, no IP address.

This shared segment is physically drawn in the topology but is not configured for operation.
