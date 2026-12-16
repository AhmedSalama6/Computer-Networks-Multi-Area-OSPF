# GNS3 Topology Inventory

Extracted from `networkFinalproject/project.gns3` in the uploaded `NetworkGNS3Project.zip`. This documents the saved topology structure, not live router configuration.

## Device inventory

| Device | Count | Names |
|---|---:|---|
| Dynamips Cisco 7200 routers | 9 | R1–R9 |
| Ethernet switches | 10 | Switch1–Switch10 |
| VPCS end devices | 10 | PC1–PC10 |
| Links | 33 | — |

All nine routers are configured as Dynamips devices using the Cisco 7200 platform. The project references IOS image `c7200-adventerprisek9-mz.153-3.XB12-1.image`; the image itself is not included in the ZIP.

## Router-to-router links

| Router A | Interface | Router B | Interface |
|---|---|---|---|
| R1 | FastEthernet0/0 | R3 | FastEthernet0/0 |
| R2 | FastEthernet0/0 | R3 | FastEthernet1/0 |
| R1 | FastEthernet1/0 | R2 | FastEthernet1/0 |
| R3 | FastEthernet1/1 | R4 | FastEthernet0/0 |
| R4 | FastEthernet1/0 | R5 | FastEthernet0/0 |
| R5 | FastEthernet1/0 | R6 | FastEthernet0/0 |
| R4 | FastEthernet1/1 | R6 | FastEthernet1/0 |
| R5 | FastEthernet1/1 | R7 | FastEthernet0/0 |
| R7 | FastEthernet1/0 | R8 | FastEthernet0/0 |
| R8 | FastEthernet1/0 | R9 | FastEthernet0/0 |
| R7 | FastEthernet1/1 | R9 | FastEthernet1/0 |

These links form three triangular groups: R1–R2–R3, R4–R5–R6, and R7–R8–R9. The groups are interconnected by R3–R4 and R5–R7.

## Router-to-access-switch connections

| Router | Router interface | Switch | Switch port |
|---|---|---|---|
| R1 | FastEthernet1/1 | Switch1 | Ethernet0 |
| R2 | FastEthernet1/1 | Switch2 | Ethernet0 |
| R3 | FastEthernet2/0 | Switch3 | Ethernet0 |
| R4 | FastEthernet2/0 | Switch4 | Ethernet0 |
| R5 | FastEthernet2/0 | Switch5 | Ethernet0 |
| R6 | FastEthernet1/1 | Switch6 | Ethernet0 |
| R7 | Adapter 2 / port 0 (label `2/0`) | Switch7 | Port 0 |
| R8 | FastEthernet1/1 | Switch8 | Ethernet0 |
| R9 | FastEthernet1/1 | Switch9 | Ethernet0 |

## VPCS connections

| VPCS | Switch | Switch port |
|---|---|---|
| PC1 | Switch1 | Ethernet1 |
| PC2 | Switch2 | Ethernet1 |
| PC3 | Switch3 | Ethernet1 |
| PC4 | Switch4 | Ethernet1 |
| PC5 | Switch5 | Ethernet1 |
| PC6 | Switch6 | Ethernet1 |
| PC7 | Switch7 | Port 1 |
| PC8 | Switch8 | Ethernet1 |
| PC9 | Switch9 | Ethernet1 |
| PC10 | Switch9 | Ethernet2 |

## Additional shared segment: Switch10

| Router | Router interface | Switch10 port |
|---|---|---|
| R8 | FastEthernet2/0 | Ethernet0 |
| R9 | FastEthernet2/0 | Ethernet1 |
| R7 | FastEthernet2/1 | Ethernet2 |

Switch10 is a shared Ethernet segment connected to R7, R8, and R9. Its IP subnet and intended role are not specified in the archive.

## Not available in this archive

The ZIP contains the GNS3 project definition and a short README only. It does not contain router startup/running configurations or CLI output. Therefore, it cannot establish interface IP addresses, subnet masks, PC addresses/default gateways, OSPF process IDs, router IDs, area assignments, neighbor states, learned routes, metrics, ping results, or convergence results.

Use exported router configurations and live CLI output to complete those details. Physical links in the topology do not prove that OSPF is configured or operational.
