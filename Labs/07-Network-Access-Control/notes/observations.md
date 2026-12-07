# Lab Observations — Network Access Control

## 1. Overview

This document records the technical observations and implementation notes collected during Lab 07 — Network Access Control.

It describes relevant behaviors observed during network configuration, VLAN implementation, inter-VLAN routing, server configuration, connectivity testing, and Access Control List (ACL) validation.

These observations provide additional context for understanding the implementation and troubleshooting process.

## 2. Network Infrastructure Observations

### 2.1. VLAN Creation and Port Assignment

Four VLANs were created on switch S1:

- VLAN 10 — USERS
- VLAN 20 — ADMIN
- VLAN 30 — SERVERS
- VLAN 999 — NATIVE-BLACKHOLE

The three connected end devices were assigned to their respective access VLANs.

The unused switch ports were assigned to VLAN 999 and administratively disabled.

**Observation:**

Newly created VLANs initially appeared without assigned ports. This was expected because VLAN creation and switch-port assignment are separate configuration operations.

### 2.2. Trunk Configuration

The connection between S1 GigabitEthernet0/1 and R1 GigabitEthernet0/0 was configured as an IEEE 802.1Q trunk.

The trunk carries VLANs 10, 20, 30 and 999, with VLAN 999 designated as the native VLAN.

**Observation:**

The command `show interfaces trunk` initially returned no operational trunk information because R1 had not yet been configured.

After activating R1's physical interface and configuring the router subinterfaces, the trunk became operational.

The final verification showed:

- Interface: GigabitEthernet0/1
- Status: trunking
- Encapsulation: 802.1Q
- Native VLAN: 999
- Allowed VLANs: 10, 20, 30, 999

This demonstrated that both ends of the trunk were configured consistently.

### 2.3. Switch Management Interface

The management SVI was configured on VLAN 20 with the address:

`192.168.20.2/24`

The default gateway was configured as:

`192.168.20.1`

**Observation:**

The VLAN 20 interface reached the `up/up` state because VLAN 20 had an active port connected to PC-ADMIN01.

The switch management interface therefore became operational without requiring a separate physical management connection.

## 3. Router Configuration Observations

### 3.1. Router-on-a-Stick

Router R1 was configured with four logical subinterfaces on its physical GigabitEthernet0/0 interface.

| Subinterface | VLAN | IP Address |
|---|---:|---|
| G0/0.10 | 10 | 192.168.10.1/24 |
| G0/0.20 | 20 | 192.168.20.1/24 |
| G0/0.30 | 30 | 192.168.30.1/24 |
| G0/0.999 | 999 | No IP address |

IEEE 802.1Q encapsulation was configured on every subinterface.

**Observation:**

The physical interface G0/0 does not require an IP address because Layer 3 addressing is assigned to the logical subinterfaces.

The native VLAN subinterface G0/0.999 was configured using the `native` keyword and without an IP address.

All four subinterfaces reached the `up/up` state after the physical connection became operational.

### 3.2. Routing Table

The command `show ip route` displayed three directly connected production networks.

| Network | Connected Interface |
|---|---|
| 192.168.10.0/24 | G0/0.10 |
| 192.168.20.0/24 | G0/0.20 |
| 192.168.30.0/24 | G0/0.30 |

**Observation:**

Cisco IOS automatically installed connected (`C`) and local (`L`) routes for the configured interfaces.

The message `Gateway of last resort is not set` was expected because the topology does not include an upstream router or Internet connection.

## 4. End-Device and Server Observations

### 4.1. Static IP Addressing

All three end devices were configured with static IPv4 addresses.

| Device | IPv4 Address | Default Gateway |
|---|---|---|
| PC-USER01 | 192.168.10.10 | 192.168.10.1 |
| PC-ADMIN01 | 192.168.20.10 | 192.168.20.1 |
| SRV-01 | 192.168.30.10 | 192.168.30.1 |

All devices use the subnet mask `255.255.255.0`.

### 4.2. DNS Configuration

SRV-01 was configured as the internal DNS server.

The following A record was created:

- Hostname: `www.lab.local`
- Address: `192.168.30.10`

**Observation:**

Both PC-USER01 and PC-ADMIN01 successfully resolved `www.lab.local` to `192.168.30.10`.

The DNS resolution tests were successful before and after applying the ACL.

### 4.3. Server Services

The following services were enabled on SRV-01:

| Service | Protocol | Port |
|---|---|---:|
| DNS | UDP/TCP | 53 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| FTP | TCP | 21 (control connection) |

An FTP account named `labuser` was created for the connectivity and access-control tests.

**Observation:**

HTTP and HTTPS services were accessible through the Packet Tracer web browser before and after applying the ACL.

FTP authentication and directory listing also worked successfully before applying the ACL.

## 5. Connectivity Testing Observations

### 5.1. Initial Ping Results

During the initial connectivity tests, the first ping from PC-USER01 to SRV-01 experienced one timeout.

A subsequent ping completed successfully with zero packet loss.

**Observation:**

This behavior was consistent with an initial ARP resolution delay. The subsequent successful test confirmed that inter-VLAN connectivity was working.

PC-ADMIN01 also successfully communicated with its default gateway and SRV-01.

### 5.2. Baseline FTP Access

Before implementing the ACL, both PC-USER01 and PC-ADMIN01 successfully:

- Connected to the FTP server.
- Authenticated using the lab account.
- Listed the contents of the FTP directory.

**Observation:**

The baseline tests demonstrated that FTP access was initially available from both internal networks.

These results provided a comparison point for the post-ACL tests.

## 6. ACL Implementation Observations

### 6.1. ACL Processing Order

An extended named ACL called `ACL_USERS_IN` was created on R1.

It was applied inbound on:

