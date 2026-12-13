# Qassim University Campus Network Design

**Network Design  | Qassim University**

An academic enterprise network design project that connects eight colleges and a centralized IT Data Center using a scalable, redundant, three-tier campus network. The project covers requirements analysis, geographic network planning, logical topology design, IPv4 subnetting, Cisco switching configuration, and network resilience testing in a simulated environment.

## Project Objectives

- Design a scalable campus network using the core, distribution, and access layers.
- Segment academic departments and services using VLANs.
- Allocate IPv4 addresses efficiently using Variable Length Subnet Masking (VLSM).
- Enable communication between departments through inter-VLAN routing.
- Improve availability with redundant uplinks, HSRP, and STP.
- Validate connectivity and failover through Cisco Packet Tracer simulations.

## Project Phases

| Phase | Scope |
| --- | --- |
| Phase 1 – Requirements analysis | Identify business and technical needs, availability requirements, expected growth, and network management considerations. |
| Phase 2 – Network design and implementation | Plan geographic links, develop the logical topology, allocate subnets, configure VLANs and redundant paths, and perform simulation tests. |

## Network Architecture

The design follows a hierarchical enterprise network model:

| Layer | Components | Responsibilities |
| --- | --- | --- |
| Core | 2 multilayer switches | Backbone connectivity, switched virtual interfaces (SVIs), inter-VLAN routing, and HSRP gateways |
| Distribution | 4 switches | Traffic aggregation and redundant Layer 2 uplinks |
| Access | 10 college access switches and 1 Data Center switch | End-device connectivity and VLAN membership |
| End devices | 13 PCs and 1 server | Department connectivity and centralized service testing |

The geographic topology includes primary, backup, and backbone paths. The editable geographic diagram is available in [QUN_Diagram.drawio](./QUN_Diagram.drawio).

## Network Scope

The network connects the following eight colleges:

1. College of Computer (IT, Computer Science, and Computer Engineering)
2. College of Engineering
3. College of Arabic Language
4. College of Applied Medical Sciences
5. College of Business and Economics
6. College of Dentistry
7. College of Sharia
8. College of Architecture and Planning

A centralized IT Data Center provides a shared network service endpoint for the simulation.

## Technologies and Tools

| Technology / Tool | Application |
| --- | --- |
| Cisco Packet Tracer | Network implementation, simulation, and troubleshooting |
| Cisco IOS CLI | Switch configuration and operational verification |
| Google My Maps | Geographic network and link planning |
| diagrams.net (Draw.io) | Editable topology diagrams |
| IPv4 / VLSM | Efficient subnet allocation and expansion planning |
| VLANs / IEEE 802.1Q | Logical segmentation and trunk links |
| SVIs | Layer 3 gateways and inter-VLAN routing |
| HSRP | Redundant default gateways and core-switch failover |
| STP | Layer 2 loop prevention and alternate uplink forwarding |
| ICMP | End-to-end reachability testing |

## VLAN and IP Addressing Plan

The course simulation uses the address block `197.12.23.0/24`. This is not an RFC 1918 private range; a real deployment should use authorized address space or an appropriate private range.

| Department / Service | VLAN | Subnet | Virtual gateway |
| --- | ---: | --- | --- |
| Information Technology | 10 | `197.12.23.0/28` | `197.12.23.1` |
| Computer Science | 20 | `197.12.23.16/28` | `197.12.23.17` |
| Computer Engineering | 30 | `197.12.23.32/28` | `197.12.23.33` |
| Engineering | 40 | `197.12.23.64/29` | `197.12.23.65` |
| Arabic Language | 50 | `197.12.23.72/29` | `197.12.23.73` |
| Applied Medical Sciences | 60 | `197.12.23.80/29` | `197.12.23.81` |
| Business and Economics | 70 | `197.12.23.88/29` | `197.12.23.89` |
| Dentistry | 80 | `197.12.23.96/29` | `197.12.23.97` |
| Sharia | 90 | `197.12.23.104/29` | `197.12.23.105` |
| Data Center | 100 | `197.12.23.48/28` | `197.12.23.49` |
| Architecture and Planning | 110 | `197.12.23.112/29` | `197.12.23.113` |

Each subnet reserves addresses for the virtual gateway and the two core-switch SVIs. The remaining address space, `197.12.23.120/29` and `197.12.23.128/25`, provides 136 unallocated addresses for future expansion.

## Configuration Highlights

- Department-specific access ports and VLAN membership.
- IEEE 802.1Q trunk links between switching layers.
- Layer 3 routing through core-switch SVIs.
- HSRP active/standby gateways with priorities of 110 and 100, using preemption.
- STP-controlled redundant paths to avoid switching loops.

Example core-switch HSRP configuration for VLAN 10, as documented in the project report:

```cisco
interface vlan 10
 ip address 197.12.23.2 255.255.255.240
 standby 10 ip 197.12.23.1
 standby 10 priority 110
 standby 10 preempt
```

## Testing and Results

The following results were recorded in the project report dated 2 December 2026. They describe simulation tests, not a live production network.

| Test | Recorded outcome |
| --- | --- |
| IT PC to Data Center server | Initial 3/4 replies; repeat 4/4 replies |
| IT to CS and CE | Reachability observed; earlier tests each returned 3/4 replies |
| Inter-college communication | All five tested destinations responded; four tests showed packet loss |
| Medical to Business | 4/4 replies, 0% packet loss |
| HSRP core-switch failover | Secondary core became active for all 11 HSRP groups; selected gateway, PC and server pings returned 4/4 replies after convergence |
| STP uplink failover | Backup uplink Fa0/24 entered the forwarding state after the primary uplink was disabled |
| Recovery | Primary core and uplink restored; selected gateway and server pings returned 4/4 replies |

The results demonstrate redundant gateway and uplink recovery in the simulated topology. Full pairwise connectivity, consistently zero packet loss, and Internet connectivity were not established by the documented tests. Further verification is needed to confirm steady-state performance and diagnose the recorded packet loss.

## Skills Demonstrated

- Enterprise campus network design and requirements analysis
- Layer 2 switching and Layer 3 routing
- IPv4 subnetting and VLSM planning
- VLAN configuration and network segmentation
- Gateway redundancy and high-availability design
- Network troubleshooting, connectivity testing, and technical documentation

## Viewing the Project

1. Download `QUN_Diagram.drawio` from the repository.
2. Open it using [diagrams.net](https://app.diagrams.net/) to inspect the geographic topology and redundant links.
3. If the Cisco Packet Tracer `.pkt` file is included in the repository, open it in Packet Tracer to inspect the simulated devices and configurations.
4. If the project report is included, refer to it for CLI captures, IP addressing details, and test evidence.

The Draw.io diagram is a design artifact, not an executable network simulation.

## Author

**Abdullah Al‑Rashed**  
Qassim University  
[GitHub: aal-rashed](https://github.com/aal-rashed)

Developed as an academic project for COE492 – Network Design (2026). This repository represents a proposed and simulated campus network, not an official or deployed Qassim University network.
