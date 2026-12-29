# IPv6-over-IPv4 Tunneling with RIPng (Cisco Packet Tracer)

![Topology](topology.png)

## Overview
Two IPv6 LANs communicate across an IPv4-only network
through a tunnel (Tunnel 0). RIPng exchanges the IPv6
routes over the tunnel.

## Technologies
- IPv4 and static IPv6 addressing
- IPv6-over-IPv4 tunneling
- RIPng (RIP for IPv6)
- Cisco routers and switches

## Addressing
| Segment | Network |
|---|---|
| Router4 - Router3 | 10.10.10.0/30 |
| Router3 - Router5 | 10.10.10.4/30 |
| Router4 LAN | 2000:abc:12a3:20::/64 |
| Router5 LAN | 2000:abc:12a3:30::/64 |
| Tunnel 0 | 2000:abc:12a3:25::/64 |

## Verification
`show ipv6 interface brief`, `show ipv6 route rip`,
`show interfaces tunnel 0`, ping from Laptop2 to Laptop3

## IPv6 Lab
[IPv6-over-IPv4 Tunneling with RIPng](ipv6-over-ipv4-tunnel-ripng/)

## How to Open
Download the .pkt file and open it in Cisco Packet Tracer.