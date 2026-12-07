# Lab 07 — Network Access Control

## 1. Overview

This lab focuses on implementing network segmentation and access control using Cisco networking technologies in Cisco Packet Tracer.

The objective is to design and configure a network where users, administrators and servers operate in separate VLANs, with controlled communication enforced through an Extended Access Control List (ACL).

The implementation combines VLAN segmentation, IEEE 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, internal network services and extended IPv4 ACLs.

The final configuration allows standard users to access explicitly authorized services while restricting access to administrative and server networks.

## 2. Objectives

The main objectives of this lab are:

- Design a segmented network using multiple VLANs.
- Configure access ports and 802.1Q trunking on a Cisco Layer 2 switch.
- Implement Router-on-a-Stick inter-VLAN routing.
- Configure static IPv4 addressing on end devices.
- Deploy internal DNS, HTTP, HTTPS and FTP services.
- Implement an extended named IPv4 ACL.
- Restrict unauthorized communication between network segments.
- Preserve access to explicitly permitted services.
- Verify ACL behavior through connectivity tests and match counters.
- Document the implementation and validation process.

## 3. Technologies and Equipment

### 3.1. Software

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer 8.2.2 | Network simulation and configuration |
| Cisco IOS | Router and switch configuration |
| IPv4 | Network addressing |
| IEEE 802.1Q | VLAN trunking |
| Extended IPv4 ACL | Network access control |
| DNS | Internal hostname resolution |
| HTTP / HTTPS | Web services |
| FTP | File transfer testing |

### 3.2. Network Devices

| Quantity | Device | Model | Hostname | Role |
|---:|---|---|---|---|
| 1 | Router | Cisco 1941 | R1 | Inter-VLAN routing and access control |
| 1 | Switch | Cisco 2960-24TT | S1 | VLAN segmentation and Layer 2 switching |
| 1 | PC | PC-PT | PC-USER01 | Standard user workstation |
| 1 | PC | PC-PT | PC-ADMIN01 | Administrative workstation |
| 1 | Server | Server-PT | SRV-01 | Internal network services |

## 4. Network Architecture

### 4.1. Topology

The network uses a Router-on-a-Stick architecture.

R1 connects to S1 through a single 802.1Q trunk. The router uses logical subinterfaces to route traffic between VLANs.

S1 connects the three end devices through dedicated access ports.

```text
                         R1
                   Cisco 1941 Router
                       G0/0
                         |
                         |
                  802.1Q TRUNK
                VLANs 10, 20, 30, 999
                         |
                       Gi0/1
                         |
                         S1
                Cisco 2960-24TT
                         |
          +--------------+--------------+
          |              |              |
        Fa0/2           Fa0/3          Fa0/4
          |              |              |
       PC-USER01      PC-ADMIN01       SRV-01
       VLAN 10        VLAN 20         VLAN 30
        USERS          ADMIN          SERVERS
```

### 4.2. Network Topology Screenshot

The following screenshot shows the physical topology recreated in Cisco Packet Tracer, including the router, switch, end devices and their connections.

![Network Topology](screenshots/network-topology.png)

**Evidence:** `network-topology.png`

**What this screenshot demonstrates:**

- The five network devices used in the lab.
- The physical connection between R1 and S1.
- The access connections between S1 and the three end devices.
- The overall physical network layout.

### 4.3. Physical Connections

| Source Device | Source Interface | Destination Device | Destination Interface | Connection |
|---|---|---|---|---|
| R1 | GigabitEthernet0/0 | S1 | GigabitEthernet0/1 | 802.1Q trunk |
| S1 | FastEthernet0/2 | PC-USER01 | FastEthernet0 | Access VLAN 10 |
| S1 | FastEthernet0/3 | PC-ADMIN01 | FastEthernet0 | Access VLAN 20 |
| S1 | FastEthernet0/4 | SRV-01 | FastEthernet0 | Access VLAN 30 |

All physical connections use Copper Straight-Through cables.

## 5. VLAN Segmentation

Four VLANs were created on S1 to separate the network into logical broadcast domains.

