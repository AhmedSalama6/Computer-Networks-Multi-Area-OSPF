# Computer Networks Final Project — Multi-Area OSPF with GNS3

A project completed for the **Computer Networks** course at the **Faculty of Computers and Data Science, Alexandria University**.

The project uses GNS3 and Cisco 7200 routers to build a multi-area OSPFv2 network.

## Project files

- [GNS3 project archive](NetworkGNS3Project.zip)
- [Completed topology screenshot](full_topology.PNG.jpeg)
- [Verified topology inventory](Documentation/TOPOLOGY_INVENTORY.md)
- [Network configuration summary](Documentation/NETWORK_CONFIGURATION_SUMMARY.md)
- [IP addressing plan](Documentation/ADDRESSING_PLAN.md)

## Topology overview

The GNS3 project contains **9 Cisco 7200 Dynamips routers, 10 Ethernet switches, 10 VPCS devices, and 33 links**. It contains three triangular router groups (R1–R2–R3, R4–R5–R6, and R7–R8–R9), interconnected by R3–R4 and R5–R7. The topology also includes a shared Ethernet segment on Switch10 connected to R7, R8, and R9.

![Completed GNS3 topology](full_topology.PNG.jpeg)

See [TOPOLOGY_INVENTORY.md](Documentation/TOPOLOGY_INVENTORY.md) for the interface-to-interface connection inventory.

## OSPF configuration overview

The supplied running configurations show OSPF process 1 on all nine routers, with Loopback0 router IDs from 1.1.1.1 through 9.9.9.9.

- **Area 1:** R1, R2, and R3.
- **Area 0 (backbone):** R3, R4, R5, R6, and R7 on their backbone-facing interfaces.
- **Area 2:** R7, R8, and R9.
- **ABRs:** R3 connects Area 1 to Area 0; R7 connects Area 0 to Area 2.

The [Network Configuration Summary](Documentation/NETWORK_CONFIGURATION_SUMMARY.md) documents router IDs, LAN addresses, WAN links, and configuration review findings.


## Verification commands

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

## Tools and technologies

- GNS3
- Cisco 7200 Dynamips routers (source: https://github.com/hegdepavankumar/Cisco-Images-for-GNS3-and-EVE-NG )
- OSPFv2
- IPv4 addressing and subnetting
- VPCS end devices


## Course

**Course:** Computer Networks — Final Project  
**Faculty:** Faculty of Computers and Data Science, Alexandria University  
**Course instructor:** Dr. Emad Raouf
