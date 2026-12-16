# Project Requirements and Design Overview

## Source of requirements

This document summarizes the course handout **Practical Project: OSPF Routing Using GNS3 or EVE-NG** and distinguishes those requirements from facts verified in the uploaded GNS3 project archive.

## Requirements from the course handout

- At least nine routers.
- One LAN connected to each router.
- Three OSPF areas: Area 0 (backbone), Area 1, and Area 2.
- Three routers in each area.
- The three routers inside each area should be connected in a triangular form to provide alternate paths.
- LAN subnets from `192.168.1.0/24` through `192.168.9.0/24`.
- Point-to-point WAN links using `/30` subnets.
- Loopback router IDs from `1.1.1.1` through `9.9.9.9`.

## Topology verified from the uploaded GNS3 archive

The saved project definition contains:
- 9 Dynamips Cisco 7200 routers (R1–R9).
- 10 Ethernet switches (Switch1–Switch10).
- 10 VPCS devices (PC1–PC10).
- 33 links.

The direct router connections form these three triangles:
- R1–R2–R3–R1.
- R4–R5–R6–R4.
- R7–R8–R9–R7.

The groups are interconnected by R3–R4 and R5–R7. Switch10 is also connected to R7, R8, and R9 as a shared Ethernet segment. PC10 is connected to Switch9 alongside PC9.

See [TOPOLOGY_INVENTORY.md](TOPOLOGY_INVENTORY.md) for the complete interface and switch-port mapping.

## Required networking concepts

- Configure OSPFv2.
- Understand and verify OSPF neighbor relationships.
- Configure single-area and multi-area OSPF using Area Border Routers (ABRs).
- Analyze routing tables and OSPF metrics.
- Test network connectivity and fault recovery.
- Assign OSPF router IDs through Loopback interfaces.
- Ensure all LAN networks are reachable.

## Required command evidence

The handout asks students to capture and review:

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

## Link-failure question

**In case of link failure, how does OSPF choose the alternative path?**

Use the redundant links in the router triangles to test OSPF reconvergence. Record the before-and-after routing information and ping results in [VALIDATION_AND_TESTING.md](VALIDATION_AND_TESTING.md).

## Team and assessment

- The handout allows a team of up to four students.
- All team members may be asked about the project.
- The handout states that the project evaluation is 10 marks.

## Evidence available and remaining

| Evidence | Status |
|---|---|
| GNS3 project definition | Included in repository |
| Topology screenshot | Included in repository |
| Router and switch link inventory | Extracted from project definition |
| Router running configurations | Supplied separately in config.pdf; key settings summarized in the repository |
| Configured IP addresses and OSPF areas | Extracted from config.pdf; see addressing summary |
| OSPF command outputs | Not yet provided |
| Ping and failover results | Not yet provided |

The uploaded GNS3 ZIP provides the physical topology definition. The team also supplied the running configurations for R1–R9 in config.pdf. These configurations establish the intended OSPF process, router IDs, area assignments, and interface addressing, but they do not prove that neighbor adjacencies or end-to-end connectivity are operational. See [NETWORK_CONFIGURATION_SUMMARY.md](NETWORK_CONFIGURATION_SUMMARY.md).
