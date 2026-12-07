# Security Policy — Network Access Control

## 1. Overview

This document defines the network access-control policy implemented in Lab 07 — Network Access Control.

The objective is to enforce controlled communication between the USERS, ADMIN and SERVERS VLANs using an extended Access Control List (ACL) on router R1.

The policy follows the principle of restricting unnecessary access while allowing explicitly required services.

## 2. Network Segmentation

| VLAN | Name | Network | Purpose |
|---:|---|---|---|
| 10 | USERS | 192.168.10.0/24 | Standard user devices |
| 20 | ADMIN | 192.168.20.0/24 | Administrative devices |
| 30 | SERVERS | 192.168.30.0/24 | Internal servers |

The server SRV-01 uses the address 192.168.30.10 and provides DNS, HTTP, HTTPS and FTP services.

## 3. Access-Control Policy

### 3.1. USERS VLAN

Devices in VLAN 10 are subject to the following restrictions:

| Destination | Protocol | Port | Action |
|---|---|---:|---|
| SRV-01 (192.168.30.10) | UDP | 53 | Permit |
| SRV-01 (192.168.30.10) | TCP | 53 | Permit |
| SRV-01 (192.168.30.10) | TCP | 80 | Permit |
| SRV-01 (192.168.30.10) | TCP | 443 | Permit |
| ADMIN network (192.168.20.0/24) | Any IP | Any | Deny |
| SERVERS network (192.168.30.0/24) | All other IP traffic | Any | Deny |
| Other destinations | Any IP | Any | Permit |

The permitted services allow users to resolve internal hostnames and access the internal website over HTTP and HTTPS.

Other traffic directed to the server network is denied, including FTP and ICMP traffic.

### 3.2. ADMIN VLAN

Devices in VLAN 20 are permitted to communicate with internal networks without the restrictions applied to VLAN 10.

This allows administrators to access server services, including FTP, for administrative and testing purposes.

The ACL implemented in this lab is applied only to traffic entering R1 from VLAN 10.

### 3.3. SERVERS VLAN

SRV-01 provides the following internal services:

| Service | Protocol | Port |
|---|---|---:|
| DNS | UDP/TCP | 53 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| FTP control | TCP | 21 |

Access to these services is controlled according to the source VLAN and the rules defined above.

## 4. ACL Implementation

The policy will be implemented using an extended named ACL:

`ACL_USERS_IN`

The ACL will be applied inbound on router subinterface:

`GigabitEthernet0/0.10`

This placement filters traffic originating from VLAN 10 as it enters the router.

### ACL Processing Order

The ACL will process traffic in the following logical order:

1. Permit UDP DNS requests from USERS to SRV-01.
2. Permit TCP DNS requests from USERS to SRV-01.
3. Permit HTTP traffic from USERS to SRV-01.
4. Permit HTTPS traffic from USERS to SRV-01.
5. Deny traffic from USERS to the ADMIN network.
6. Deny all remaining IP traffic from USERS to the SERVERS network.
7. Permit other IP traffic originating from USERS.

The order is important because Cisco IOS evaluates ACL entries sequentially and stops at the first matching rule.

## 5. Security Validation

The following tests will be performed after implementing the ACL.

| Source | Destination | Test | Expected Result |
|---|---|---|---|
| PC-USER01 | SRV-01 | DNS resolution | Permit |
| PC-USER01 | SRV-01 | HTTP access | Permit |
| PC-USER01 | SRV-01 | HTTPS access | Permit |
| PC-USER01 | SRV-01 | FTP access | Deny |
| PC-USER01 | SRV-01 | ICMP ping | Deny |
| PC-USER01 | PC-ADMIN01 | ICMP ping | Deny |
| PC-ADMIN01 | SRV-01 | ICMP ping | Permit |
| PC-ADMIN01 | SRV-01 | FTP access | Permit |

The tests will compare the resulting behavior with the baseline connectivity results collected before ACL implementation.

## 6. Security Considerations

- The ACL follows a least-privilege approach by allowing only the required services from VLAN 10 to SRV-01.
- DNS traffic is permitted over both UDP and TCP.
- HTTP and HTTPS are explicitly permitted.
- FTP access from the USERS network is denied.
- Communication from USERS to the ADMIN network is denied.
- Other traffic directed to the SERVERS network is denied.
- ADMIN traffic is not filtered by this inbound ACL.
- The final `permit ip` statement allows other destinations, but does not provide Internet connectivity by itself.
- ACL counters will be inspected to verify which rules match during testing.

## 7. Scope and Limitations

This policy is implemented in a controlled Cisco Packet Tracer environment.

The ACL controls IPv4 traffic entering R1 from VLAN 10. It does not filter traffic between devices communicating directly within the same VLAN.

The ADMIN network is trusted by this lab's policy and is not subject to the restrictions imposed on USERS.

The project focuses on network access control using extended IPv4 ACLs and does not implement a complete enterprise firewall policy.