`GigabitEthernet0/0.10`

The ACL contains seven entries:

1. Permit UDP DNS traffic from USERS to SRV-01.
2. Permit TCP DNS traffic from USERS to SRV-01.
3. Permit HTTP traffic from USERS to SRV-01.
4. Permit HTTPS traffic from USERS to SRV-01.
5. Deny traffic from USERS to ADMIN.
6. Deny remaining traffic from USERS to SERVERS.
7. Permit traffic from USERS to other destinations.

**Observation:**

The order of the ACL entries is essential because Cisco IOS evaluates access-control rules sequentially and applies the first matching entry.

The service-specific permit entries must therefore appear before the broader deny rules.

### 6.2. ACL Application

The command `show ip interface gigabitEthernet 0/0.10` confirmed:

`Inbound access list is ACL_USERS_IN`

**Observation:**

The ACL was attached to the intended subinterface and inbound direction.

This means that traffic originating from VLAN 10 is inspected before being routed to another network.

Traffic originating from VLAN 20 does not enter R1 through this interface and is therefore not filtered by this particular ACL.

### 6.3. Access-Control Behavior

After applying the ACL, the following behavior was observed:

- DNS resolution from PC-USER01 continued to work.
- HTTP access from PC-USER01 continued to work.
- HTTPS access from PC-USER01 continued to work.
- FTP access from PC-USER01 was blocked.
- ICMP traffic from PC-USER01 to SRV-01 was blocked.
- Communication from PC-USER01 to PC-ADMIN01 was blocked.
- PC-ADMIN01 retained connectivity to SRV-01.
- PC-ADMIN01 retained FTP access and directory-listing functionality.

**Observation:**

The results demonstrated that the ACL restricted traffic according to the source network while preserving the explicitly permitted services.

## 7. ACL Match Counter Observations

After performing the security tests, the command `show access-lists ACL_USERS_IN` displayed the following match counters:

| ACL Entry | Match Count |
|---|---:|
| Permit UDP DNS | 6 |
| Permit TCP DNS | 0 |
| Permit HTTP | 5 |
| Permit HTTPS | 25 |
| Deny USERS to ADMIN | 4 |
| Deny USERS to SERVERS | 16 |
| Permit USERS to Any | 0 |

**Observations:**

- The UDP DNS rule recorded matches during hostname resolution.
- The TCP DNS rule recorded no matches during the performed tests.
- The HTTP and HTTPS permit rules recorded matches during web access.
- Both deny rules recorded matches during the attempted unauthorized communications.
- The final permit rule recorded no matches because no traffic to another destination was tested.

A zero match counter does not necessarily indicate a configuration error. It can simply mean that no tested packet matched that specific entry.

The counters provided additional evidence that the ACL was processing the tested traffic.

## 8. Troubleshooting and Technical Notes

### 8.1. Trunk Initially Not Operational

The trunk configuration on S1 was correct, but `show interfaces trunk` initially displayed no operational trunk.

**Cause:**

The router-side physical interface had not yet been activated.

**Resolution:**

The physical router interface was enabled and the router subinterfaces were configured.

The trunk subsequently became operational.

### 8.2. PortFast Warnings

Packet Tracer displayed warnings when PortFast was enabled on the access ports.

**Observation:**

These warnings are informational. PortFast is appropriate for the three ports connected to end devices in this topology.

It should not be enabled indiscriminately on ports connected to switches or other bridging devices.

### 8.3. Initial Ping Timeout

The initial ping from PC-USER01 to SRV-01 experienced one timeout, while the subsequent test succeeded.

**Observation:**

The result was consistent with initial address resolution behavior and did not indicate a persistent connectivity problem.

### 8.4. Native VLAN Consistency

Both S1 and R1 were configured to use VLAN 999 as their native VLAN.

**Observation:**

The native VLAN configuration must match on both ends of an 802.1Q trunk to avoid native VLAN mismatches.

## 9. Technical Lessons Learned

During this lab, the following concepts were applied and observed:

- Logical network segmentation using VLANs.
- Access-port configuration on Layer 2 switches.
- IEEE 802.1Q trunking.
- Native VLAN configuration.
- Router-on-a-Stick inter-VLAN routing.
- IPv4 addressing and subnetting.
- Switch Virtual Interfaces for management.
- Static routing-table inspection through connected routes.
- DNS, HTTP, HTTPS and FTP service configuration.
- Extended named IPv4 ACLs.
- Inbound ACL application on router subinterfaces.
- First-match ACL processing.
- ACL match-counter analysis.
- Network connectivity troubleshooting.
- Security-policy validation through permitted and denied traffic.

## 10. Limitations and Further Considerations

The following limitations should be considered when interpreting the results:

- The topology is a controlled Cisco Packet Tracer simulation.
- No external router or Internet connection is included.
- The final `permit ip ... any` ACL entry was not functionally tested against an external destination.
- TCP-based DNS queries were not generated during the validation tests.
- The ACL controls IPv4 traffic entering R1 through VLAN 10; it does not provide a complete network-wide firewall policy.
- Traffic between devices within the same VLAN is not filtered by this router ACL because it does not need to cross R1.
- The ADMIN network is not restricted by `ACL_USERS_IN`; this represents the policy designed for this lab, not a recommendation to leave administrative networks unrestricted in production.

## 11. Conclusion

The observations collected during Lab 07 demonstrate how VLAN segmentation, Router-on-a-Stick routing and extended IPv4 ACLs can be combined to implement a basic network access-control policy.

The lab provided practical experience in configuring network infrastructure, enabling internal services, analyzing traffic behavior, troubleshooting connectivity and validating security rules through controlled testing.

These observations complement the configuration files, validation report and screenshots maintained in the project repository.