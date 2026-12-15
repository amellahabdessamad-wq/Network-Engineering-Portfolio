# Network Engineering Portfolio

A curated collection of practical networking projects, labs and validation evidence by **Abdessamad Amellah**.

Focus areas: enterprise networking, WAN technologies, routing and switching, network security, MPLS VPNs and network monitoring.

## Projects

### 1. [MPLS L3VPN Multi-Site WAN](MPLS-L3VPN-Multi-Site/README.md)

A simulated service-provider network connecting two isolated enterprise customers across Tangier, Casablanca and Rabat.

**Technologies:** OSPF, MPLS, LDP, MP-BGP VPNv4, VRF, SNMPv2c, Zabbix, GNS3 and Cisco IOS.

### 2. [Secure Banking Network Infrastructure](Secure-Banking-Network/README.md)

A Cisco Packet Tracer simulation of a multi-site banking network with branch segmentation, a simulated WAN, IPsec VPN concepts, a data-centre/DMZ design and switch security.

**Technologies:** VLANs, inter-VLAN routing, OSPF, IPsec VPN, ACLs, DHCP Snooping, Port Security and SSH.

## Repository structure

```text
.
├── README.md
├── COPYRIGHT.md
├── SECURITY.md
├── MPLS-L3VPN-Multi-Site/
│   ├── README.md
│   ├── topology/
│   ├── configurations/
│   ├── screenshots/
│   └── documentation/
└── Secure-Banking-Network/
    ├── README.md
    ├── topology/
    ├── screenshots/
    ├── configurations/
    └── test-results/
```

Each project has its own documentation and supporting material. Only selected, reviewed evidence is published; full editable simulator files and unreviewed device configurations are intentionally not included in this public portfolio.

## Intellectual property and reuse

Original project materials are © 2026 Abdessamad Amellah. All rights reserved. No reuse license is granted unless explicitly stated. See [COPYRIGHT.md](COPYRIGHT.md) for the usage notice.

GitHub is a public showcase, not copy protection. Please do not reuse or claim authorship of the original diagrams, documentation, screenshots or project work.

## Security

These are educational simulations. Do not publish real credentials, enable secrets, SNMP community strings, VPN pre-shared keys, private keys or sensitive configuration data. Review simulator files before publishing.

## Author

**Abdessamad Amellah**  
Network Engineering | WAN | Routing & Switching | MPLS | Network Security | Monitoring
