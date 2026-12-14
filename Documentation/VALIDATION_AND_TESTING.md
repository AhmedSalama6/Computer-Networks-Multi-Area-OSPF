# Validation and Testing

The course handout requires OSPF verification, end-to-end reachability, and a link-failure test. This document is a structured record of those checks. Results are marked **Pending** until actual command output or screenshots are added.

## 1. OSPF verification

| Objective | Command | Evidence / result |
|---|---|---|
| Verify OSPF neighbor relationships | `show ip ospf neighbor` | Pending — attach router output |
| Inspect OSPF-learned routes | `show ip route ospf` | Pending — attach router output |
| Check OSPF-enabled interfaces and areas | `show ip ospf interface brief` | Pending — attach router output |
| Verify OSPF process and advertised networks | `show ip protocols` | Pending — attach router output |
| Inspect the link-state database | `show ip ospf database` | Pending — attach router output |

## 2. LAN reachability

The handout requires all LAN networks to be reachable.

| Test | Source | Destination | Result | Evidence |
|---|---|---|---|---|
| Local LAN gateway | Each VPCS | Its default gateway | Pending | Add ping output |
| Inter-LAN connectivity | VPCS in one LAN | VPCS in another LAN | Pending | Add ping output |
| Cross-area connectivity | VPCS in one OSPF area | VPCS in another OSPF area | Pending | Add ping output |

Run and record representative ping tests. Include both successful tests and any failures that were investigated.

## 3. Link-failure and OSPF convergence

**Question from the assignment:** In case of link failure, how does OSPF choose the alternative path?

Use the redundant triangular links in the topology to examine how OSPF updates routes after a path becomes unavailable.

Record the test using the following sequence:

1. Capture the baseline neighbor table and OSPF routing table before the test.
2. Record which router-to-router link is being tested.
3. Capture the relevant neighbor and routing information after the link failure.
4. Identify the alternate route shown in the updated routing table.
5. Repeat the ping test after routing has converged and record the result.
6. Restore the link and capture the recovered neighbor and route state.

| Test detail | Observed value |
|---|---|
| Link selected for the test | Pending |
| Routers/interfaces involved | Pending |
| Route before failure | Pending |
| Route after convergence | Pending |
| Alternate path observed | Pending |
| Ping result after convergence | Pending |
| Recovery after restoring the link | Pending |

Do not enter an assumed convergence time or alternate path. Use the actual outputs from the running lab.

## 4. Evidence to add

- [ ] `show ip ospf neighbor` output.
- [ ] `show ip route ospf` output.
- [ ] `show ip ospf interface brief` output.
- [ ] `show ip protocols` output.
- [ ] `show ip ospf database` output.
- [ ] Successful ping output between LANs.
- [ ] Before-and-after evidence for a link-failure test.

Place screenshots or sanitized text outputs in this `Documentation/` folder and link them from the relevant sections above.