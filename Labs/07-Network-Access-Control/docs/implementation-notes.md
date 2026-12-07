# Implementation Notes — Network Access Control

## 1. Overview

This document describes the implementation of Lab 07 — Network Access Control using Cisco Packet Tracer.

The lab combines VLAN segmentation, IEEE 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, server services, and extended IPv4 Access Control Lists (ACLs).

The implementation follows these main stages:

1. Network topology design and physical connections.
2. Switch configuration and VLAN segmentation.
3. Router configuration and inter-VLAN routing.
4. End-device IPv4 configuration.
5. Internal server configuration.
6. Extended ACL implementation.
7. Connectivity and security verification.

## 2. Network Topology

The network consists of five devices:

| Device | Model | Hostname | Role |
|---|---|---|---|
| Router | Cisco 1941 | R1 | Inter-VLAN routing and access control |
| Switch | Cisco 2960-24TT | S1 | Layer 2 switching and VLAN management |
| PC | PC-PT | PC-USER01 | Standard user workstation |
| PC | PC-PT | PC-ADMIN01 | Administrative workstation |
| Server | Server-PT | SRV-01 | Internal network services |

### 2.1. Physical Connections

| Source Device | Source Interface | Destination Device | Destination Interface |
|---|---|---|---|
| R1 | GigabitEthernet0/0 | S1 | GigabitEthernet0/1 |
| S1 | FastEthernet0/2 | PC-USER01 | FastEthernet0 |
| S1 | FastEthernet0/3 | PC-ADMIN01 | FastEthernet0 |
| S1 | FastEthernet0/4 | SRV-01 | FastEthernet0 |

All connections use Copper Straight-Through cables.

The router-to-switch connection operates as an IEEE 802.1Q trunk.

## 3. Switch Implementation — S1

### 3.1. Basic Switch Configuration

The switch was assigned the hostname `S1`.

DNS lookup was disabled to prevent unnecessary lookup attempts when entering incorrect commands.

Configuration:

```cisco
hostname S1
no ip domain-lookup
```

### 3.2. VLAN Creation

Four VLANs were created to separate the network into logical segments.

| VLAN ID | Name | Purpose |
|---:|---|---|
| 10 | USERS | Standard user network |
| 20 | ADMIN | Administrative network |
| 30 | SERVERS | Server network |
| 999 | NATIVE-BLACKHOLE | Native VLAN and unused ports |

Configuration:

```cisco
vlan 10
 name USERS
exit

vlan 20
 name ADMIN
exit

vlan 30
 name SERVERS
exit

vlan 999
 name NATIVE-BLACKHOLE
exit
```

### 3.3. Access Port Configuration

The switch access ports were assigned to their corresponding VLANs.

**PC-USER01 — Fa0/2 — VLAN 10**

```cisco
interface fastEthernet 0/2
 description PC-USER01
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit
```

**PC-ADMIN01 — Fa0/3 — VLAN 20**

```cisco
interface fastEthernet 0/3
 description PC-ADMIN01
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit
```

**SRV-01 — Fa0/4 — VLAN 30**

```cisco
interface fastEthernet 0/4
 description SRV-01
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
exit
```

PortFast was enabled on the three access ports connected to end devices.

### 3.4. Trunk Configuration

The connection between S1 and R1 was configured as an 802.1Q trunk.

Switch interface: `GigabitEthernet0/1`

```cisco
interface gigabitEthernet 0/1
 description TRUNK-TO-R1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,999
 no shutdown
exit
```

VLAN 999 was selected as the native VLAN.

The trunk was restricted to VLANs 10, 20, 30 and 999.

### 3.5. Unused Port Security

Unused switch ports were assigned to VLAN 999 and administratively disabled.

```cisco
interface fastEthernet 0/1
 description UNUSED-PORT
 switchport mode access
 switchport access vlan 999
 shutdown
exit

interface range fastEthernet 0/5 - 24
 description UNUSED-PORT
 switchport mode access
 switchport access vlan 999
 shutdown
exit

interface gigabitEthernet 0/2
 description UNUSED-PORT
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```

This prevents unused access ports from remaining active unnecessarily.

### 3.6. Management SVI Configuration

A Switch Virtual Interface was configured on VLAN 20 to provide management connectivity.

```cisco
interface vlan 20
 description MANAGEMENT-SVI
 ip address 192.168.20.2 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.20.1
```

The switch management address is `192.168.20.2/24`, with R1's VLAN 20 interface as its default gateway.

## 4. Router Implementation — R1

### 4.1. Basic Router Configuration

The router hostname was changed to `R1`, and DNS lookup was disabled.

```cisco
hostname R1
no ip domain-lookup
```

### 4.2. Physical Interface Configuration

The physical interface connecting R1 to S1 was enabled.

```cisco
interface gigabitEthernet 0/0
 description TRUNK-TO-S1
 no ip address
 no shutdown
exit
```

The physical interface does not receive an IP address because routing is handled by its logical subinterfaces.

### 4.3. Router-on-a-Stick Configuration

Four logical subinterfaces were created on GigabitEthernet0/0.

**VLAN 10 — USERS**

```cisco
interface gigabitEthernet 0/0.10
 description VLAN10-USERS
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
```

**VLAN 20 — ADMIN**

```cisco
interface gigabitEthernet 0/0.20
 description VLAN20-ADMIN
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
```

**VLAN 30 — SERVERS**

```cisco
interface gigabitEthernet 0/0.30
 description VLAN30-SERVERS
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
exit
```

**VLAN 999 — NATIVE VLAN**

