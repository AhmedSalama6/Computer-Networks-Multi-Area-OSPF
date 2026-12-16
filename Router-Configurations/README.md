# Router Configurations

The uploaded `NetworkGNS3Project.zip` contains the GNS3 project definition (`project.gns3`) but does not include router startup or running configuration files.

Add sanitized router configurations as `R1.txt` through `R9.txt` when exported from the running lab.

Useful commands to capture on each router:

```text
show running-config
show ip interface brief
show ip protocols
show ip ospf neighbor
show ip route
```

Before publishing, remove passwords, enable secrets, private keys, and other credentials. Preserve the actual interface addressing, Loopback settings, OSPF process settings, router IDs, and area assignments.
