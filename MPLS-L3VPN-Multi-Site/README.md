# Secure Multi-Site MPLS L3VPN Infrastructure

**Design and implementation of a multi-customer MPLS Layer 3 VPN WAN with SNMP-based monitoring.**

> Academic simulation and portfolio project. This repository documents a lab built with GNS3, Cisco IOS routers and Zabbix. It is not a production carrier configuration.

## Project overview

This lab simulates a service-provider MPLS network connecting two separate enterprise customers across three sites: **Tangier, Casablanca and Rabat**.

The provider network uses an OSPF underlay, MPLS/LDP label switching and MP-BGP VPNv4 to distribute customer VPN routes between Provider Edge (PE) routers. Separate VRFs keep the two customers' routing tables isolated.

A Zabbix server monitors the Tangier PE router through SNMPv2c.

## Topology

- **Customer A:** Tangier, Casablanca and Rabat.
- **Customer B:** Tangier, Casablanca and Rabat.
- **Provider core:** PE and P routers connecting the three locations.
- **Customer edge:** CE routers connect each customer site to its PE router.
- **Monitoring:** Ubuntu VM running Zabbix, connected to PE-TANGER through a management network.

_Add the final GNS3 topology screenshot to `screenshots/topology.png`._

## Technologies

| Technology | Role in the lab |
|---|---|
| OSPF | IGP / provider-core reachability |
| MPLS | Label switching across the provider core |
| LDP | Label distribution between provider routers |
| MP-BGP VPNv4 | Distribution of VPN routes between PE routers |
| VRF | Separate routing tables for each customer |
| Static routing | CE–PE customer-site routing |
| SNMPv2c | Router monitoring protocol |
| Zabbix 7.0 | Monitoring and item collection |
| GNS3 / Cisco IOS | Network emulation |

## Addressing overview

### Customer A

| Site | Customer LAN | CE–PE link |
|---|---|---|
| Tangier | `192.168.10.0/24` | `10.10.10.0/30` |
| Casablanca | `192.168.20.0/24` | `10.20.20.0/30` |
| Rabat | `192.168.30.0/24` | `10.30.30.0/30` |

### Customer B

| Site | Customer LAN | CE–PE link |
|---|---|---|
| Tangier | `192.168.110.0/24` | `10.110.10.0/30` |
| Casablanca | `192.168.120.0/24` | `10.120.20.0/30` |
| Rabat | `192.168.130.0/24` | `10.130.30.0/30` |

### VPN identifiers

| Customer | VRF | RD / RT |
|---|---|---|
| Customer A | `CLIENT-A` | `65000:100` |
| Customer B | `CLIENT-B` | `65000:200` |

Provider loopbacks used in the lab:

| Router | Loopback0 |
|---|---|
| PE-TANGER | `10.255.0.1/32` |
| P-TANGER | `10.255.0.2/32` |
| P-CASA | `10.255.0.3/32` |
| PE-CASA | `10.255.0.4/32` |
| PE-RABAT | `10.255.0.5/32` |
| P-RABAT | `10.255.0.6/32` |

## Implementation and validation

The following checks were performed in the lab:

- Verified MPLS LDP neighbor adjacency.
- Inspected the MPLS forwarding table on PE-TANGER.
- Checked the separate routing tables for `CLIENT-A` and `CLIENT-B`.
- Inspected the VPNv4 BGP table on PE-CASA, including routes under both route distinguishers.
- Tested connectivity between sites within Customer A and within Customer B.
- Tested customer separation between the two VRFs.
- Enabled SNMP read-only access on PE-TANGER and successfully queried its system information from Ubuntu using `snmpwalk`.
- Added PE-TANGER to Zabbix using the **Cisco IOS by SNMP** template.

### Monitoring evidence

At the time of the captured Zabbix view, the Cisco IOS template had discovered **243 items** for PE-TANGER: **236 in Normal state** and **7 Not supported**. CPU utilization was displayed as **1%** and the chassis temperature status and fan statuses were reported as normal.

The SNMP test returned the device name `PE-TANGER` and Cisco IOS version `12.4(25d)`.

> The current monitoring evidence confirms SNMP system and hardware data collection. Interface traffic graphs should only be claimed after they have been separately verified.

## Screenshots

Add your own captures from the running lab:

| File | Evidence |
|---|---|
| `screenshots/topology.png` | Full GNS3 topology |
| `screenshots/mpls-ldp.png` | LDP neighbor and MPLS forwarding table |
| `screenshots/vrf-client-a.png` | Customer A VRF routing table |
| `screenshots/vrf-client-b.png` | Customer B VRF routing table |
| `screenshots/vpnv4-bgp.png` | MP-BGP VPNv4 routes |
| `screenshots/connectivity-tests.png` | Inter-site ping tests |
| `screenshots/zabbix-latest-data.png` | PE-TANGER SNMP monitoring |

## Repository structure

```text
MPLS-L3VPN-Multi-Site/
├── README.md
├── topology/
│   └── (GNS3 project export and topology diagram)
├── configurations/
│   └── (sanitized router configuration excerpts)
├── screenshots/
│   └── (topology, CLI evidence, ping tests and Zabbix)
└── documentation/
    └── (addressing plan and implementation notes)
```

## Notes and security

- This is a simulated learning environment, not a production network.
- Router configurations must be reviewed and sanitized before publication.
- Do not publish SNMP community strings, passwords, VPN pre-shared keys, private keys or other secrets.
- The SNMP community used in the lab is intentionally not reproduced in this README.

## Author

**Abdessamad Amellah**  
Network Engineering | WAN | Routing & Switching | MPLS | Network Monitoring
