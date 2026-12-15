# Network Engineering Portfolio

A curated collection of practical networking projects, labs, configurations and validation evidence by **Abdessamad Amellah**.

Focus areas: enterprise networking, WAN technologies, routing and switching, network security, MPLS VPNs and network monitoring.

## Projects

### 1. [MPLS L3VPN Multi-Site WAN](MPLS-L3VPN-Multi-Site/README.md)

A simulated service-provider network connecting two isolated enterprise customers across Tangier, Casablanca and Rabat.

**Technologies:** OSPF, MPLS, LDP, MP-BGP VPNv4, VRF, SNMPv2c, Zabbix, GNS3 and Cisco IOS.

<sub>Topology preview</sub>

![MPLS L3VPN topology](MPLS-L3VPN-Multi-Site/topology/mpls-l3vpn-topology.png)

### 2. [Secure Banking Network Infrastructure](Secure-Banking-Network/README.md)

A Cisco Packet Tracer simulation of a multi-site banking network with branch segmentation, a simulated WAN, IPsec VPN concepts, a data-centre/DMZ design and switch security.

**Technologies:** VLANs, inter-VLAN routing, OSPF, IPsec VPN, ACLs, DHCP Snooping, Port Security and SSH.

## Repository structure

```text
.
├── README.md
├── MPLS-L3VPN-Multi-Site/
│   ├── README.md
│   ├── topology/
│   ├── configurations/
│   ├── screenshots/
│   └── documentation/
├── Secure-Banking-Network/
│   └── README.md
├── 03_Topology/
├── 04_Screenshots/
├── 05_Configurations/
└── 06_Test_Results/
```

The numbered folders at the root contain supporting material for the Secure Banking project and are retained to preserve existing paths. They can be moved into its project folder during a separate cleanup.

## Engineering approach

Each project documents its objective, topology, addressing, design choices, implementation, validation evidence and known limitations.

## Security

These are educational simulations. Do not publish real credentials, enable secrets, SNMP community strings, VPN pre-shared keys, private keys or sensitive configuration data. Review simulator files before publishing.

## Author

**Abdessamad Amellah**  
Network Engineering | WAN | Routing & Switching | MPLS | Network Security | Monitoring