```cisco
interface gigabitEthernet 0/0.999
 description VLAN999-NATIVE
 encapsulation dot1Q 999 native
 no ip address
exit
```

Each production VLAN subinterface acts as the default gateway for its corresponding IPv4 network.

The native VLAN subinterface does not require an IP address.

## 5. End-Device IP Configuration

All end devices were configured with static IPv4 addresses.

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC-USER01 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-ADMIN01 | FastEthernet0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| SRV-01 | FastEthernet0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

The DNS server address configured on the end devices was:

`192.168.30.10`

SRV-01 provides the internal DNS service.

## 6. Server Implementation — SRV-01

The Server-PT device was configured with a static IPv4 address and used to provide internal network services.

### 6.1. DNS Service

DNS was enabled on SRV-01.

The following A record was created:

| Parameter | Value |
|---|---|
| Hostname | www.lab.local |
| Record Type | A |
| IPv4 Address | 192.168.30.10 |

This record allows clients to resolve the internal hostname to the server's IPv4 address.

### 6.2. HTTP and HTTPS Services

The HTTP and HTTPS services were enabled through the Packet Tracer server interface.

| Service | Protocol | Port | Status |
|---|---|---:|---|
| HTTP | TCP | 80 | Enabled |
| HTTPS | TCP | 443 | Enabled |

The default web page was customized to identify the lab and its internal server.

### 6.3. FTP Service

FTP was enabled on SRV-01.

A dedicated lab account was created for authentication and directory-listing tests.

The FTP service was kept enabled during the ACL implementation to ensure that access restrictions were enforced by the router rather than by disabling the service on the server.

FTP credentials are maintained separately and are not included in this documentation.

## 7. Access Control List Implementation

### 7.1. ACL Design

An extended named IPv4 ACL was created on R1.

**ACL Name:** `ACL_USERS_IN`

**Source Network:** `192.168.10.0/24`

**Protected Networks:**

- ADMIN: `192.168.20.0/24`
- SERVERS: `192.168.30.0/24`

**Protected Server:** `192.168.30.10`

### 7.2. ACL Configuration

The following configuration implements the access-control policy.

```cisco
ip access-list extended ACL_USERS_IN

remark PERMIT DNS UDP TO SRV-01
permit udp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq domain

remark PERMIT DNS TCP TO SRV-01
permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq domain

remark PERMIT HTTP TO SRV-01
permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq www

remark PERMIT HTTPS TO SRV-01
permit tcp 192.168.10.0 0.0.0.255 host 192.168.30.10 eq 443

remark DENY USERS TO ADMIN
deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

remark DENY OTHER USERS TRAFFIC TO SERVERS
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255

remark PERMIT USERS TO OTHER DESTINATIONS
permit ip 192.168.10.0 0.0.0.255 any
```

### 7.3. ACL Application

The ACL was applied inbound on R1's VLAN 10 subinterface.

```cisco
interface gigabitEthernet 0/0.10
 ip access-group ACL_USERS_IN in
exit
```

This placement filters traffic originating from the USERS network as it enters R1.

Traffic originating from VLAN 20 is not filtered by this specific ACL.

### 7.4. ACL Processing Logic

The ACL uses first-match processing.

The service-specific permit entries are placed before the broader deny statements.

This ensures that DNS, HTTP and HTTPS traffic can reach SRV-01 while other traffic from USERS to the SERVERS network is denied.

The final permit statement allows VLAN 10 traffic to destinations outside the two restricted internal networks.

It does not establish Internet connectivity by itself.

## 8. Configuration Verification

The following Cisco IOS commands were used to verify the implementation.

### S1 Verification

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show interfaces gigabitEthernet 0/1 switchport
show running-config
show startup-config
```

### R1 Verification

```cisco
show ip interface brief
show ip route
show access-lists ACL_USERS_IN
show ip interface gigabitEthernet 0/0.10
show running-config
show startup-config
```

### End-Device and Server Verification

Connectivity and service functionality were verified using:

- `ipconfig`
- `ping`
- `ping www.lab.local`
- Web browser access using HTTP and HTTPS.
- FTP connection, authentication and directory listing.

## 9. Configuration Persistence

After configuring S1 and R1, the running configurations were saved to startup configuration using:

```cisco
copy running-config startup-config
```

The Packet Tracer project was also saved to preserve the complete simulated network topology and device configurations.

The Packet Tracer project file is:

`network-access-control.pkt`

## 10. Implementation Notes and Limitations

- The lab was implemented in Cisco Packet Tracer using simulated Cisco devices.
- Router-on-a-Stick was used to provide inter-VLAN routing through one physical router interface.
- VLAN 999 was configured as the native VLAN on both ends of the trunk.
- The switch uses VLAN 20 for its management SVI.
- The ACL applies only to IPv4 traffic entering R1 through G0/0.10.
- Communication between devices within the same VLAN does not pass through this router ACL.
- The ADMIN network is not subject to the restrictions implemented by `ACL_USERS_IN`.
- No external router or Internet connection is included.
- The final permit rule and TCP DNS permit rule were configured but were not matched during the performed validation tests.

## 11. Conclusion

The implementation combines VLAN-based network segmentation, 802.1Q trunking, Router-on-a-Stick inter-VLAN routing and extended IPv4 ACLs.

The configuration provides controlled access from the USERS network to selected server services while restricting access to the ADMIN and SERVERS networks.

The implementation was verified through Cisco IOS inspection commands, end-device connectivity tests, server-service tests and ACL match counters.

The corresponding configurations, validation results and screenshots are maintained in the Lab 07 project directory.