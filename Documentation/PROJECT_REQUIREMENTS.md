# Project Requirements and Design Overview

## Source of requirements

This document is based on the course handout **Practical Project: OSPF Routing Using GNS3 or EVE-NG**. The repository includes the GNS3 project archive and the completed topology screenshot.

## Required network topology

The handout requires:

1. At least nine routers.
2. One LAN connected to each router.
3. Three OSPF areas: Area 0 (the backbone), Area 1, and Area 2.
4. Three routers in each area.
5. A triangular connection between the three routers inside each area.

The triangular design is intended to provide alternative paths between routers, allowing OSPF convergence to be examined after a link failure.

### Topology evidence

The [topology screenshot](../full_topology.PNG.jpeg) shows the completed GNS3 layout, including router, switch, and VPCS nodes. The [GNS3 project archive](../NetworkGNS3Project.zip) is included in the repository.

The screenshot alone does not identify the exact OSPF area assigned to each router or the IP address on every interface. Those values must be transcribed from the project configuration or router CLI output.

## Required networking concepts

- OSPFv2 configuration.
- OSPF neighbor relationships.
- Single-area and multi-area OSPF configuration through ABRs.
- Routing-table and OSPF-metric analysis.
- Network connectivity and fault-recovery testing.
- Router ID assignment through Loopback interfaces.
- Reachability between all LAN networks.

## Addressing requirements

| Component | Required addressing |
|---|---|
| LANs | Nine LANs, one per router |
| LAN subnet range | `192.168.1.0/24` to `192.168.9.0/24` |
| WAN links | Point-to-point subnets using `/30` masks |
| Loopback/router IDs | `1.1.1.1`, `2.2.2.2`, ... `9.9.9.9` |

The handout allows the team to choose its own WAN `/30` subnet numbers. The actual link-to-subnet mapping belongs in [ADDRESSING_PLAN.md](ADDRESSING_PLAN.md) and should be copied from the final router configurations.

## Required command evidence

The handout specifically requests the output of:

```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

Save representative outputs or screenshots in this repository and explain what each output demonstrates.

## Link-failure question

The project asks: **In case of link failure, how does OSPF choose the alternative path?**

To answer this using the implemented lab, record the topology before and after a selected link failure, inspect the updated OSPF routes, and identify the alternate route shown by the routers. Include the actual command output and connectivity test in [VALIDATION_AND_TESTING.md](VALIDATION_AND_TESTING.md).

## Team and assessment

- Maximum team size: four students.
- The handout states that all team members may be asked about the project.
- The stated project evaluation is 10 marks.

## Implementation evidence status

| Evidence | Repository status |
|---|---|
| GNS3 project archive | Included at repository root |
| Topology screenshot | Included at repository root |
| Router configuration exports | Not yet added as separate text files |
| OSPF command outputs | Not yet documented |
| Ping and fault-recovery results | Not yet documented |

Only mark the remaining evidence complete after collecting it from the running GNS3 project.