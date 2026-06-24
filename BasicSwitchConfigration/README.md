# 🔐 Switch Password Security Configuration

## Overview

This project demonstrates how to secure a Cisco switch using console, VTY, and enable secret passwords.

## Features

- Configure Enable Secret password.
- Configure Console password.
- Configure VTY (Telnet) password.
- Enable password encryption.
- Configure MOTD Banner.

## Configuration

```bash
hostname Demo

enable secret ********

service password-encryption

banner motd ^CHallo Eng:Ahmed :D^C

line con 0
 password ********
 login

line vty 0 4
 password ********
 login

line vty 5 15
 password ********
 login
```

## Concepts Used

### 1. Enable Secret
Used to protect privileged EXEC mode.

### 2. Console Password
Used to secure local access through the console port.

### 3. VTY Password
Used to secure remote access (Telnet).

### 4. Service Password Encryption
Encrypts passwords stored in the configuration file.

### 5. MOTD Banner
Displays a warning or welcome message before login.

## When to Use

- Basic switch security.
- CCNA labs.
- Educational purposes.
- Small LAN networks.

## Technologies

- Cisco Packet Tracer
- Cisco IOS
- Network Security Fundamentals

## Screenshot

Add your Switch Password Security Configuration screenshot here:

![ Switch Password Security Configuration Screenshot](Screen.png)
