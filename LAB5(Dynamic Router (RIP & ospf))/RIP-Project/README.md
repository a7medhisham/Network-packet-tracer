# RIP Routing Project

## Overview

This project demonstrates dynamic routing using RIP Version 2.

## Topology

- Router0
- Router1
- LAN1 : 192.168.1.0/24
- LAN2 : 192.168.2.0/24
- Serial Network : 172.16.0.0/16

## RIP Configuration

```bash
router rip
version 2
network 172.16.0.0
network 192.168.1.0
network 192.168.2.0
```

## Advantages

- Simple configuration.
- Suitable for small networks.
- Easy to understand.

## Disadvantages

- Maximum hop count is 15.
- Slow convergence.

## When to Use

- Small networks.
- Educational and CCNA labs.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- RIP Version 2

## Author

Ahmed Hisham

## Screenshot

Add your RIP screenshot here:

![ RIP Screenshot](Screen.png)
