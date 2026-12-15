# Validation Results

## Customer connectivity

The lab owner reported successful tests between the sites of Customer A and between the sites of Customer B.

Recorded examples include:
- Customer A: Tangier PC to 192.168.30.10 and 192.168.20.10.
- Customer B: Tangier PC to 192.168.130.10 and 192.168.120.10.

The first ICMP request in some test sequences timed out; subsequent requests received replies. This can occur during initial ARP resolution and should be described as observed rather than hidden.

## MPLS and routing checks

Screenshots and CLI outputs were used to inspect:
- LDP neighbor adjacency.
- MPLS forwarding table on PE-TANGER.
- VRF routing tables for CLIENT-A and CLIENT-B.
- VPNv4 routes for both route distinguishers on PE-CASA.

## Zabbix monitoring

PE-TANGER was added to Zabbix using the Cisco IOS by SNMP template. The captured Latest data view showed 243 items, with 236 in Normal state and 7 Not supported at that time. CPU utilization was displayed as 1%; chassis temperature and fan status were reported as normal.

This confirms SNMP collection of system/hardware data in the captured view. Do not claim interface traffic graphs or alerting outcomes unless separately tested and captured.

## Evidence to add

- Full GNS3 topology.
- LDP neighbor and MPLS forwarding table.
- CLIENT-A and CLIENT-B VRF route tables.
- VPNv4 BGP table.
- Inter-site ping tests.
- Zabbix Latest data for PE-TANGER.

## Limitations

Results describe one lab run and are not a production SLA or performance benchmark. Record date, device, command and outcome when adding new evidence.