| VLAN ID | VLAN Name | Network Address | Subnet Mask | Purpose |
|---:|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 255.255.255.0 | Standard users |
| 20 | ADMIN | 192.168.20.0/24 | 255.255.255.0 | Administrative devices |
| 30 | SERVERS | 192.168.30.0/24 | 255.255.255.0 | Internal servers |
| 999 | NATIVE-BLACKHOLE | No IP network | — | Native VLAN and unused ports |

### 5.1. Switch Port Assignments

| Interface | Connected Device | VLAN | Port Mode |
|---|---|---:|---|
| Fa0/1 | Unused | 999 | Access — Shutdown |
| Fa0/2 | PC-USER01 | 10 | Access |
| Fa0/3 | PC-ADMIN01 | 20 | Access |
| Fa0/4 | SRV-01 | 30 | Access |
| Fa0/5–Fa0/24 | Unused | 999 | Access — Shutdown |
| Gi0/1 | R1 G0/0 | 10, 20, 30, 999 | Trunk |
| Gi0/2 | Unused | 999 | Access — Shutdown |

### 5.2. VLAN Configuration

The VLANs were created using Cisco IOS commands.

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

### 5.3. Access Port Configuration

Each connected end device was assigned to its corresponding VLAN.

PortFast was enabled on the access ports connected to end devices.

### 5.4. Trunk Configuration

The link between S1 and R1 was configured to transport VLANs 10, 20, 30 and 999.

```cisco
interface gigabitEthernet 0/1
 description TRUNK-TO-R1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,999
 no shutdown
exit
```

VLAN 999 was selected as the native VLAN on both S1 and R1.

### 5.5. Unused Port Configuration

Unused switch ports were assigned to VLAN 999 and administratively disabled.

This reduces the risk of unauthorized devices connecting to unused physical switch interfaces.

### 5.6. Switch Management Interface

A management SVI was configured on VLAN 20.

| Parameter | Value |
|---|---|
| Interface | VLAN 20 |
| IP Address | 192.168.20.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.20.1 |

## 6. IP Addressing Plan

All devices use static IPv4 addressing.

### 6.1. Router R1

R1 provides the default gateway for each production VLAN through logical subinterfaces.

| Interface | VLAN | IP Address | Subnet Mask |
|---|---:|---|---|
| G0/0 | — | No IP address | — |
| G0/0.10 | 10 | 192.168.10.1 | 255.255.255.0 |
| G0/0.20 | 20 | 192.168.20.1 | 255.255.255.0 |
| G0/0.30 | 30 | 192.168.30.1 | 255.255.255.0 |
| G0/0.999 | 999 | No IP address | — |

### 6.2. Switch S1

| Interface | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| VLAN 20 | 20 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |

### 6.3. End Devices

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| PC-USER01 | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-ADMIN01 | 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| SRV-01 | 30 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

### 6.4. DNS Configuration

SRV-01 acts as the internal DNS server.

| Parameter | Value |
|---|---|
| DNS Server | 192.168.30.10 |
| Hostname | www.lab.local |
| Record Type | A |
| Resolved Address | 192.168.30.10 |

The hostname `www.lab.local` resolves to the IPv4 address of SRV-01.

## 7. Implementation

The implementation was divided into several configuration stages.

### 7.1. Switch Configuration — S1

The switch configuration included:

- Basic switch setup and hostname configuration.
- VLAN creation.
- Access port assignment.
- IEEE 802.1Q trunk configuration.
- Native VLAN configuration.
- Unused port security.
- Management SVI configuration.
- Default gateway configuration.

#### S1 Configuration Evidence

The following screenshots document the commands entered during the switch configuration.

The captures are presented in chronological order. Each screenshot shows the portion of the CLI that was visible when the evidence was collected.

![S1 Configuration 01](screenshots/s1-configuration-01.png)

**`s1-configuration-01.png`**

Initial switch configuration and VLAN creation.

![S1 Configuration 02](screenshots/s1-configuration-02.png)

**`s1-configuration-02.png`**

Access-port configuration and VLAN assignment.

![S1 Configuration 03](screenshots/s1-configuration-03.png)

**`s1-configuration-03.png`**

Additional portion of the switch configuration commands.

![S1 Configuration 04](screenshots/s1-configuration-04.png)

