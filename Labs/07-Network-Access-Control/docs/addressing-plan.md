# Addressing Plan — Network Access Control

## 1. Overview

This document defines the IP addressing scheme and VLAN segmentation used in Lab 07 — Network Access Control.

The network uses a Router-on-a-Stick architecture, where a single physical router interface provides Layer 3 connectivity between multiple VLANs through IEEE 802.1Q subinterfaces.

All end devices use statically assigned IPv4 addresses.

## 2. VLAN and Subnet Allocation

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Prefix | Default Gateway |
|---:|---|---|---|---|---|
| 10 | USERS | 192.168.10.0 | 255.255.255.0 | /24 | 192.168.10.1 |
| 20 | ADMIN | 192.168.20.0 | 255.255.255.0 | /24 | 192.168.20.1 |
| 30 | SERVERS | 192.168.30.0 | 255.255.255.0 | /24 | 192.168.30.1 |
| 999 | NATIVE-BLACKHOLE | No IP network assigned | — | — | None |

Each production VLAN has its own IPv4 subnet. Communication between these subnets is handled by router R1.

VLAN 999 is reserved for the native VLAN on the trunk and unused switch ports. It does not require an IP address or default gateway.

## 3. Device IP Address Assignment

### 3.1. Router R1

R1 uses subinterfaces on its GigabitEthernet0/0 physical interface to provide inter-VLAN routing.

| Device | Interface | VLAN | IP Address | Subnet Mask |
|---|---|---:|---|---|
| R1 | G0/0 | — | No IP address | — |
| R1 | G0/0.10 | 10 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/0.20 | 20 | 192.168.20.1 | 255.255.255.0 |
| R1 | G0/0.30 | 30 | 192.168.30.1 | 255.255.255.0 |
| R1 | G0/0.999 | 999 | No IP address | — |

The G0/0.999 subinterface will use VLAN 999 as the native VLAN through IEEE 802.1Q encapsulation.

### 3.2. Switch S1

The Layer 2 switch uses a Switch Virtual Interface (SVI) for management.

| Device | Interface | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---:|---|---|---|
| S1 | VLAN 20 | 20 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |

The management interface allows authorized devices in the ADMIN network to manage the switch.

### 3.3. End Devices

| Device | Interface | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---:|---|---|---|
| PC-USER01 | FastEthernet0 | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-ADMIN01 | FastEthernet0 | 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| SRV-01 | FastEthernet0 | 30 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

All end devices are configured with static IPv4 addressing.

## 4. Network Connection Plan

| Source Device | Source Interface | Destination Device | Destination Interface | Connection Type |
|---|---|---|---|---|
| R1 | G0/0 | S1 | Gi0/1 | 802.1Q Trunk |
| S1 | Fa0/2 | PC-USER01 | FastEthernet0 | Access — VLAN 10 |
| S1 | Fa0/3 | PC-ADMIN01 | FastEthernet0 | Access — VLAN 20 |
| S1 | Fa0/4 | SRV-01 | FastEthernet0 | Access — VLAN 30 |

The trunk between R1 and S1 carries VLANs 10, 20, 30 and 999.

VLAN 999 is configured as the native VLAN on the trunk.

## 5. Subnet Details

| VLAN | Network Address | First Usable Address | Last Usable Address | Broadcast Address |
|---:|---|---|---|---|
| 10 | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.254 | 192.168.10.255 |
| 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.254 | 192.168.20.255 |
| 30 | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.254 | 192.168.30.255 |

Each /24 subnet provides 254 usable IPv4 host addresses.

## 6. DNS Addressing

The server SRV-01 will provide DNS services for the lab.

| Parameter | Value |
|---|---|
| DNS Server | 192.168.30.10 |
| DNS Record Type | A |
| Hostname | www.lab.local |
| Resolved Address | 192.168.30.10 |

PC-USER01 will use SRV-01 as its DNS server to resolve the internal hostname.

## 7. Addressing and Configuration Notes

- All production VLANs use separate /24 IPv4 subnets.
- R1 provides the default gateway for each production VLAN.
- Inter-VLAN routing is implemented using Router-on-a-Stick.
- R1 G0/0 is the physical trunk-facing interface and does not have an IP address.
- R1 subinterfaces use IEEE 802.1Q encapsulation.
- S1 uses VLAN 20 as its management VLAN.
- VLAN 999 is reserved for the native VLAN and unused switch ports.
- Unused switch ports are assigned to VLAN 999 and administratively disabled.
- Access Control Lists (ACLs) will later enforce the network access policy.

## 8. Scope

This addressing plan documents the intended IP addressing and network segmentation for Lab 07.

Router subinterfaces, end-device IP addresses and server services will be configured and verified during the implementation phase.

Any differences between the planned configuration and the final implementation must be documented.