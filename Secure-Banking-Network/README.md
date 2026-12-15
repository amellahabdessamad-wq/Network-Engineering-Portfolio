# Secure Banking Network Infrastructure

**Conception, déploiement et sécurisation d'une infrastructure réseau bancaire multi-sites**  
**Simulation:** Cisco Packet Tracer

## Overview

This academic project models a banking head office and three branches (Tangier, Salé and Rabat). It demonstrates network segmentation, routed connectivity, site-to-site VPN concepts, a data-centre/DMZ layout and Layer 2 security controls.

> This is a learning simulation, not a production banking network or a real banking application.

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

## Project files

| Resource | Location |
|---|---|
| Editable network topology | [03_Topology/Topology_SecureBank.mmd](../03_Topology/Topology_SecureBank.mmd) |
| Screenshot evidence index | [04_Screenshots/README.md](../04_Screenshots/README.md) |
| Sanitized configuration policy | [05_Configurations/README.md](../05_Configurations/README.md) |
| Test results and limitations | [06_Test_Results/README.md](../06_Test_Results/README.md) |

The supporting folders are currently kept at the repository root for compatibility with existing links. They belong to this Secure Banking project.

## Validation evidence recorded

- HTTPS access to the demonstration web portal from a branch STAFF PC.
- IKE peer states observed as QM_IDLE / ACTIVE.
- IPsec SA counters observed for the configured peers.
- DHCP Snooping bindings and SSH v2 observed on SW-BR1.
- Port Security status observed on selected SW-BR1 access ports.

Some IPsec SA snapshots contained receive errors. The available evidence is not sufficient to claim that every tunnel is error-free. The Packet Tracer server interface used in the lab did not expose a working MySQL/Database service, so a real TCP/3306 database connection was not validated.

## Security and publication notes

- Sanitize all configurations before publishing.
- Never commit passwords, enable secrets, SSH credentials or IPsec pre-shared keys.
- Review the Packet Tracer file for embedded credentials before adding it to the public repository.
- The web portal is demonstrative; it does not implement real banking authentication or transactions.

## Author

**Abdessamad Amellah**