**`s1-configuration-04.png`**

Continuation of the switch configuration evidence.

![S1 Configuration 05](screenshots/s1-configuration-05.png)

**`s1-configuration-05.png`**

802.1Q trunk configuration on GigabitEthernet0/1.

![S1 Configuration 06](screenshots/s1-configuration-06.png)

**`s1-configuration-06.png`**

Configuration of unused FastEthernet ports, including VLAN 999 assignment and administrative shutdown.

![S1 Configuration 07](screenshots/s1-configuration-07.png)

**`s1-configuration-07.png`**

Configuration and shutdown of the unused GigabitEthernet0/2 interface.

![S1 Configuration 08](screenshots/s1-configuration-08.png)

**`s1-configuration-08.png`**

Management SVI configuration on VLAN 20.

![S1 Configuration 09](screenshots/s1-configuration-09.png)

**`s1-configuration-09.png`**

Configuration of the switch default gateway.

#### S1 Verification Evidence

The following screenshots document the verification of VLAN assignments, management interface status, unused ports and trunk configuration.

![S1 VLAN Verification](screenshots/s1-vlan-verification.png)

**`s1-vlan-verification.png`**

Output of `show vlan brief`.

This screenshot confirms:

- VLAN 10 contains Fa0/2.
- VLAN 20 contains Fa0/3.
- VLAN 30 contains Fa0/4.
- VLAN 999 contains the unused access ports.

![S1 Unused Ports Verification](screenshots/s1-unused-ports-verification.png)

**`s1-unused-ports-verification.png`**

Verification of the unused-port VLAN assignments.

![S1 Management Verification](screenshots/s1-management-verification.png)

**`s1-management-verification.png`**

Output of `show ip interface brief`.

This screenshot demonstrates that the VLAN 20 management interface is configured with `192.168.20.2` and reached the `up/up` state.

![S1 Initial Trunk Verification](screenshots/s1-trunk-configuration-verification.png)

**`s1-trunk-configuration-verification.png`**

Verification of the trunk configuration before R1 was configured.

At this stage, the trunk was administratively configured, but its operational state was down because the router-side interface had not yet been activated.

![S1 Operational Trunk Verification](screenshots/s1-trunk-operational-verification.png)

**`s1-trunk-operational-verification.png`**

Output of `show interfaces trunk` after R1 configuration.

This screenshot confirms that Gi0/1 became an operational trunk using 802.1Q, with native VLAN 999 and the four permitted VLANs.

### 7.2. Router Configuration — R1

R1 was configured to provide inter-VLAN routing through Router-on-a-Stick.

The configuration included:

- Basic router setup.
- Physical interface activation.
- VLAN subinterface creation.
- IEEE 802.1Q encapsulation.
- Default gateway configuration for each VLAN.
- Native VLAN configuration.
- Extended ACL creation and application.

#### R1 Basic Configuration

The following screenshots document the initial router setup and physical interface configuration.

![R1 Configuration 01](screenshots/r1-configuration-01.png)

**`r1-configuration-01.png`**

Basic router configuration, hostname assignment and DNS lookup settings.

![R1 Configuration 02](screenshots/r1-configuration-02.png)

**`r1-configuration-02.png`**

Physical GigabitEthernet0/0 configuration, description and interface activation.

#### R1 Router-on-a-Stick Configuration

Four logical subinterfaces were created on GigabitEthernet0/0.

![R1 Configuration 03](screenshots/r1-configuration-03.png)

**`r1-configuration-03.png`**

Configuration of G0/0.10 for VLAN 10 — USERS.

![R1 Configuration 04](screenshots/r1-configuration-04.png)

**`r1-configuration-04.png`**

Configuration of G0/0.20 for VLAN 20 — ADMIN.

![R1 Configuration 05](screenshots/r1-configuration-05.png)

**`r1-configuration-05.png`**

Configuration of G0/0.30 for VLAN 30 — SERVERS.

![R1 Configuration 06](screenshots/r1-configuration-06.png)

**`r1-configuration-06.png`**

Configuration of G0/0.999 as the native VLAN subinterface.

#### R1 Interface Verification

![R1 Physical Interface Status](screenshots/r1-interface-status.png)

