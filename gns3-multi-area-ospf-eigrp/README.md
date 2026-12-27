# Multi-Area OSPF with EIGRP Redistribution (GNS3)

![Topology](topology.png)

## Overview
A seven-router lab with four OSPF areas and an EIGRP domain.

## Design
| Segment | Protocol | Network |
|---|---|---|
| R1-R2 | OSPF Area 0 | 10.0.0.0/30 |
| R1-R3 | OSPF Area 0 | 10.0.0.4/30 |
| R3-R4 | OSPF Area 1 | 10.0.0.8/30 |
| R2-R5 | OSPF Area 2 | 10.0.0.12/30 |
| R5-R6 | OSPF Area 3 | 10.0.0.16/30 |
| R4-R7 | EIGRP 10 | 172.10.10.0/24 |

R7 loopbacks: 201.10.10.0/24, 201.10.20.0/24

## Key Concepts
- Multi-area OSPF
- Virtual link through Area 2 to connect Area 3
- Route redistribution between OSPF and EIGRP on R4

## Verification
`show ip route`, `show ip ospf neighbor`,
`show ip ospf virtual-links`

## How to Open
In GNS3, use File > Import portable project.
Cisco IOS images are not included.