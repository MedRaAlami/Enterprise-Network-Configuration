# Enterprise Network Configuration

An enterprise network simulation developed using Cisco Packet Tracer, featuring VLAN segmentation, inter-VLAN routing, DHCP services, and dynamic routing with RIPv2.

## Project Overview

This project demonstrates the design and configuration of a multi-site enterprise network infrastructure. It connects two separate sites through routers while implementing VLAN-based segmentation, centralized network services at each site, and dynamic routing.

The network is designed to provide logical separation between user and IT departments while maintaining communication within and between sites.

## Network Architecture

The simulated infrastructure consists of two interconnected enterprise sites. Each site uses a dedicated router and Layer 2 switch to provide network connectivity and VLAN segmentation.

Each site implements two logical networks:

| VLAN | Department | Purpose |
|---|---|---|
| VLAN 10 | Users | User workstation connectivity |
| VLAN 20 | IT | IT department connectivity |

Inter-VLAN communication is implemented using Router-on-a-Stick, with IEEE 802.1Q trunking between each router and its associated switch.

The two site routers communicate over a point-to-point network using RIPv2 for dynamic route exchange.

## Technologies & Protocols

- **Cisco Packet Tracer** — Network simulation
- **Cisco 2911 Routers** — Inter-site routing and inter-VLAN routing
- **Cisco 2960 Switches** — Layer 2 switching
- **VLANs** — Network segmentation
- **IEEE 802.1Q** — VLAN trunking
- **Router-on-a-Stick** — Inter-VLAN routing
- **DHCP** — Dynamic IP address allocation
- **RIPv2** — Dynamic routing

## Network Features

- Two interconnected enterprise sites.
- VLAN 10 — Users.
- VLAN 20 — IT.
- Router-on-a-Stick configuration.
- DHCP address allocation.
- RIPv2 with automatic summarization disabled.
- Inter-site connectivity.

## Repository Structure

```text
Enterprise-Network-Configuration/
├── configurations/
│   ├── routers/
│   └── switches/
├── docs/
│   └── Network-Simulation.pdf
├── screenshots/
├── simulation/
│   └── Network-Simulation.pkt
└── topology/
```

## Project Files

| File | Description |
|---|---|
| [Network Simulation](simulation/Network-Simulation.pkt) | Cisco Packet Tracer simulation |
| [Project Documentation](docs/Network-Simulation.pdf) | Technical project report |

## Testing & Validation

The simulation was validated through:

- DHCP address assignment.
- Intra-VLAN connectivity.
- Inter-VLAN connectivity.
- Inter-site connectivity using ICMP ping tests.

## Author

**Mohamed Rayan EL ALAMI**

Network Engineering | Enterprise Infrastructure | Cisco Networking