**`r1-interface-status.png`**

Output of `show ip interface brief` after the physical interface was activated.

This confirms that R1's G0/0 interface reached the `up/up` state.

![R1 Subinterfaces Verification](screenshots/r1-subinterfaces-verification.png)

**`r1-subinterfaces-verification.png`**

Verification of all router subinterfaces and their IPv4 addresses.

The screenshot confirms that G0/0.10, G0/0.20, G0/0.30 and G0/0.999 reached the operational `up/up` state.

![R1 Routing Table](screenshots/r1-routing-table.png)

**`r1-routing-table.png`**

Output of `show ip route`.

This screenshot demonstrates that the three production networks were installed as directly connected routes.

| Network | Interface | Route Type |
|---|---|---|
| 192.168.10.0/24 | G0/0.10 | Connected |
| 192.168.20.0/24 | G0/0.20 | Connected |
| 192.168.30.0/24 | G0/0.30 | Connected |

### 7.3. End-Device Configuration

Each end device was configured with a static IPv4 address, subnet mask, default gateway and DNS server.

#### PC-USER01

![PC-USER01 IP Configuration](screenshots/pc-user01-ip-configuration.png)

**`pc-user01-ip-configuration.png`**

Static IPv4 configuration of PC-USER01 in VLAN 10.

#### PC-ADMIN01

![PC-ADMIN01 IP Configuration](screenshots/pc-admin01-ip-configuration.png)

**`pc-admin01-ip-configuration.png`**

Static IPv4 configuration of PC-ADMIN01 in VLAN 20.

### 7.4. Server Configuration — SRV-01

SRV-01 was configured as the internal server for the lab.

The following services were enabled:

- DNS
- HTTP
- HTTPS
- FTP

#### Server IPv4 Configuration

![Server IP Configuration](screenshots/server-ip-configuration.png)

**`server-ip-configuration.png`**

Static IPv4 addressing of SRV-01, including its default gateway and DNS configuration.

#### DNS Configuration

![Server DNS Configuration](screenshots/server-dns-configuration.png)

**`server-dns-configuration.png`**

DNS service configuration.

This screenshot shows the DNS service enabled and the A record mapping `www.lab.local` to `192.168.30.10`.

#### HTTP and HTTPS Configuration

![Server Web Services](screenshots/server-services-configuration.png)

**`server-services-configuration.png`**

HTTP and HTTPS service configuration.

Both web services were enabled on SRV-01.

#### FTP Configuration

![Server FTP Configuration](screenshots/server-ftp-configuration.png)

**`server-ftp-configuration.png`**

FTP service configuration and the lab account used for authentication and connectivity testing.

No FTP password is included in this repository documentation.

## 8. Security Policy and ACL Design

### 8.1. Security Objective

The main security objective is to restrict access from the USERS network while allowing explicitly authorized services.

The ACL is designed around the principle of least privilege.

Users can access the internal DNS and web services on SRV-01, but cannot access the ADMIN network or other server services.

### 8.2. Access-Control Policy

| Source Network | Destination | Protocol | Destination Port | Action |
|---|---|---|---:|---|
| USERS | SRV-01 | UDP | 53 | Permit |
| USERS | SRV-01 | TCP | 53 | Permit |
| USERS | SRV-01 | TCP | 80 | Permit |
| USERS | SRV-01 | TCP | 443 | Permit |
| USERS | ADMIN | IP | Any | Deny |
| USERS | SERVERS | Remaining IP traffic | Any | Deny |
| USERS | Other destinations | IP | Any | Permit |

The ADMIN network is not filtered by this inbound ACL.

### 8.3. ACL Configuration

An extended named IPv4 ACL called `ACL_USERS_IN` was created on R1.

The ACL was applied inbound on:

`GigabitEthernet0/0.10`

The complete ACL configuration is:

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

### 8.4. ACL Rule Processing

Cisco IOS processes ACL entries sequentially, applying the first matching rule.

The service-specific permit statements are therefore placed before the broader deny statements.

This allows the required DNS, HTTP and HTTPS traffic while blocking other traffic from USERS to the SERVERS network.

The final permit rule allows USERS traffic to destinations outside the restricted internal networks.

