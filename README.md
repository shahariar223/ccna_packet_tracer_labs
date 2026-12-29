# CCNA Networking Labs: Cisco Packet Tracer and GNS3

A collection of hands-on networking labs built during my CCNA training at **Techlight IT Solution**, which I have now completed. The labs cover switching, routing, IP services, network security and wireless. Alongside the simulators, I have also practised on physical Cisco routers.

## Contents
- [Technical Skills](#technical-skills)
- [Featured Labs](#featured-labs)
- [Lab Index](#lab-index)
- [How to Open](#how-to-open)
- [Author](#author)

## Technical Skills

| Area | Topics |
|---|---|
| **Fundamentals** | OSI model, IPv4 and IPv6 addressing, subnetting, VLSM, classful and classless addressing |
| **Switching** | VLANs, 802.1Q trunking, inter-VLAN routing, STP, EtherChannel (LACP and PAgP) |
| **Routing** | Static routing, RIP, RIPng, OSPF (multi-area, authentication, virtual link), EIGRP, route redistribution, IPv6-over-IPv4 tunneling |
| **IP Services** | NAT and PAT, DHCP, NTP, Syslog |
| **Security** | Secure passwords, SSH, local and server-based AAA (TACACS+), ACLs, zone-based policy firewall |
| **Wireless** | Basic wireless network configuration |
| **Tools and Hardware** | Cisco Packet Tracer, GNS3, Cisco IOS CLI, physical Cisco routers |

## Featured Labs

### 1. Enterprise Network: OSPF, SSH, TACACS+, DHCP, NTP and Syslog

![Enterprise network topology](images/enterprise%20network%202.png)

[Open the lab file](04-security/ospf-ssh-tacacs-dhcp-ntp-syslog.pkt)

### 2. Multi-Area OSPF with EIGRP (GNS3)

![Multi-area OSPF and EIGRP topology](gns3-multi-area-ospf-eigrp/topology.png)

- Seven-router topology built in GNS3
- Multi-area OSPF (Areas 0, 1, 2 and 3)
- Virtual link connecting Area 3 to the backbone
- EIGRP 10 domain with route redistribution

[Open the project file](gns3-multi-area-ospf-eigrp/multi-area-ospf-eigrp.gns3)

### 3. Two-Site Network with VLAN, OSPF and NAT

![Two-site network topology](two-site-ospf-nat-vlan/OSPF%20VLAN%20NAT.png)

- VLAN segmentation with 802.1Q trunking
- EtherChannel (PAgP) and STP redundancy
- Router-on-a-stick inter-VLAN routing
- OSPF over a serial WAN link
- NAT overload (PAT) for access to an external server

[Open the lab file](two-site-ospf-nat-vlan/two-site-ospf-nat.pkt)

### 4. IPv6-over-IPv4 Tunneling with RIPng

![IPv6 over IPv4 tunnel topology](IPv6_Over_IPv4_Tunnel_RIPng_Lab/topology.png)

- Static IPv6 addressing on two LANs
- IPv6-over-IPv4 tunnel across an IPv4 network
- RIPng routing over the tunnel

[Open the lab folder](IPv6_Over_IPv4_Tunnel_RIPng_Lab/)

## Lab Index

### 01 Switching
| Lab | File |
|---|---|
| VLAN basics | [vlan-basics.pkt](01-switching/vlan-basics.pkt) |
| Inter-VLAN routing | [inter-vlan-routing.pkt](01-switching/inter-vlan-routing.pkt) |
| EtherChannel (LACP and PAgP) | [lacp-pagp-etherchannel.pkt](01-switching/lacp-pagp-etherchannel.pkt) |

### 02 Routing
| Lab | File |
|---|---|
| Static routing | [static-routing.pkt](02-routing/static-routing.pkt) |
| OSPF configuration | [ospf-basic.pkt](02-routing/ospf-basic.pkt) |
| OSPF authentication | [ospf-authentication.pkt](02-routing/ospf-authentication.pkt) |
| IPv6-over-IPv4 tunneling with RIPng | [Lab folder](IPv6_Over_IPv4_Tunnel_RIPng_Lab/) |

### 03 IP Services
| Lab | File |
|---|---|
| NAT static and dynamic | [nat-static-dynamic.pkt](03-ip-services/nat-static-dynamic.pkt) |
| OSPF with NAT, ACL and DHCP | [ospf-nat-acl-dhcp.pkt](03-ip-services/ospf-nat-acl-dhcp.pkt) |
| Syslog and NTP | [syslog-ntp.pkt](03-ip-services/syslog-ntp.pkt) |
| Two-site network with VLAN, OSPF and NAT | [two-site-ospf-nat.pkt](two-site-ospf-nat-vlan/two-site-ospf-nat.pkt) |

### 04 Security
| Lab | File |
|---|---|
| Secure passwords and SSH | [secure-passwords-ssh.pkt](04-security/secure-passwords-ssh.pkt) |
| Local AAA for console and VTY | [local-aaa-console-vty.pkt](04-security/local-aaa-console-vty.pkt) |
| Server-based authentication | [server-based-authentication.pkt](04-security/server-based-authentication.pkt) |
| Extended ACLs, scenario 1 | [extended-acl-scenario-1.pkt](04-security/extended-acl-scenario-1.pkt) |
| Extended ACLs, scenario 2 | [extended-acl-scenario-2.pkt](04-security/extended-acl-scenario-2.pkt) |
| Zone-based policy firewall | [zone-based-firewall.pkt](04-security/zone-based-firewall.pkt) |
| Zone ACL with VLANs | [zone-acl-vlan.pkt](04-security/zone-acl-vlan.pkt) |
| OSPF with SSH, TACACS+, DHCP, NTP and Syslog | [ospf-ssh-tacacs-dhcp-ntp-syslog.pkt](04-security/ospf-ssh-tacacs-dhcp-ntp-syslog.pkt) |

### 05 Wireless
| Lab | File |
|---|---|
| Wireless configuration | [wireless.pkt](05-wireless/wireless.pkt) |

### 06 GNS3
| Lab | File |
|---|---|
| Multi-area OSPF with EIGRP | [multi-area-ospf-eigrp.gns3](gns3-multi-area-ospf-eigrp/multi-area-ospf-eigrp.gns3) |

## How to Open

**Packet Tracer labs (`.pkt`)**
1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a Cisco Networking Academy account).
2. Download a `.pkt` file from this repository.
3. Open it and use the CLI on each device to inspect the configuration.

**GNS3 lab (`.gns3`)**
1. Install GNS3.
2. Add your own licensed Cisco IOS image (images are not included in this repository).
3. Open the project file and start all devices.

## Author

**Md. Shahariar Sultan**  
Network Administration and Cybersecurity | CCNA trained | CRTA certified

[LinkedIn](https://linkedin.com/in/shahariarsultan) · [shahariarsultan321@gmail.com](mailto:shahariarsultan321@gmail.com)
