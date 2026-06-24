# Static Routing Project

## Overview

This project demonstrates communication between two LANs using Static Routing in Cisco Packet Tracer.

## Topology

- Router1
- Router2
- LAN1 : 192.168.1.0/24
- LAN2 : 192.168.2.0/24
- Serial Network : 192.168.3.0/24

## Configuration

### Router1

```bash
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0

interface Serial0/0/0
 ip address 192.168.3.1 255.255.255.0
 clock rate 2000000

ip route 192.168.2.0 255.255.255.0 Serial0/0/0
```

### Router2

```bash
interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.0

interface Serial0/0/0
 ip address 192.168.3.2 255.255.255.0

ip route 192.168.1.0 255.255.255.0 Serial0/0/0
```

## How Static Routing Works

Static routes are manually configured by the administrator to define the path packets should follow to reach remote networks.

## Advantages

- Simple to configure.
- Provides full control over routing paths.
- Suitable for small networks.

## Disadvantages

- Difficult to manage in large networks.
- Requires manual updates if the topology changes.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Static Routing

## Screenshot

Add your Static Routing Project screenshot here:

![ Static Routing Project Screenshot](Screen.png)
