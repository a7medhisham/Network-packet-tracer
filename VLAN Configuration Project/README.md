# 🌐 VLAN Configuration Project

## Overview

This project demonstrates VLAN configuration using Cisco Packet Tracer.

## Technologies Used

- Cisco Packet Tracer
- VLAN
- Trunking

## Devices

- 1 Switch
- 4 PCs

## VLANs

| VLAN ID | Department |
|----------|------------|
| 10 | HR |
| 20 | Sales |
| 30 | IT |
| 40 | Finance |

## Switch Configuration

```bash
hostname Switch

interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access

interface FastEthernet0/2
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/3
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/4
 switchport access vlan 40
 switchport mode access

interface FastEthernet0/5
 switchport mode trunk

interface Vlan99
 ip address 192.168.99.252 255.255.255.0
```

## Screenshot

Add your Vlan screenshot here:

![ Vlan Screenshot](Screen.png)