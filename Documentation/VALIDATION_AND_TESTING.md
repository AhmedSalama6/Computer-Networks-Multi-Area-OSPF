# Validation and Testing

The course handout requires OSPF verification, end-to-end reachability, and link-failure testing. The uploaded GNS3 ZIP contains the saved topology definition, but no router configurations or captured CLI output. Test results therefore remain pending.

## Topology inspection

Verified from the GNS3 project file: 9 Dynamips routers, 10 Ethernet switches, 10 VPCS devices, and 33 links. See [TOPOLOGY_INVENTORY.md](TOPOLOGY_INVENTORY.md).

## OSPF verification

| Objective | Command | Result |
|---|---|---|
| Verify OSPF neighbors | `show ip ospf neighbor` | Not verifiable from archive; capture from routers |
| Inspect OSPF-learned routes | `show ip route ospf` | Not verifiable from archive; capture from routers |
| Check OSPF interfaces and areas | `show ip ospf interface brief` | Not verifiable from archive; capture from routers |
| Verify OSPF process/networks | `show ip protocols` | Not verifiable from archive; capture from routers |
| Inspect link-state database | `show ip ospf database` | Not verifiable from archive; capture from routers |

## LAN reachability

| Test | Source | Destination | Result |
|---|---|---|---|
| Gateway reachability | Each VPCS | Its default gateway | Pending |
| Inter-LAN connectivity | VPCS in one LAN | VPCS in another LAN | Pending |
| Cross-area connectivity | VPCS in one area | VPCS in another area | Pending; confirm OSPF areas first |

The topology file identifies VPCS cabling but does not include VPCS IP settings or ping results.

## Link failure and OSPF convergence

**Assignment question:** In case of link failure, how does OSPF choose the alternative path?

The physical topology contains three router triangles: R1–R2–R3, R4–R5–R6, and R7–R8–R9. These provide redundant physical paths suitable for a convergence test. The topology file alone does not prove OSPF is configured or that alternate routes are installed.

Record the test:

1. Capture baseline OSPF neighbor and routing tables.
2. Record the router-to-router link selected for the test.
3. Capture neighbor and route information after the link failure.
4. Identify the alternate route from the updated routing table.
5. Test connectivity after OSPF converges.
6. Restore the link and record the recovered state.

| Test detail | Observed value |
|---|---|
| Link selected | Pending |
| Routers/interfaces involved | Pending |
| Route before failure | Pending |
| Route after convergence | Pending |
| Alternate path observed | Pending |
| Ping after convergence | Pending |
| State after link restoration | Pending |

Do not enter assumed convergence times, metrics, or alternate paths. Record actual router output.

## Evidence checklist

- [ ] `show ip ospf neighbor` output.
- [ ] `show ip route ospf` output.
- [ ] `show ip ospf interface brief` output.
- [ ] `show ip protocols` output.
- [ ] `show ip ospf database` output.
- [ ] VPCS addressing and successful gateway pings.
- [ ] Successful inter-LAN ping tests.
- [ ] Before-and-after evidence for a link-failure test.
