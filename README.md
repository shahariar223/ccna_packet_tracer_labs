# CCNA Packet Tracer Labs

Hands-on Cisco Packet Tracer labs completed during my CCNA training at Techlight IT Solution. The labs cover switching, routing, IP services, and network security.

## Skills Demonstrated
- **Switching:** VLANs, inter-VLAN routing, EtherChannel (LACP and PAgP)
- **Routing:** Static routing, OSPF, OSPF authentication
- **IP Services:** NAT (static and dynamic), DHCP, NTP, Syslog
- **Security:** Secure passwords and SSH, local and server-based AAA (TACACS+), extended ACLs, zone-based policy firewall
- **Wireless:** Basic wireless network configuration

## Featured Lab: OSPF, SSH, TACACS+, DHCP, NTP and Syslog

![Enterprise network topology](images/enterprise%20network%202.png)

## Featured Lab: Multi-Area OSPF with EIGRP (GNS3)

![Multi-area OSPF and EIGRP topology](gns3-multi-area-ospf-eigrp/topology.png)

- Seven-router topology built in GNS3
- Multi-area OSPF (Areas 0, 1, 2 and 3)
- Virtual link to connect Area 3 to the backbone
- EIGRP 10 domain with route redistribution

[Open the project file](gns3-multi-area-ospf-eigrp/multi-area-ospf-eigrp.gns3)

## Featured Lab: Two-Site Network with VLAN, OSPF and NAT

![Two-site network topology](two-site-ospf-nat-vlan/OSPF%20VLAN%20NAT.png)

- VLAN segmentation with 802.1Q trunking
- EtherChannel (PAgP) and STP redundancy
- Router-on-a-stick inter-VLAN routing
- OSPF over a serial WAN link
- NAT overload (PAT) for access to an external server

[Open the lab file](two-site-ospf-nat-vlan/two-site-ospf-nat.pkt)

## Labs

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

### 03 IP Services
| Lab | File |
|---|---|
| NAT static and dynamic | [nat-static-dynamic.pkt](03-ip-services/nat-static-dynamic.pkt) |
| OSPF with NAT, ACL, and DHCP | [ospf-nat-acl-dhcp.pkt](03-ip-services/ospf-nat-acl-dhcp.pkt) |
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
| OSPF with SSH, TACACS+, DHCP, NTP, Syslog | [ospf-ssh-tacacs-dhcp-ntp-syslog.pkt](04-security/ospf-ssh-tacacs-dhcp-ntp-syslog.pkt) |

### 05 Wireless
| Lab | File |
|---|---|
| Wireless configuration | [wireless.pkt](05-wireless/wireless.pkt) |

### 06 GNS3
| Lab | File |
|---|---|
| Multi-area OSPF with EIGRP | [multi-area-ospf-eigrp.gns3](gns3-multi-area-ospf-eigrp/multi-area-ospf-eigrp.gns3) |

## How to Open
1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a Cisco Networking Academy account).
2. Download a `.pkt` file from this repository.
3. Open it in Packet Tracer and use the CLI on each device to inspect the configuration.

## Author
**Md. Shahariar Sultan**  
Network Administration and Cybersecurity | CCNA trained | CRTA certified  
[LinkedIn](https://linkedin.com/in/shahariarsultan) · shahariarsultan321@gmail.com
