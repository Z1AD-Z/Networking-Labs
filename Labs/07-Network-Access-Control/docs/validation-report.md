
# Validation Report — Network Access Control

## 1. Overview

This document records the implementation verification and functional testing performed in Lab 07 — Network Access Control.

The purpose of validation is to confirm that:

- Inter-VLAN routing operates correctly.
- Required server services are accessible.
- The extended ACL enforces the intended access-control policy.
- Unauthorized traffic from the USERS network is denied.
- Administrative access remains available.

All tests were conducted in Cisco Packet Tracer.

## 2. Infrastructure Verification

| Component | Verification | Result |
|---|---|---|
| S1 VLAN 10 — USERS | VLAN created and active | PASS |
| S1 VLAN 20 — ADMIN | VLAN created and active | PASS |
| S1 VLAN 30 — SERVERS | VLAN created and active | PASS |
| S1 VLAN 999 | Native and unused-port VLAN configured | PASS |
| S1 Gi0/1 | 802.1Q trunk operational | PASS |
| R1 subinterfaces | VLAN gateways operational | PASS |
| R1 routing table | Three connected networks installed | PASS |
| S1 management SVI | 192.168.20.2/24 operational | PASS |

## 3. Baseline Connectivity Tests

These tests were performed before applying the ACL to establish the initial network behavior.

| Source | Destination | Test | Result |
|---|---|---|---|
| PC-USER01 | 192.168.10.1 | Default gateway ping | PASS |
| PC-USER01 | SRV-01 | ICMP connectivity | PASS |
| PC-USER01 | www.lab.local | DNS resolution | PASS |
| PC-USER01 | SRV-01 | HTTP access | PASS |
| PC-USER01 | SRV-01 | HTTPS access | PASS |
| PC-USER01 | SRV-01 | FTP access | PASS |
| PC-ADMIN01 | 192.168.20.1 | Default gateway ping | PASS |
| PC-ADMIN01 | SRV-01 | ICMP connectivity | PASS |
| PC-ADMIN01 | www.lab.local | DNS resolution | PASS |
| PC-ADMIN01 | SRV-01 | FTP access | PASS |

The baseline tests confirmed that the network was operational before applying access restrictions.

## 4. ACL Implementation

**ACL Name:** ACL_USERS_IN

**Applied Interface:** GigabitEthernet0/0.10

**Direction:** Inbound

The ACL implements the following policy:

| Sequence | Source | Destination | Service | Action |
|---:|---|---|---|---|
| 1 | USERS | SRV-01 | UDP 53 | Permit |
| 2 | USERS | SRV-01 | TCP 53 | Permit |
| 3 | USERS | SRV-01 | TCP 80 | Permit |
| 4 | USERS | SRV-01 | TCP 443 | Permit |
| 5 | USERS | ADMIN | All IP traffic | Deny |
| 6 | USERS | SERVERS | Remaining IP traffic | Deny |
| 7 | USERS | Other destinations | All IP traffic | Permit |

The ACL was successfully applied inbound on R1 G0/0.10.

## 5. Post-Implementation Security Tests

The following tests were performed after activating the ACL.

| Source | Destination | Test | Expected Result | Actual Result |
|---|---|---|---|---|
| PC-USER01 | SRV-01 | DNS resolution | Permit | PASS |
| PC-USER01 | SRV-01 | HTTP access | Permit | PASS |
| PC-USER01 | SRV-01 | HTTPS access | Permit | PASS |
| PC-USER01 | SRV-01 | FTP access | Deny | PASS |
| PC-USER01 | SRV-01 | ICMP ping | Deny | PASS |
| PC-USER01 | PC-ADMIN01 | ICMP ping | Deny | PASS |
| PC-ADMIN01 | SRV-01 | ICMP ping | Permit | PASS |
| PC-ADMIN01 | SRV-01 | FTP access | Permit | PASS |
| PC-ADMIN01 | SRV-01 | FTP directory listing | Permit | PASS |

All tested access-control requirements behaved as expected.

## 6. ACL Match Counter Verification

The command `show access-lists ACL_USERS_IN` was used to inspect the ACL match counters after testing.

Observed results:

| ACL Entry | Match Count |
|---|---:|
| Permit UDP DNS | 6 |
| Permit TCP DNS | 0 |
| Permit HTTP | 5 |
| Permit HTTPS | 25 |
| Deny USERS to ADMIN | 4 |
| Deny USERS to SERVERS | 16 |
| Permit USERS to Any | 0 |

The counters demonstrate that the DNS, HTTP and HTTPS permit rules were matched, while the deny rules processed unauthorized traffic.

The TCP DNS and final permit entries were not matched during the performed tests. This does not indicate a failure.

## 7. Evidence

The screenshots associated with validation are stored in the `screenshots/` directory.

Evidence includes:

- Switch VLAN and trunk verification.
- Router interface and routing-table verification.
- End-device IP configuration.
- DNS, HTTP and HTTPS functionality.
- Baseline FTP connectivity.
- Post-ACL permitted and denied traffic.
- ACL interface application and match counters.

## 8. Conclusion

The Network Access Control implementation was successfully validated in Cisco Packet Tracer.

Inter-VLAN routing operates correctly, and the required DNS, HTTP and HTTPS services remain accessible to users.

The extended named ACL successfully restricts unauthorized traffic originating from VLAN 10 while preserving the expected administrative access from VLAN 20.

The observed ACL match counters provide additional evidence that the configured permit and deny rules processed the tested traffic.

The lab demonstrates the use of VLAN segmentation, Router-on-a-Stick inter-VLAN routing and extended IPv4 ACLs to enforce a basic network access-control policy.
