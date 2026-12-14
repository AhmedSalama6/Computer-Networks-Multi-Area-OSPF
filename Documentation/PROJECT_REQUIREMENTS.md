# Project Requirements

Source: the course handout, *Practical Project: OSPF Routing Using GNS3 or EVE-NG*.

## Topology requirements
- At least 9 routers.
- Each router has its own LAN.
- Routers are distributed across three areas: A0 (backbone), A1, and A2.
- Each area contains three routers connected in triangular form.
- The triangular layout provides alternative paths for testing OSPF convergence after a link failure.

## Required concepts
- Configure OSPFv2.
- Understand OSPF neighbor relationships.
- Configure single-area and multi-area OSPF through ABRs.
- Analyze routing tables and OSPF metrics.
- Test network connectivity and fault recovery.
- Assign OSPF router IDs through Loopback interfaces.
- Ensure all LAN networks are reachable.

## IP addressing plan
- Nine LANs: one LAN per router.
- LAN address range: `192.168.1.0/24` through `192.168.9.0/24`.
- Use point-to-point `/30` networks between routers in the WAN.
- Use Loopback router IDs `1.1.1.1`, `2.2.2.2`, through `9.9.9.9`.

## Required command outputs
```text
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
show ip protocols
show ip ospf database
ping
```

## Fault-recovery question
Document how OSPF chooses an alternative path when a link fails.

## Team constraint
The handout allows a team of up to four students.