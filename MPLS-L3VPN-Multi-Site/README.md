# MPLS L3VPN Multi-Site WAN Infrastructure

**Design and implementation of a multi-customer MPLS Layer 3 VPN WAN with SNMP-based monitoring.**

> Academic simulation and portfolio project built with GNS3, Cisco IOS and Zabbix. It is not a production carrier configuration.

## Overview

This lab simulates a service-provider MPLS network connecting two separate enterprise customers across **Tangier, Casablanca and Rabat**.

The provider network uses an OSPF underlay, MPLS/LDP label switching and MP-BGP VPNv4 to distribute customer VPN routes between Provider Edge (PE) routers. Separate VRFs keep the two customers' routing tables isolated.

Zabbix monitors PE-TANGER through SNMP, including system/hardware data and interface traffic items/graphs.

## Network topology

![MPLS L3VPN multi-site topology](topology/mpls-l3vpn-topology.png)

- **Customer A:** Tangier, Casablanca and Rabat.
- **Customer B:** Tangier, Casablanca and Rabat.
- **Provider core:** PE and P routers connecting the three locations.
- **Customer edge:** CE routers connect each customer site to its PE router.
- **Monitoring:** Ubuntu VM running Zabbix, connected to PE-TANGER through a management network.

## Technologies

| Technology | Role |
|---|---|
| OSPF | Provider-core reachability (underlay) |
| MPLS | Label switching across provider core |
| LDP | Label distribution |
| MP-BGP VPNv4 | VPN route exchange between PE routers |
| VRF | Separate customer routing tables |
| Static routing | CE–PE customer-site routing |
| SNMPv2c | Router monitoring |
| Zabbix 7.0 | Monitoring, item collection and graphs |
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

### Provider loopbacks

| Router | Loopback0 |
|---|---|
| PE-TANGER | `10.255.0.1/32` |
| P-TANGER | `10.255.0.2/32` |
| P-CASA | `10.255.0.3/32` |
| PE-CASA | `10.255.0.4/32` |
| PE-RABAT | `10.255.0.5/32` |
| P-RABAT | `10.255.0.6/32` |

See [the detailed addressing plan](documentation/ADDRESSING-PLAN.md).

## Implementation and validation

The following checks were performed in the lab:

- Verified MPLS LDP neighbor adjacency.
- Inspected the MPLS forwarding table on PE-TANGER.
- Checked separate routing tables for `CLIENT-A` and `CLIENT-B`.
- Inspected the VPNv4 BGP table on PE-CASA, including routes under both route distinguishers.
- Tested connectivity between sites within Customer A and within Customer B.
- Tested customer separation between the two VRFs.
- Queried PE-TANGER system information from Ubuntu using `snmpwalk`.
- Added PE-TANGER to Zabbix using the **Cisco IOS by SNMP** template.
- Observed interface Bits sent and Bits received graphs in Zabbix.

### Selected validation evidence

**Inter-site connectivity — Customer A and Customer B**

![Customer A connectivity tests](screenshots/connectivity-client-a-tangier.png)

![Customer B connectivity tests](screenshots/connectivity-client-b-tangier.png)

**MPLS forwarding and LDP**

![MPLS forwarding table](screenshots/mpls-forwarding-table.png)

![MPLS LDP neighbor](screenshots/mpls-ldp-neighbor.png)

**VRF and MP-BGP VPNv4**

![CLIENT-A VRF on PE-TANGER](screenshots/vrf-client-a-pe-tanger.png)

![CLIENT-B VRF on PE-TANGER](screenshots/vrf-client-b-pe-tanger.png)

![MP-BGP VPNv4 routes](screenshots/mp-bgp-vpnv4-routes.png)

**Zabbix interface monitoring**

![Zabbix Bits sent graph](screenshots/zabbix-interface-bits-sent.png)

![Zabbix Bits received graph](screenshots/zabbix-interface-bits-received.png)

At the time of the captured Zabbix Latest data view, the Cisco IOS template had discovered **243 items** for PE-TANGER: **236 Normal** and **7 Not supported**. CPU utilization was displayed as **1%**, while chassis temperature and fan statuses were reported as normal.

The SNMP walk returned the device name `PE-TANGER` and Cisco IOS version `12.4(25d)`.

> These screenshots document a lab test run. The first ICMP request in some sequences timed out, while subsequent requests succeeded. The Zabbix graph captures show interface traffic data; they are not a performance benchmark or production SLA.

## Repository structure

```text
MPLS-L3VPN-Multi-Site/
├── README.md
├── topology/
│   └── mpls-l3vpn-topology.png
├── configurations/
│   └── README.md
├── screenshots/
│   ├── connectivity-client-a-tangier.png
│   ├── connectivity-client-b-tangier.png
│   ├── mpls-forwarding-table.png
│   ├── mpls-ldp-neighbor.png
│   ├── mp-bgp-vpnv4-routes.png
│   ├── vrf-client-a-pe-rabat.png
│   ├── vrf-client-a-pe-tanger.png
│   ├── vrf-client-b-pe-tanger.png
│   ├── zabbix-interface-bits-received.png
│   └── zabbix-interface-bits-sent.png
└── documentation/
    ├── ADDRESSING-PLAN.md
    └── VALIDATION-RESULTS.md
```

## Security and limitations

- This is a simulated learning environment, not a production network.
- Router configurations must be reviewed and sanitized before publication.
- Do not publish SNMP community strings, passwords, VPN pre-shared keys, private keys or other secrets.
- The SNMP community used in the lab is intentionally not reproduced in this README.
- Only PE-TANGER is represented in the submitted Zabbix screenshots; do not assume all provider routers are monitored.

## Author

**Abdessamad Amellah**  
Network Engineering | WAN | Routing & Switching | MPLS | Network Monitoring
