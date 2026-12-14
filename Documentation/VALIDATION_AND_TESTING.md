# Validation and Testing

Record real output from the completed GNS3 lab. Do not mark a test as passed until it has been run.

## OSPF checks

| Check | Command | Result / evidence |
|---|---|---|
| OSPF neighbors | `show ip ospf neighbor` | Pending |
| OSPF routes | `show ip route ospf` | Pending |
| OSPF interfaces | `show ip ospf interface brief` | Pending |
| OSPF process and networks | `show ip protocols` | Pending |
| OSPF link-state database | `show ip ospf database` | Pending |

## Connectivity
- [ ] Verify each PC can reach its default gateway.
- [ ] Verify reachability between LANs in different OSPF areas.
- [ ] Record representative successful ping outputs.
- [ ] Record and investigate any unreachable destinations.

## Link-failure and convergence test
1. Record the normal neighbor and route state before the test.
2. Identify and document the link selected for the test.
3. Record the routing state after the link becomes unavailable.
4. Identify the alternative path selected by OSPF from the actual routing output.
5. Test connectivity after convergence and record the result.
6. Restore the link and document the recovered state.

| Evidence | Details |
|---|---|
| Failed link | TBD |
| Affected routers | TBD |
| Alternative route observed | TBD |
| Connectivity after convergence | TBD |
| Screenshots / command output | Add evidence files to this folder |