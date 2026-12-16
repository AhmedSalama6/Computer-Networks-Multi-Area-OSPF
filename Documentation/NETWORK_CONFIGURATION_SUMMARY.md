# Network Configuration Summary

This summary is based on the nine `show running-config` outputs supplied in `config.pdf`. It records the key network settings without reproducing the full router configurations.

## OSPF overview

- OSPF process ID: `1` on all nine routers.
- Router IDs use Loopback0 addresses `1.1.1.1` through `9.9.9.9`.
- Area 1: R1, R2, and the Area 1 interfaces of R3.
- Area 0 (backbone): R4, R5, R6, plus the backbone-facing interfaces of R3 and R7.
- Area 2: R8, R9, and the Area 2 interfaces of R7.
- R3 and R7 are configured as Area Border Routers (ABRs).

| Router | Loopback0 / Router ID | OSPF area membership | LAN interface address |
|---|---|---|---|
| R1 | 1.1.1.1/32 | Area 1 | Fa1/1 — 192.168.1.2/25 |
| R2 | 2.2.2.2/32 | Area 1 | Fa1/1 — 192.168.2.1/25 |
| R3 | 3.3.3.3/32 | Area 1 and Area 0 | Fa2/0 — 192.168.3.1/25 |
| R4 | 4.4.4.4/32 | Area 0 | Fa2/0 — 192.168.4.1/25 |
| R5 | 5.5.5.5/32 | Area 0 | Fa2/0 — 192.168.5.1/25 |
| R6 | 6.6.6.6/32 | Area 0 | Fa1/1 — 192.168.6.1/25 |
| R7 | 7.7.7.7/32 | Area 0 and Area 2 | Fa2/0 — 192.168.7.1/25 |
| R8 | 8.8.8.8/32 | Area 2 | Fa1/1 — 192.168.8.1/25 |
| R9 | 9.9.9.9/32 | Area 2 | Fa1/1 — 192.168.9.1/25 |

**Area membership note:** R3 FastEthernet1/1 is explicitly assigned to Area 0. R7 FastEthernet0/0 is also explicitly assigned to Area 0. These interface-level commands determine the area for those links, even though broader OSPF network statements include their address ranges in Area 1 or Area 2.

## Router-to-router addressing

| Link | Router A interface / IP | Router B interface / IP | Subnet |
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

## Configuration review notes

1. **LAN masks:** LAN-facing interfaces use `/25` masks, while the course handout specifies `/24` LANs.
2. **R4–R6 transit link:** This link uses `192.168.2.10/24` and `192.168.2.11/24`, not a point-to-point `/30` subnet.
3. **Overlapping address space:** The R4–R6 `192.168.2.0/24` subnet overlaps R2's LAN `192.168.2.0/25` and the R2–R3 transit subnet `192.168.2.128/30`. This addressing conflict should be corrected using a unique transit subnet.
4. **Switch10 segment:** The topology connects R7, R8, and R9 to Switch10, but the corresponding interfaces (R7 Fa2/1, R8 Fa2/0, and R9 Fa2/0) are shown as shutdown with no IP address.
5. **Operational verification:** Running configurations show configured settings, not proof of established OSPF adjacencies or successful connectivity. Verify with live neighbor, routing-table, and ping outputs.

## Useful verification commands

```text
show ip interface brief
show ip ospf interface brief
show ip ospf neighbor
show ip route ospf
show ip protocols
```
