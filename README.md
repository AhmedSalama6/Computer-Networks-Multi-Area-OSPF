# Computer Networks Final Project — Multi-Area OSPF with GNS3

A four-member team project completed for the **Computer Networks** course at the **Faculty of Computers and Data Science, Alexandria University**.

The project uses GNS3 to build a routed network intended for OSPFv2 configuration and multi-area routing study.

## Project files

- [GNS3 project archive](NetworkGNS3Project.zip)
- [Completed topology screenshot](full_topology.PNG.jpeg)
- [Verified topology inventory](Documentation/TOPOLOGY_INVENTORY.md)
- [Project requirements](Documentation/PROJECT_REQUIREMENTS.md)
- [IP addressing plan](Documentation/ADDRESSING_PLAN.md)
- [Validation and testing](Documentation/VALIDATION_AND_TESTING.md)
- [Team contributions](Team/TEAM_MEMBERS.md)

## Topology overview

The uploaded GNS3 project file contains **9 Cisco 7200 Dynamips routers, 10 Ethernet switches, 10 VPCS devices, and 33 links**. It contains three triangular router groups (R1–R2–R3, R4–R5–R6, and R7–R8–R9), interconnected by R3–R4 and R5–R7. There is also a shared Ethernet segment on Switch10 connected to R7, R8, and R9.

![Completed GNS3 topology](full_topology.PNG.jpeg)

See [TOPOLOGY_INVENTORY.md](Documentation/TOPOLOGY_INVENTORY.md) for the full interface-to-interface connection inventory.

## Assignment requirements

The course handout specifies:
- At least 9 routers and one LAN per router.
- Three OSPF areas: Area 0 (backbone), Area 1, and Area 2.
- Three routers per area, connected in triangular form.
- LAN networks from `192.168.1.0/24` through `192.168.9.0/24`.
- Point-to-point WAN links using `/30` subnets.
- Loopback router IDs from `1.1.1.1` through `9.9.9.9`.

**Important:** The ZIP contains the GNS3 topology definition, not the router startup/running configurations. Therefore, configured IP addresses, OSPF area membership, router IDs, and test results have not been inferred. See the documentation for what is verified and what remains to be collected.

## Verification commands

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

Actual command output and ping/failover results should be added after testing the running lab.

## Tools and technologies

- GNS3
- Cisco 7200 Dynamips routers
- OSPFv2 (assignment objective)
- IPv4 addressing and subnetting
- VPCS end devices

## Team

Four-member team project. Add names and actual contributions in [Team/TEAM_MEMBERS.md](Team/TEAM_MEMBERS.md).

## Course

**Course:** Computer Networks — Final Project  
**Faculty:** Faculty of Computers and Data Science, Alexandria University  
**Course instructor:** Dr. Emad Raouf

## Compatibility note

The project references the IOS image `c7200-adventerprisek9-mz.153-3.XB12-1.image`, which is not included in the archive. Each user must have legitimate access to a compatible image and configure it in GNS3 before opening/running the project.
