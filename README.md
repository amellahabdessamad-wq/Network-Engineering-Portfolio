# Network Engineering Portfolio

A curated collection of practical networking projects, labs, configurations and validation evidence by **Abdessamad Amellah**.

My focus areas are enterprise networking, WAN technologies, routing and switching, network security, MPLS VPNs and network monitoring.

## Projects

### 1. [MPLS L3VPN Multi-Site WAN](MPLS-L3VPN-Multi-Site/README.md)
A simulated service-provider network connecting two isolated enterprise customers across Tangier, Casablanca and Rabat.

**Technologies:** OSPF, MPLS, LDP, MP-BGP VPNv4, VRF, SNMPv2c, Zabbix, GNS3 and Cisco IOS.

**Status:** Core connectivity, customer VRF separation and PE-TANGER SNMP monitoring validated. The project README records observed evidence and monitoring limitations.

### 2. [Secure Banking Network Infrastructure](Secure-Banking-Network/README.md)
A Cisco Packet Tracer simulation of a multi-site banking network with branch segmentation, a simulated WAN, IPsec VPNs, a data-centre/DMZ design and switch security.

**Technologies:** VLANs, inter-VLAN routing, OSPF, IPsec VPN, ACLs, DHCP Snooping, Port Security and SSH.

**Status:** Simulation and selected validation evidence documented. See the project README for limitations and the scope of the available tests.

## Repository map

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
│   └── Topology_SecureBank.mmd
├── 04_Screenshots/
│   └── README.md
├── 05_Configurations/
│   └── README.md
└── 06_Test_Results/
    └── README.md
```

The numbered folders at the repository root currently contain supporting material for the Secure Banking project. They are retained to avoid breaking existing links while the project assets are consolidated.

## Engineering approach

Each project aims to document:
1. Objective and requirements.
2. Logical topology and addressing plan.
3. Technologies and design decisions.
4. Implementation notes and sanitized configurations.
5. Connectivity, security and monitoring validation.
6. Screenshots and known limitations.

## Security

This is an educational portfolio. Do not publish real credentials, enable secrets, SNMP community strings, VPN pre-shared keys, private keys or sensitive configuration data. Review simulator files before committing them.

## Author

**Abdessamad Amellah**  
Network Engineering | WAN | Routing & Switching | MPLS | Network Security | Monitoring
