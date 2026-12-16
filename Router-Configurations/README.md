# Router Configuration Summary

The repository documents the important settings from the nine router running configurations supplied by the team. The complete CLI dumps are intentionally not reproduced here.

See [Network Configuration Summary](../Documentation/NETWORK_CONFIGURATION_SUMMARY.md) for:
- Loopback addresses and OSPF router IDs.
- OSPF process ID and area membership.
- LAN interface addresses.
- Router-to-router interface addressing.
- Configuration review notes, including an overlapping subnet.

The supplied PDF contains the full `show running-config` output for R1–R9, but it is not necessary to publish every default IOS setting. The repository focuses on the network design and the settings needed to understand and reproduce the lab.

Useful verification commands:

```text
show ip interface brief
show ip ospf interface brief
show ip ospf neighbor
show ip route ospf
show ip protocols
```
