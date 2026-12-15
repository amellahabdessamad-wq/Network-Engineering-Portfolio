# MPLS L3VPN Topology

The full GNS3 topology diagram is available here:

![MPLS L3VPN multi-site topology](mpls-l3vpn-topology.png)

It depicts two customer networks (CLIENT-A and CLIENT-B), each with Tangier, Casablanca and Rabat sites, connected through a provider MPLS core.

The provider core includes PE and P routers, with OSPF, MPLS/LDP and MP-BGP VPNv4. A management connection links PE-TANGER to the Zabbix monitoring environment.

The image is a topology diagram, not an exported, editable GNS3 project file.