It does not provide Internet connectivity by itself.

### 8.5. ACL Configuration Evidence

![R1 ACL Configuration 07](screenshots/r1-configuration-07.png)

**`r1-configuration-07.png`**

Creation of the extended named ACL and configuration of the initial permitted DNS and web services.

![R1 ACL Configuration 08](screenshots/r1-configuration-08.png)

**`r1-configuration-08.png`**

Configuration of the deny rules restricting access from USERS to ADMIN and the remaining traffic to SERVERS.

![R1 ACL Configuration 09](screenshots/r1-configuration-09.png)

**`r1-configuration-09.png`**

Configuration of the final permit rule and completion of the named ACL.

![R1 ACL Configuration 10](screenshots/r1-configuration-10.png)

**`r1-configuration-10.png`**

Application of `ACL_USERS_IN` inbound on R1 G0/0.10.

#### ACL Verification

![R1 ACL Configuration Verification](screenshots/r1-acl-configuration-verification.png)

**`r1-acl-configuration-verification.png`**

Output of `show access-lists ACL_USERS_IN` before applying the ACL.

This confirms that all seven ACL entries are present and in the intended order.

![R1 ACL Interface Application](screenshots/r1-acl-interface-application.png)

**`r1-acl-interface-application.png`**

Output of `show ip interface gigabitEthernet 0/0.10`.

The important result is:

`Inbound access list is ACL_USERS_IN`

This confirms that the ACL is attached to the correct interface and direction.

## 9. Connectivity and Security Validation

Testing was conducted in two stages:

1. Baseline connectivity testing before ACL implementation.
2. Access-control testing after applying the ACL.

This approach makes it possible to compare network behavior before and after introducing access restrictions.

### 9.1. Baseline Connectivity Tests

Before applying the ACL, the network was tested to confirm that the router, switch, end devices and server services were operational.

#### PC-USER01 IP Verification

![PC-USER01 IP Verification](screenshots/pc-user01-ip-verification.png)

**`pc-user01-ip-verification.png`**

Output of `ipconfig`, confirming PC-USER01's IPv4 address, subnet mask and default gateway.

#### PC-USER01 Default Gateway Connectivity

![PC-USER01 Gateway Connectivity](screenshots/pc-user01-gateway-connectivity.png)

**`pc-user01-gateway-connectivity.png`**

Successful ping from PC-USER01 to its default gateway, R1 G0/0.10.

The test completed with zero packet loss.

#### PC-USER01 Server Connectivity

![PC-USER01 Server Connectivity](screenshots/pc-user01-server-connectivity.png)

**`pc-user01-server-connectivity.png`**

Successful ICMP communication between PC-USER01 and SRV-01 before ACL implementation.

The initial ping experienced one timeout, while the subsequent test completed successfully with zero packet loss.

#### DNS Resolution from PC-USER01

![USER DNS Resolution](screenshots/user-dns-resolution.png)

**`user-dns-resolution.png`**

Successful resolution of `www.lab.local` to `192.168.30.10` using the internal DNS service.

#### HTTP Access Before ACL

![USER HTTP Access Before ACL](screenshots/user-http-access.png)

**`user-http-access.png`**

Successful HTTP access to the internal web server before applying the ACL.

#### HTTPS Access Before ACL

![USER HTTPS Access Before ACL](screenshots/user-https-access.png)

**`user-https-access.png`**

Successful HTTPS access to the internal web server before applying the ACL.

#### FTP Access Before ACL

![USER FTP Baseline Access](screenshots/user-ftp-baseline-access.png)

**`user-ftp-baseline-access.png`**

Successful FTP connection and authentication from PC-USER01 before applying the ACL.

![USER FTP Baseline Directory Listing 01](screenshots/user-ftp-baseline-directory-listing-01.png)

**`user-ftp-baseline-directory-listing-01.png`**

First portion of the FTP server directory listing obtained from PC-USER01 before ACL implementation.

![USER FTP Baseline Directory Listing 02](screenshots/user-ftp-baseline-directory-listing-02.png)

**`user-ftp-baseline-directory-listing-02.png`**

Continuation of the FTP directory listing, documenting successful access to the server's directory.

