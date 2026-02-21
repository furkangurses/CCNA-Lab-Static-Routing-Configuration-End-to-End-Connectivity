![Topology Diagram](https://github.com/furkangurses/CCNA-Lab-Static-Routing-Configuration-End-to-End-Connectivity/blob/main/4423.PNG?raw=true)

CCNA-Lab-Static-Routing-Configuration-End-to-End-Connectivity

🎯 Lab Objective

Configure static routing on Cisco routers to enable full bidirectional connectivity between two remote LANs.

The goal of this lab is to allow PC1 (192.168.1.0/24) and PC2 (192.168.3.0/24) to successfully communicate using static routes across three routers (R1–R2–R3).

🗺️ Topology Overview

Devices Used:

3 × Cisco Routers (R1, R2, R3)

2 × PCs (PC1, PC2)

2 × Switches (Layer 2 only)

IP Addressing Plan:

| Device | Interface | IP Address    | Subnet |

| ------ | --------- | ------------- | ------ |

| PC1    | Fa0       | 192.168.1.1   | /24    |

| R1     | G0/1      | 192.168.1.254 | /24    |

| R1     | G0/0      | 192.168.12.1  | /24    |

| R2     | G0/0      | 192.168.12.2  | /24    |

| R2     | G0/1      | 192.168.13.2  | /24    |

| R3     | G0/0      | 192.168.13.3  | /24    |

| R3     | G0/1      | 192.168.3.254 | /24    |

| PC2    | Fa0       | 192.168.3.1   | /24    |

Default Gateways:

PC1 → 192.168.1.254

PC2 → 192.168.3.254

⚙️ Configuration Steps
1️⃣ Basic Device Configuration

Set hostnames (R1, R2, R3)

Assign IP addresses to all router interfaces

Enable interfaces using no shutdown

Configure PC IP addresses and default gateways

2️⃣ Static Route Configuration

Required routes:

R1 → Route to 192.168.3.0/24

R2 → Route to 192.168.1.0/24

R2 → Route to 192.168.3.0/24

R3 → Route to 192.168.1.0/24

Total: 4 static routes

💻 Commands Used

🔹 R1 Configuration

enable

configure terminal

hostname R1

interface g0/1

ip address 192.168.1.254 255.255.255.0

description ## to SW1 ##

no shutdown

interface g0/0

ip address 192.168.12.1 255.255.255.0

description ## to R2 ##

no shutdown

ip route 192.168.3.0 255.255.255.0 192.168.12.2

show ip interface brief

show ip route


🔹 R2 Configuration

enable

configure terminal

hostname R2

interface g0/0

ip address 192.168.12.2 255.255.255.0

description ## to R1 ##

no shutdown

interface g0/1

ip address 192.168.13.2 255.255.255.0

description ## to R3 ##

no shutdown

ip route 192.168.1.0 255.255.255.0 g0/0

ip route 192.168.3.0 255.255.255.0 192.168.13.3

show ip interface brief

show ip route

🔹 R3 Configuration

enable

configure terminal

hostname R3

interface g0/0

ip address 192.168.13.3 255.255.255.0

description ## to R2 ##

no shutdown

interface g0/1

ip address 192.168.3.254 255.255.255.0

description ## to SW2 ##

no shutdown

ip route 192.168.1.0 255.255.255.0 192.168.13.2

show ip interface brief

show ip route

🔹 Connectivity Test

ping 192.168.3.1

🧠 Technical Explanation

This lab demonstrates how static routing works in a multi-router topology.

Key concepts reinforced:

Difference between connected, local, and static routes

How routers forward packets using routing tables

Next-hop IP vs exit interface configuration

Bidirectional routing requirement

Basic ARP behavior during first ping attempt

Static routing requires manual route configuration, meaning administrators must define how traffic reaches remote networks.

🌍 Real-World Use Case

Static routing is commonly used in:

Small enterprise networks

Stub networks

Branch offices with single exit paths

Lab and training environments

Backup routes (floating static routes)

It provides predictable routing behavior with minimal overhead compared to dynamic routing protocols.

🛠️ Skills Gained

Cisco IOS CLI proficiency

Interface configuration

IP addressing and subnetting

Static route configuration

Routing table verification

Basic troubleshooting

Understanding packet flow across multiple routers

🔧 Possible Improvements

Replace static routes with dynamic routing protocol (e.g., OSPF)

Configure floating static routes for redundancy

Implement default routes instead of specific routes

Secure device access (console passwords, SSH)

Disable unused interfaces

Save configurations (write memory)

🐞 Troubleshooting Notes

If ping fails initially, ARP resolution may be occurring

Verify interfaces are up/up using show ip interface brief

Check routing table with show ip route

Ensure correct next-hop IP addresses

Confirm PCs have correct default gateways

Use traceroute to identify packet drop location







🛠️ Static Routing Troubleshooting Lab (Cisco Routers)

🎯 Lab Objective

Troubleshoot and fix routing issues in a previously configured static routing topology.

The objective is to identify and correct one misconfiguration per router (R1, R2, R3) so that PC1 (192.168.1.0/24) and PC2 (192.168.3.0/24) can successfully communicate.

This lab simulates real CCNA-style troubleshooting scenarios.

🗺️ Topology Overview

Devices:

3 × Cisco Routers (R1–R2–R3)

2 × PCs (PC1, PC2)

Same addressing scheme as the original static routing lab

Expected Result:

PC1 should successfully ping PC2

Full bidirectional connectivity

Initial Condition:

Ping from PC1 to 192.168.3.1 fails.

🔍 Troubleshooting Methodology

Verify the problem (ping test)

Check PC configuration

Verify interface status

Check routing tables

Identify incorrect static routes or IP addressing

Correct misconfigurations

Re-test connectivity

⚙️ Configuration Issues Identified

🔴 Issue 1 – R1 Incorrect Next-Hop IP

Problem:

Static route configured with incorrect next-hop:

ip route 192.168.3.0 255.255.255.0 192.168.12.3

Correct next-hop should be:

192.168.12.2

192.168.12.2
🔴 Issue 2 – R2 Incorrect Exit Interface

Problem:

Static route to 192.168.3.0/24 configured using wrong interface:

ip route 192.168.3.0 255.255.255.0 g0/0

Correct interface:

g0/1

This caused unintended load balancing between valid and invalid paths.

🔴 Issue 3 – R3 Incorrect Interface IP Address

Problem:

R3 G0/0 configured as:

192.168.23.3

Correct IP should be:

192.168.13.3

This broke Layer 3 connectivity between R2 and R3.

💻 Commands Used
🔹 PC Verification

ipconfig

ipconfig /all

ping 192.168.1.254

ping 192.168.3.1

🔹 R1 Troubleshooting & Fix

enable

show ip interface brief

show ip route

show running-config | include ip route

configure terminal

no ip route 192.168.3.0 255.255.255.0 192.168.12.3

ip route 192.168.3.0 255.255.255.0 192.168.12.2

show ip route

🔹 R2 Troubleshooting & Fix

enable

show ip interface brief

show ip route

show running-config | include ip route

configure terminal

no ip route 192.168.3.0 255.255.255.0 g0/0

ip route 192.168.3.0 255.255.255.0 g0/1

show ip route

🔹 R3 Troubleshooting & Fix

enable

show ip interface brief

show running-config



configure terminal

interface g0/0

ip address 192.168.13.3 255.255.255.0

show running-config

show ip route

🧠 Technical Explanation

This lab reinforces structured Layer 3 troubleshooting.

Key concepts validated:

Verifying connectivity before troubleshooting

Using show ip interface brief to check interface state

Understanding routing table entries

Identifying incorrect next-hop IP addresses

Understanding how multiple static routes can cause load balancing

Recognizing Layer 3 addressing mismatches

Knowing when configuration overwrites existing settings

Static routing depends entirely on administrator accuracy. Even a single digit mistake can break end-to-end communication.

🌍 Real-World Use Case

This scenario mirrors common production issues:

Typographical errors in next-hop addresses

Incorrect exit interface selection

Wrong subnet configuration between routers

Partial connectivity issues

Network engineers must systematically isolate problems using verification commands rather than guessing.

🛠️ Skills Gained

Structured network troubleshooting methodology

Static route validation

Routing table analysis

IOS command filtering (| include)

Understanding ECMP behavior

Layer 3 IP consistency verification

Packet flow validation using ping

🔧 Possible Improvements

Implement dynamic routing protocol (e.g., OSPF) to reduce manual errors

Configure logging for route changes

Use descriptive interface naming standards

Add loopback interfaces for stability testing

Implement floating static routes for backup paths

🐞 Troubleshooting Notes

Always verify physical and interface status first

Incorrect next-hop IP = packet blackhole

Incorrect exit interface may cause load balancing issues

IP addressing mismatches prevent neighbor adjacency

Use show running-config | include ip route to quickly isolate static routes

First ping may fail due to ARP resolution

✅ After correcting all three misconfigurations, PC1 successfully pings PC2.
