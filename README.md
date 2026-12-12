# Networking Lab 04 – OSPF Dynamic Routing & Network Resilience

## Overview

In this lab, I built a two-site enterprise network using Cisco Packet Tracer to explore dynamic routing, redundant paths and network resilience with OSPFv2.

After working with static routing in Lab 02, I wanted to understand how routers can automatically exchange routing information and adapt to topology changes without manually updating routes.

## Network Topology

![Network Topology](screenshots/01-network-topology.png)

### Infrastructure

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Headquarters router |
| R2 | Cisco 2911 | Primary transit router |
| R3 | Cisco 2911 | Backup transit router |
| R4 | Cisco 2911 | Branch office router |
| S1 | Cisco 2960 | Headquarters access switch |
| S2 | Cisco 2960 | Branch office access switch |
| HQ1, HQ2 | PC | Headquarters clients |
| BR1, BR2 | PC | Branch office clients |

## IPv4 Addressing

| Network | Subnet | Purpose |
|---|---|---|
| Headquarters | 192.168.10.0/24 | HQ LAN |
| Branch Office | 192.168.20.0/24 | Branch LAN |
| R1 – R2 | 10.0.0.0/30 | Primary path |
| R2 – R4 | 10.0.0.4/30 | Primary path |
| R1 – R3 | 10.0.0.8/30 | Backup path |
| R3 – R4 | 10.0.0.12/30 | Backup path |

## Implementation

- OSPFv2 single-area routing (Area 0)
- Manual OSPF router IDs
- Passive interfaces on client-facing networks
- Equal-Cost Multi-Path (ECMP)
- Manual OSPF cost adjustment
- Redundant routing paths
- SSH-based device management
- Switch management interfaces
- PortFast on client-facing switch ports

## OSPF Configuration

Initially, both paths between R1 and R4 had the same OSPF
cost. This resulted in two equal-cost routes being installed
in the routing table.

I then increased the OSPF interface costs along the path
through R3 to establish a preferred and an alternative path.

| Path | Total OSPF cost | Role |
|---|---:|---|
| R1 → R2 → R4 | 3 | Primary |
| R1 → R3 → R4 | 21 | Backup |

The costs include the outgoing interface towards the
destination LAN.

### OSPF Neighbors

![OSPF Neighbors](screenshots/02-ospf-neighbors.png)

### Routing Table

![OSPF Routing Table](screenshots/03-ospf-routing-table.png)

### Primary Path Verification

![Primary Path](screenshots/04-primary-path.png)

### End-to-End Connectivity

![Connectivity Test](screenshots/05-end-to-end-connectivity.png)

## Device Configurations

| Device | Configuration |
|---|---|
| R1 | [View configuration](configurations/R1-config.md) |
| R2 | [View configuration](configurations/R2-config.md) |
| R3 | [View configuration](configurations/R3-config.md) |
| R4 | [View configuration](configurations/R4-config.md) |
| S1 | [View configuration](configurations/S1-config.md) |
| S2 | [View configuration](configurations/S2-config.md) |

Credentials and device serial numbers have been removed
from the configuration documentation.

## Troubleshooting

### 1. Missing Branch Office Route

OSPF neighbor relationships were established correctly,
but R1 did not learn the Branch Office network.

After checking the routing tables and interface configurations,
I discovered that R4's GigabitEthernet0/2 interface had no
IPv4 address assigned.

Assigning the correct address resolved the issue without
modifying the OSPF configuration.

### 2. Incorrect Subnet Mask on S2

During the switch management configuration, I entered an
incorrect subnet mask.

Reviewing and correcting the addressing configuration
resolved the problem.

### 3. Abnormal Traceroute Behavior on HQ1

HQ1 could successfully ping the remote network, but traceroute
repeatedly displayed the local gateway and timed-out responses.

I compared HQ1 with HQ2 and checked the switch interfaces,
MAC address table, VLAN membership and ARP cache.

HQ1 had previously been configured with an incorrect default
gateway. Correcting the gateway alone did not resolve the
traceroute issue.

Clearing the ARP cache resolved the abnormal behavior.

## Lessons Learned

- An established OSPF adjacency does not guarantee that
  all intended networks are being advertised.
- OSPF selects routes based on accumulated cost rather
  than the number of routers along the path.
- Successful ping tests do not necessarily guarantee that
  traceroute behaves correctly.
- Cached network information can complicate troubleshooting
  after correcting an addressing error.
- Comparing a faulty endpoint with a working one helps
  isolate problems systematically.

## Continuous Improvement

Based on the problems encountered during this lab, I identified
the following improvements:

| Observation | Planned improvement |
|---|---|
| Incorrect or missing IP addresses | Introduce an addressing verification checklist |
| Residual ARP entries | Include ARP verification in endpoint troubleshooting |
| Incorrect interface description on R4 | Review and standardize interface descriptions |
| Unused router interfaces | Administratively disable unused interfaces |
| Single router and switch at each site | Explore gateway and access-layer redundancy |
| Limited traffic filtering | Implement ACL-based access control in a future lab |

## Limitations

- IPv4-only implementation
- Single OSPF area
- No redundant default gateways
- No advanced access-control policies
- Cisco Packet Tracer simulation environment

## Failover and Reconvergence

The redundant topology and OSPF cost configuration are
implemented.

The following tests are pending:

- Primary link failure
- Automatic backup path selection
- End-to-end connectivity after reconvergence
- Primary link restoration
- Automatic return to the preferred path

## AI Assistance & Personal Contribution

I personally configured, tested and troubleshot the network
in Cisco Packet Tracer.

I used ChatGPT to support topology planning, understand
networking concepts, suggest configuration commands,
assist with troubleshooting and structure the documentation.

This lab also marks my transition from uploading files through
the GitHub web interface to using Git from the command line.

## Previous Labs

- [Lab 01 – Networking Fundamentals](https://github.com/CesarRomeo/networking-lab-01)
- [Lab 02 – Static Routing](https://github.com/CesarRomeo/networking-lab-02)
- [Lab 03 – VLAN Segmentation](https://github.com/CesarRomeo/networking-lab-03)
