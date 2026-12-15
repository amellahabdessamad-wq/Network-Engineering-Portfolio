# MPLS L3VPN Addressing Plan

This table records the lab addressing currently documented in the project README.

## Customer A

| Site | LAN | CE–PE transit |
|---|---|---|
| Tangier | 192.168.10.0/24 | 10.10.10.0/30 |
| Casablanca | 192.168.20.0/24 | 10.20.20.0/30 |
| Rabat | 192.168.30.0/24 | 10.30.30.0/30 |

## Customer B

| Site | LAN | CE–PE transit |
|---|---|---|
| Tangier | 192.168.110.0/24 | 10.110.10.0/30 |
| Casablanca | 192.168.120.0/24 | 10.120.20.0/30 |
| Rabat | 192.168.130.0/24 | 10.130.30.0/30 |

## VRF identifiers

| Customer | VRF | RD / RT |
|---|---|---|
| Customer A | CLIENT-A | 65000:100 |
| Customer B | CLIENT-B | 65000:200 |

## Provider loopbacks

| Router | Loopback0 |
|---|---|
| PE-TANGER | 10.255.0.1/32 |
| P-TANGER | 10.255.0.2/32 |
| P-CASA | 10.255.0.3/32 |
| PE-CASA | 10.255.0.4/32 |
| PE-RABAT | 10.255.0.5/32 |
| P-RABAT | 10.255.0.6/32 |

> Before publishing configuration files, cross-check every interface address against the final running configuration. This document summarizes the recorded design and is not a substitute for sanitized device configurations.
