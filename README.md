# Computer Networks Final Project — Multi-Area OSPF with GNS3

A four-member team project completed for the **Computer Networks** course at the **Faculty of Computers and Data Science, Alexandria University**.

The project is a GNS3-based routed network designed around **OSPFv2**. The course assignment specifies nine routers, one LAN per router, and three OSPF areas: Area 0 (backbone), Area 1, and Area 2.

## Project files

- [GNS3 project archive](NetworkGNS3Project.zip)
- [Completed topology screenshot](full_topology.PNG.jpeg)
- [Project requirements](Documentation/PROJECT_REQUIREMENTS.md)
- [IP addressing documentation](Documentation/ADDRESSING_PLAN.md)
- [Validation and testing plan](Documentation/VALIDATION_AND_TESTING.md)
- [Team contributions](Team/TEAM_MEMBERS.md)

## Topology

![Completed GNS3 topology](full_topology.PNG.jpeg)

The screenshot shows a network built from router, switch, and VPCS nodes. The routers are arranged in three triangular groups connected into one larger topology. The triangular links provide alternate physical paths that can be used to study routing convergence after a link failure.

**Note:** The screenshot establishes the visible layout, but it does not show interface IP addresses, OSPF process settings, router IDs, or area assignments. Those details should be recorded from the router configurations and live command output.

## Assignment requirements

| Item | Requirement in the course handout |
|---|---|
| Routers | At least 9 |
| LANs | 9, one LAN per router |
| OSPF areas | Area 0 (backbone), Area 1, Area 2 |
| Routers per area | 3 |
| Intra-area layout | Three routers connected in triangular form in each area |
| LAN addressing | `192.168.1.0/24` through `192.168.9.0/24` |
| WAN addressing | Point-to-point `/30` subnets |
| Router IDs | Loopback addresses `1.1.1.1` through `9.9.9.9` |

See [Documentation/PROJECT_REQUIREMENTS.md](Documentation/PROJECT_REQUIREMENTS.md) for the complete checklist.

## Main learning objectives

- Configure OSPFv2 and understand OSPF neighbor relationships.
- Configure single-area and multi-area OSPF using Area Border Routers (ABRs).
- Assign OSPF router IDs through Loopback interfaces.
- Inspect routing tables and OSPF metrics.
- Verify reachability between LANs.
- Observe OSPF reconvergence and alternate-path selection after a link failure.

## Verification commands

The assignment asks students to capture and explain the output of the following commands:

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

Actual outputs and test results should be added to `Documentation/` after they are collected from the running lab. This repository does not label a test as passed without recorded evidence.

## Repository structure

```text
.
├── README.md
├── NetworkGNS3Project.zip
├── full_topology.PNG.jpeg
├── Documentation/
│   ├── PROJECT_REQUIREMENTS.md
│   ├── ADDRESSING_PLAN.md
│   └── VALIDATION_AND_TESTING.md
├── Router-Configurations/
│   └── README.md
└── Team/
    └── TEAM_MEMBERS.md
```

## Tools and technologies

- GNS3
- Cisco IOS router nodes
- OSPFv2
- IPv4 addressing and subnetting
- VPCS end devices

## Team

This project was completed by four students. Names and individual responsibilities are listed in [Team/TEAM_MEMBERS.md](Team/TEAM_MEMBERS.md).

## Course

**Course:** Computer Networks — Final Project  
**Faculty:** Faculty of Computers and Data Science, Alexandria University  
**Course instructor:** Dr. Emad Raouf

## Repository notes

- The GNS3 archive is included for download. The project may require a compatible GNS3 installation and locally available Cisco IOS images; router images are not included in this repository.
- Review router configuration files before publishing them. Do not commit passwords, enable secrets, private keys, or other credentials.
- Interface-level addressing, OSPF area mapping, and measured convergence results should be filled from the actual router configurations and test outputs rather than guessed from the diagram.