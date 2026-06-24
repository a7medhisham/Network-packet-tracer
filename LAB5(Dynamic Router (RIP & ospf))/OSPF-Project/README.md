# OSPF Routing Project

## Overview

This project demonstrates dynamic routing using OSPF (Open Shortest Path First).

## Topology

- Router0
- Router1
- LAN1 : 192.168.1.0/24
- LAN2 : 192.168.2.0/24
- Serial Network : 172.16.0.0/16

## OSPF Configuration

```bash
router ospf 1
network 192.168.1.0 0.0.0.255 area 1
network 172.16.0.0 0.0.255.255 area 1
```

## Advantages

- Fast convergence.
- Scalable.
- Supports hierarchical design.
- Widely used in enterprise networks.

## When to Use

- Medium and large networks.
- Enterprise environments.
- Networks requiring fast route updates.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- OSPF


## Screenshot

Add your OSPF screenshot here:

![ OSPF Screenshot](Screen.png)
