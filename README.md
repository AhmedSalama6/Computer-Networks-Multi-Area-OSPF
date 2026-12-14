# Computer Networks Final Project — Multi-Area OSPF with GNS3

A team project completed as the final project for the **Computer Networks** course at the **Faculty of Computers and Data Science, Alexandria University**.

The project uses **GNS3** to design and configure a multi-area network using **OSPFv2**. The assignment specifies nine routers, one LAN per router, and three OSPF areas: Area 0 (backbone), Area 1, and Area 2.

> **Project status:** The topology screenshot is included in this repository. Router configuration exports, the complete GNS3 project archive, and verified command outputs can be added when prepared.

## Topology

**Topology screenshot:** The completed GNS3 topology is available in the project materials and should be added to `Topology/` as `full_topology.jpg`.

The assignment requires three areas with three routers in each area. Routers within each area are connected in a triangular arrangement to provide alternative paths for OSPF convergence testing.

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

The exact WAN subnet-to-link assignments and interface mappings should be documented from the final router configurations rather than inferred from the topology screenshot.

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

The assignment asks the team to capture and review the output of:

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

For fault-recovery testing, document the affected link, the alternative route selected by OSPF, and the connectivity result after convergence. Add actual command output or screenshots under `Documentation/` when available.

## Team

This is a **four-member team project**. See [Team Members](Team/TEAM_MEMBERS.md) for the editable contribution section.

## Tools and technologies

- GNS3
- Cisco IOS router images
- OSPFv2
- IPv4 addressing and subnetting

## Notes

- The GNS3 project archive and router configuration files are not included yet. Add the exported project and plain-text router configurations when ready.
- Do not commit passwords, enable secrets, private keys, or other credentials. Review configuration files before publishing them in this public repository.
- Large GNS3 project exports may be better shared as a GitHub Release asset or external download rather than committed directly to Git.

## Course

Computer Networks — Final Project  
Faculty of Computers and Data Science, Alexandria University  
Course instructor: Dr. Emad