### 9.2. PC-ADMIN01 Baseline Connectivity

#### IP Verification

![PC-ADMIN01 IP Verification](screenshots/pc-admin01-ip-verification.png)

**`pc-admin01-ip-verification.png`**

Output of `ipconfig`, confirming the static IPv4 configuration of PC-ADMIN01.

#### Default Gateway Connectivity

![PC-ADMIN01 Gateway Connectivity](screenshots/pc-admin01-gateway-connectivity.png)

**`pc-admin01-gateway-connectivity.png`**

Successful ping from PC-ADMIN01 to its default gateway, R1 G0/0.20.

#### Server Connectivity

![PC-ADMIN01 Server Connectivity](screenshots/pc-admin01-server-connectivity.png)

**`pc-admin01-server-connectivity.png`**

Successful ICMP communication between PC-ADMIN01 and SRV-01.

#### DNS Resolution

![ADMIN DNS Resolution](screenshots/admin-dns-resolution.png)

**`admin-dns-resolution.png`**

Successful DNS hostname resolution from PC-ADMIN01.

#### FTP Access Before ACL

![ADMIN FTP Baseline Access](screenshots/admin-ftp-access.png)

**`admin-ftp-access.png`**

Successful FTP connection and authentication from PC-ADMIN01 before ACL implementation.

![ADMIN FTP Directory Listing 01](screenshots/admin-ftp-directory-listing-01.png)

**`admin-ftp-directory-listing-01.png`**

First portion of the FTP directory listing from PC-ADMIN01.

![ADMIN FTP Directory Listing 02](screenshots/admin-ftp-directory-listing-02.png)

**`admin-ftp-directory-listing-02.png`**

Continuation of the directory listing, demonstrating successful FTP directory access.

### 9.3. Post-ACL Tests — Permitted Traffic

After applying `ACL_USERS_IN`, the permitted services were tested again from PC-USER01.

#### HTTP Access After ACL

![USER HTTP Access After ACL](screenshots/user-http-access-after-acl.png)

**`user-http-access-after-acl.png`**

Successful HTTP access to `www.lab.local` after applying the ACL.

This confirms that TCP port 80 traffic from USERS to SRV-01 is permitted.

#### HTTPS Access After ACL

![USER HTTPS Access After ACL](screenshots/user-https-access-after-acl.png)

**`user-https-access-after-acl.png`**

Successful HTTPS access to the internal server after applying the ACL.

This confirms that TCP port 443 traffic from USERS to SRV-01 is permitted.

### 9.4. Post-ACL Tests — Denied Traffic

The next tests verify that unauthorized traffic originating from VLAN 10 is blocked.

#### FTP Access Denied

![USER FTP Denied](screenshots/user-ftp-denied.png)

**`user-ftp-denied.png`**

Failed FTP connection attempt from PC-USER01 to SRV-01 after applying the ACL.

FTP traffic is not included in the permitted services and is therefore matched by the deny rule for the SERVERS network.

#### ICMP Traffic to SRV-01 Denied

![USER Ping Server Denied](screenshots/user-ping-server-denied.png)

**`user-ping-server-denied.png`**

Failed ICMP connectivity test from PC-USER01 to SRV-01.

This demonstrates that the ACL blocks other IPv4 traffic to the SERVERS network after the explicitly permitted services are considered.

#### Access to ADMIN Denied

![USER ADMIN Access Denied](screenshots/user-admin-access-denied.png)

**`user-admin-access-denied.png`**

Failed ping attempt from PC-USER01 to PC-ADMIN01.

This confirms that communication from USERS to the ADMIN network is denied.

### 9.5. Post-ACL Tests — ADMIN Access Preserved

Because the ACL is applied inbound only on R1 G0/0.10, traffic originating from VLAN 20 is not filtered by this ACL.

The following tests confirm that administrative access to SRV-01 remains available.

#### ADMIN Server Connectivity

![ADMIN Server Access After ACL](screenshots/admin-server-access-after-acl.png)

**`admin-server-access-after-acl.png`**

Successful ICMP communication from PC-ADMIN01 to SRV-01 after applying the ACL.

#### ADMIN FTP Access

