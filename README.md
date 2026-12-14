# Computer Networks Final Project — Multi-Area OSPF with GNS3

A team project completed as the final project for the **Computer Networks** course at the **Faculty of Computers and Data Science, Alexandria University**.

The project uses **GNS3** to design and configure a multi-area network using **OSPFv2**. Nine routers, one LAN per router, and three OSPF areas: Area 0 (backbone), Area 1, and Area 2.

> **Project status:** The topology screenshot is included in this repository, the complete GNS3 project archive, and command outputs.

## Topology

**Topology screenshot:** The completed GNS3 topology is available in the project materials.

Routers within each area are connected in a triangular arrangement to provide alternative paths for OSPF convergence testing.

## Project objectives

- Configure OSPFv2.
- Understand and verify OSPF neighbor relationships.
- Configure single-area and multi-area OSPF using Area Border Routers (ABRs).
- Assign OSPF router IDs through Loopback interfaces.
- Analyze routing tables and OSPF metrics.
- Verify reachability between all LAN networks.
- Test network connectivity and observe OSPF recovery after a link failure.

## Addressing requirements

| Network component | Assignment requirement |
|---|---|
| LANs | 9 LANs, one per router |
| LAN address range | `192.168.1.0/24` through `192.168.9.0/24` |
| WAN links | Point-to-point subnets using `/30` |
| Router IDs | Loopback addresses from `1.1.1.1` through `9.9.9.9` |
| OSPF areas | Area 0 (backbone), Area 1, and Area 2 |
| Routers per area | 3 |

## Repository layout

```text
.
├── README.md
├── Topology/
│   └── full_topology.jpg
├── Router-Configurations/
│   └── (add R1.txt ... R9.txt)
├── Documentation/
│   ├── PROJECT_REQUIREMENTS.md
│   ├── ADDRESSING_PLAN.md
│   └── VALIDATION_AND_TESTING.md
└── Team/
    └── TEAM_MEMBERS.md
```

## Verification commands

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

For fault-recovery testing, document the affected link, the alternative route selected by OSPF, and the connectivity result after convergence. Add actual command output or screenshots under `Documentation/`.

## Tools and technologies

- GNS3
- Cisco IOS router images
- OSPFv2
- IPv4 addressing and subnetting

## Notes

- Large GNS3 project exports may be better shared as a GitHub Release asset or external download rather than committed directly to Git.

## Course

Computer Networks — Final Project  
Faculty of Computers and Data Science, Alexandria University  
Course instructor: Dr. Emad Raouf
