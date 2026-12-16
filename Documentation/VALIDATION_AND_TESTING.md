# Validation and Testing

This document distinguishes configuration evidence from live operational test results. The router running configurations supplied in `config.pdf` show configured settings, but do not prove that OSPF neighbors are established or that end-to-end traffic succeeds.

## 1. Configuration facts

- OSPF process ID 1 is configured on R1–R9.
- Router IDs use Loopback0 addresses 1.1.1.1 through 9.9.9.9.
- Area 1 contains R1 and R2, with R3 also participating in Area 1.
- Area 0 contains R4, R5, and R6, with R3 and R7 providing backbone-facing interfaces.
- Area 2 contains R8 and R9, with R7 also participating in Area 2.
- R3 and R7 are configured as ABRs.

See [NETWORK_CONFIGURATION_SUMMARY.md](NETWORK_CONFIGURATION_SUMMARY.md) for router and link addressing details.

## 2. Configuration items to review

| Item | Finding from supplied configurations | Status |
|---|---|---|
| LAN subnet masks | LAN-facing interfaces use /25, while the handout specifies /24 LANs | Review against course requirement |
| R4–R6 transit link | Uses 192.168.2.10/24 and 192.168.2.11/24 rather than /30 | Review |
| Address overlap | R4–R6 192.168.2.0/24 overlaps R2 LAN 192.168.2.0/25 and R2–R3 192.168.2.128/30 | Must correct |
| Switch10 | Connected router interfaces are shutdown and have no IP addresses | Not configured for operation |
| OSPF adjacency state | Not shown by running-config output | Requires live verification |

## 3. OSPF verification

Run these commands on the routers and save representative outputs:

| Objective | Command | Result |
|---|---|---|
| Verify OSPF neighbor relationships | `show ip ospf neighbor` | Pending live output |
| Inspect OSPF-learned routes | `show ip route ospf` | Pending live output |
| Check OSPF interfaces and areas | `show ip ospf interface brief` | Pending live output |
| Verify OSPF process and advertised networks | `show ip protocols` | Pending live output |
| Inspect link-state database | `show ip ospf database` | Pending live output |

## 4. LAN reachability

The router configurations identify LAN interface addresses, but do not include VPCS IP addresses or ping results.

| Test | Source | Destination | Result |
|---|---|---|---|
| Gateway reachability | Each VPCS | Its configured default gateway | Pending |
| Inter-LAN connectivity | VPCS in one LAN | VPCS in another LAN | Pending |
| Cross-area connectivity | VPCS in one OSPF area | VPCS in another OSPF area | Pending |

## 5. Link-failure and OSPF convergence

**Assignment question:** In case of link failure, how does OSPF choose the alternative path?

Use a redundant router link in one of the triangular groups to perform a controlled test. Capture the routing table and neighbor state before and after the link failure, identify the alternate route selected by OSPF, and test connectivity after convergence. Restore the link and record the recovered state.

| Test detail | Observed value |
|---|---|
| Link selected | Pending |
| Routers/interfaces involved | Pending |
| Route before failure | Pending |
| Route after convergence | Pending |
| Alternate path observed | Pending |
| Ping after convergence | Pending |
| State after link restoration | Pending |

Do not report a convergence time, successful ping, or alternate path until it has been observed in the running lab.

## 6. Evidence checklist

- [ ] OSPF neighbor output from relevant routers.
- [ ] OSPF routing table output.
- [ ] OSPF interface and process output.
- [ ] OSPF database output.
- [ ] VPCS addressing and successful gateway pings.
- [ ] Successful inter-LAN ping tests.
- [ ] Before-and-after evidence for a link-failure test.