![ADMIN FTP Access After ACL](screenshots/admin-ftp-access-after-acl.png)

**`admin-ftp-access-after-acl.png`**

Successful FTP connection and authentication from PC-ADMIN01 after ACL implementation.

#### ADMIN FTP Directory Listing

![ADMIN FTP Directory Listing After ACL](screenshots/admin-ftp-directory-after-acl.png)

**`admin-ftp-directory-after-acl.png`**

Successful FTP directory listing from PC-ADMIN01 after applying the ACL.

This confirms that the ADMIN network retains FTP access to the server.

## 10. ACL Match Counter Analysis

After completing the security tests, the ACL counters were inspected using:

```cisco
show access-lists ACL_USERS_IN
```

The following match counters were observed:

| ACL Entry | Match Count | Interpretation |
|---|---:|---|
| Permit UDP DNS | 6 | DNS traffic matched the permit rule |
| Permit TCP DNS | 0 | No TCP DNS traffic observed |
| Permit HTTP | 5 | HTTP traffic matched the permit rule |
| Permit HTTPS | 25 | HTTPS traffic matched the permit rule |
| Deny USERS to ADMIN | 4 | Unauthorized ADMIN traffic was blocked |
| Deny USERS to SERVERS | 16 | Unauthorized server traffic was blocked |
| Permit USERS to Any | 0 | No tested traffic matched the final permit rule |

![ACL Match Counters After Testing](screenshots/r1-acl-match-counters-after-testing.png)

**`r1-acl-match-counters-after-testing.png`**

This screenshot records the ACL match counters after the connectivity and access-control tests.

The counters demonstrate that the permit and deny rules were matched during actual traffic tests.

A zero counter does not necessarily indicate a configuration error. It may simply mean that the corresponding rule was not triggered during the performed tests.

## 11. Configuration Verification Commands

The following Cisco IOS commands were used to inspect the switch and router configurations.

