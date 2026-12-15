# Secure Banking Network Infrastructure

**Conception, déploiement et sécurisation d'une infrastructure réseau bancaire multi-sites**  
**Simulation:** Cisco Packet Tracer

> Academic network simulation for learning and portfolio demonstration. This is not a production banking network or a real banking application.

## Overview

This project models a banking head office and three branches (Tangier, Salé and Rabat). It demonstrates network segmentation, routed connectivity, site-to-site VPN concepts, a data-centre/DMZ layout and Layer 2 security controls.

## Main technologies

- VLAN segmentation and trunking
- Inter-VLAN routing
- OSPF in a simulated WAN
- Site-to-site IPsec VPN
- Extended Cisco IOS ACLs
- DHCP Snooping
- Port Security
- SSH v2
- DMZ and application/database network separation

## Project materials

| Resource | Location |
|---|---|
| Editable logical topology diagram | [topology/Topology_SecureBank.mmd](topology/Topology_SecureBank.mmd) |
| Screenshot evidence index | [screenshots/README.md](screenshots/README.md) |
| Sanitized configuration policy | [configurations/README.md](configurations/README.md) |
| Test results and limitations | [test-results/README.md](test-results/README.md) |

## Validation evidence recorded

- HTTPS access to the demonstration web portal from a branch STAFF PC.
- IKE peer states observed as QM_IDLE / ACTIVE.
- IPsec SA counters observed for the configured peers.
- DHCP Snooping bindings and SSH v2 observed on SW-BR1.
- Port Security status observed on selected SW-BR1 access ports.

Some IPsec SA snapshots contained receive errors. The available evidence is not sufficient to claim that every tunnel is error-free. The Packet Tracer server interface used in the lab did not expose a working MySQL/Database service, so a real TCP/3306 database connection was not validated.

## Public release scope

This public repository contains selected documentation and a logical topology diagram. The editable Packet Tracer `.pkt` file is intentionally not published in this portfolio release. Keep the working copy in your private backup and inspect it for embedded credentials before any future sharing.

## Security and intellectual property

- Sanitize all configurations before publishing.
- Never commit passwords, enable secrets, SSH credentials or IPsec pre-shared keys.
- The web portal is demonstrative; it does not implement real banking authentication or transactions.
- Original project documentation and diagrams are copyright © 2026 Abdessamad Amellah. All rights reserved. See [the repository copyright notice](../COPYRIGHT.md).

## Author

**Abdessamad Amellah**
