# Topology

![Topology](images/topology.svg)

The original Packet Tracer view is in [../screenshots/01-network-diagram.png](../screenshots/01-network-diagram.png).

## Devices

| Device | Model | Role | Address |
|--------|-------|------|---------|
| WLC | Cisco WLC-2504 | Wireless LAN controller, manages the APs and the WLAN | `192.168.1.2` (management) |
| Switch | Cisco 2960 (24 ports) | Connects every wired device | n/a |
| DHCP server | Server-PT | Leases addresses to APs and clients | `192.168.1.5` |
| PC3 | PC-PT | Management PC for the controller web interface | `192.168.1.10` |
| AP1, AP2 | AIR-CAP3702I-A-K9 | Lightweight APs, one per coverage area | `192.168.1.20`, `192.168.1.21` (DHCP) |
| Laptop1, Laptop2 | Laptop-PT + WPC300N | Wireless clients | DHCP |
| Smartphone0, Smartphone1 | Smartphone-PT | Wireless clients | DHCP |

## Subnet

`192.168.1.0/24`, gateway `192.168.1.1`, DNS `4.4.4.4`. The DHCP pool starts at `192.168.1.20` and allows up to 200 users, so the static addresses `.2`, `.5` and `.10` sit safely outside it.

## Wiring

- Switch ↔ AP1, AP2, DHCP server, WLC and PC3
- Clients connect wirelessly to the AP in their coverage area