### 11.1. S1 Verification

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show interfaces gigabitEthernet 0/1 switchport
show running-config
show startup-config
```

### 11.2. R1 Verification

```cisco
show ip interface brief
show ip route
show access-lists ACL_USERS_IN
show ip interface gigabitEthernet 0/0.10
show running-config
show startup-config
```

### 11.3. End-Device Verification

```cmd
ipconfig
ping 192.168.10.1
ping 192.168.30.10
ping www.lab.local
```

FTP, HTTP and HTTPS were verified using Packet Tracer's simulated client applications.

## 12. Project Structure

```text
07-Network-Access-Control/
│
├── configs/
│   ├── R1.txt
│   └── S1.txt
│
├── docs/
│   ├── addressing-plan.md
│   ├── implementation-notes.md
│   ├── security-policy.md
│   └── validation-report.md
│
├── notes/
│   └── observations.md
│
├── screenshots/
│   ├── network-topology.png
│   │
│   ├── s1-configuration-01.png
│   ├── s1-configuration-02.png
│   ├── s1-configuration-03.png
│   ├── s1-configuration-04.png
│   ├── s1-configuration-05.png
│   ├── s1-configuration-06.png
│   ├── s1-configuration-07.png
│   ├── s1-configuration-08.png
│   ├── s1-configuration-09.png
│   │
│   ├── s1-vlan-verification.png
│   ├── s1-unused-ports-verification.png
│   ├── s1-management-verification.png
│   ├── s1-trunk-configuration-verification.png
│   ├── s1-trunk-operational-verification.png
│   │
│   ├── r1-configuration-01.png
│   ├── r1-configuration-02.png
│   ├── r1-configuration-03.png
│   ├── r1-configuration-04.png
│   ├── r1-configuration-05.png
│   ├── r1-configuration-06.png
│   ├── r1-configuration-07.png
│   ├── r1-configuration-08.png
│   ├── r1-configuration-09.png
│   ├── r1-configuration-10.png
│   │
│   ├── r1-interface-status.png
│   ├── r1-subinterfaces-verification.png
│   ├── r1-routing-table.png
│   ├── r1-acl-configuration-verification.png
│   ├── r1-acl-interface-application.png
│   ├── r1-acl-match-counters-after-testing.png
│   │
│   ├── pc-user01-ip-configuration.png
│   ├── pc-user01-ip-verification.png
│   ├── pc-user01-gateway-connectivity.png
│   ├── pc-user01-server-connectivity.png
│   ├── user-dns-resolution.png
│   ├── user-http-access.png
│   ├── user-https-access.png
│   ├── user-ftp-baseline-access.png
│   ├── user-ftp-baseline-directory-listing-01.png
│   ├── user-ftp-baseline-directory-listing-02.png
│   │
│   ├── pc-admin01-ip-configuration.png
│   ├── pc-admin01-ip-verification.png
│   ├── pc-admin01-gateway-connectivity.png
│   ├── pc-admin01-server-connectivity.png
│   ├── admin-dns-resolution.png
│   ├── admin-ftp-access.png
│   ├── admin-ftp-directory-listing-01.png
│   ├── admin-ftp-directory-listing-02.png
│   │
│   ├── server-ip-configuration.png
│   ├── server-dns-configuration.png
│   ├── server-services-configuration.png
│   ├── server-ftp-configuration.png
│   │
│   ├── user-http-access-after-acl.png
│   ├── user-https-access-after-acl.png
│   ├── user-ftp-denied.png
│   ├── user-ping-server-denied.png
│   ├── user-admin-access-denied.png
│   │
│   ├── admin-server-access-after-acl.png
│   ├── admin-ftp-access-after-acl.png
│   └── admin-ftp-directory-after-acl.png
│
├── network-access-control.pkt
└── README.md
```

The screenshots directory contains the implementation and verification evidence collected throughout the lab.

The actual number of screenshot files may vary when a long CLI output requires additional numbered captures.

## 13. Security Considerations and Limitations

This lab demonstrates basic network segmentation and IPv4 access control in a controlled simulation environment.

The following considerations apply:

- VLAN separation provides logical network segmentation but does not replace firewall security.
- The extended ACL is applied only inbound on R1 G0/0.10.
- Communication between devices in the same VLAN does not traverse this router ACL.
- The ADMIN network is not restricted by this specific ACL.
- The final `permit ip` entry allows traffic to other destinations but does not create external connectivity.
- TCP-based DNS was configured as permitted but was not triggered during the tests.
- No external router or Internet connectivity was included.
- Packet Tracer results are simulation evidence and do not represent a production deployment.

In a production environment, additional controls would be required, including stronger administrative access restrictions, secure management protocols, appropriate firewall policies and monitoring.

## 14. Lessons Learned

This lab provided practical experience with:

- VLAN creation and network segmentation.
- Access-port configuration.
- IEEE 802.1Q trunking.
- Native VLAN configuration.
- Router-on-a-Stick architecture.
- Inter-VLAN routing.
- IPv4 addressing and subnetting.
- Switch Virtual Interface management.
- DNS and web service configuration.
- FTP connectivity testing.
- Extended named IPv4 ACL configuration.
- ACL direction and interface placement.
- First-match ACL processing.
- ACL match-counter analysis.
- Network troubleshooting and validation.
- Technical documentation and evidence collection.

An important lesson from this implementation was that ACL rule order and interface placement directly determine which traffic is permitted or denied.

## 15. Conclusion

Lab 07 successfully demonstrates how VLAN segmentation, Router-on-a-Stick inter-VLAN routing and extended IPv4 ACLs can be combined to implement a basic network access-control policy.

The network provides separate USERS, ADMIN and SERVERS segments, with communication controlled according to the defined security requirements.

Validation confirmed that:

- Required DNS, HTTP and HTTPS services remain accessible from the USERS network.
- FTP traffic from USERS to SERVERS is denied.
- ICMP traffic from USERS to SERVERS is denied.
- Communication from USERS to ADMIN is denied.
- Administrative access to SRV-01 remains available.
- ACL match counters confirm that the configured rules processed the tested traffic.

The project is documented through device configuration files, technical documentation, validation results and screenshots.

---

## Author

**Ziad Z.**

Networking and Cybersecurity Labs

GitHub: [Z1AD-Z](https://github.com/Z1AD-Z)

Repository: [Networking-Labs](https://github.com/Z1AD-Z/Networking-Labs)