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

### Network Topology

The following diagram illustrates the two-site enterprise network architecture, including VLAN segmentation, 802.1Q trunking, and inter-site routing using RIPv2.

```mermaid
flowchart TB
    subgraph SITE1["SITE 1"]
        R0["R0 - Cisco 2911"]
        S0["S0 - Cisco 2960"]
        V10A["VLAN 10 - USERS"]
        V20A["VLAN 20 - IT"]

        R0 ---|"802.1Q trunk"| S0
        S0 --- V10A
        S0 --- V20A
    end

    subgraph SITE2["SITE 2"]
        R1["R1 - Cisco 2911"]
        S1["S1 - Cisco 2960"]
        V10B["VLAN 10 - USERS"]
        V20B["VLAN 20 - IT"]

        R1 ---|"802.1Q trunk"| S1
        S1 --- V10B
        S1 --- V20B
    end

    R0 ---|"G0/1 - 10.0.0.0/30 - RIPv2"| R1
```

## Screenshots & Evidence

The following screenshots document the network implementation and validation in Cisco Packet Tracer.

### 1. Network Topology

![Complete Enterprise Network Topology](screenshots/01-network-topology.png)

### 2. Router Configurations

**R0 — Site 1**

![R0 Interface Configuration](screenshots/02-router-R0.png)
![R0 DHCP Configuration](screenshots/03-router-R0-dhcp.png)
![R0 RIPv2 Configuration](screenshots/04-router-R0-rip.png)

**R1 — Site 2**

![R1 Interface Configuration](screenshots/05-router-R1.png)
![R1 DHCP Configuration](screenshots/06-router-R1-dhcp.png)
![R1 RIPv2 Configuration](screenshots/07-router-R1-rip.png)

### 3. Switch Configurations

**S0 — Site 1**

![S0 VLAN and Access Port Configuration](screenshots/08-switch-S0-1.png)
![S0 Trunk Configuration](screenshots/09-switch-S0-2.png)

**S1 — Site 2**

![S1 VLAN and Access Port Configuration](screenshots/10-switch-S1-1.png)
![S1 Trunk Configuration](screenshots/11-switch-S1-2.png)

### 4. DHCP Validation

![DHCP Client Address Assignment](screenshots/12-dhcp-assignments.png)

### 5. Connectivity Validation

![ICMP Connectivity Tests](screenshots/13-connectivity-tests.png)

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
│   │   ├── R0.txt
│   │   └── R1.txt
│   └── switches/
│       ├── S0.txt
│       └── S1.txt
├── docs/
│   └── Network-Simulation.pdf
├── screenshots/
│   ├── 01-network-topology.png
│   ├── 02-router-R0.png
│   ├── 03-router-R0-dhcp.png
│   ├── 04-router-R0-rip.png
│   ├── 05-router-R1.png
│   ├── 06-router-R1-dhcp.png
│   ├── 07-router-R1-rip.png
│   ├── 08-switch-S0-1.png
│   ├── 09-switch-S0-2.png
│   ├── 10-switch-S1-1.png
│   ├── 11-switch-S1-2.png
│   ├── 12-dhcp-assignments.png
│   └── 13-connectivity-tests.png
├── simulation/
│   └── Network-Simulation.pkt
└── topology/
    └── Network-Topology.mmd
```

## Project Files

| File | Description |
|---|---|
| [Network Simulation](simulation/Network-Simulation.pkt) | Cisco Packet Tracer simulation |
| [Project Documentation](docs/Network-Simulation.pdf) | Technical project report |
| [Router Configurations](configurations/routers/) | R0 and R1 configurations |
| [Switch Configurations](configurations/switches/) | S0 and S1 configurations |
| [Network Topology](topology/Network-Topology.mmd) | Mermaid topology source |

## Testing & Validation

The simulation was validated through:

- DHCP address assignment.
- Intra-VLAN connectivity.
- Inter-VLAN connectivity.
- Inter-site connectivity using ICMP ping tests.

## Author

**Mohamed Rayan EL ALAMI**

Network Engineering | Enterprise Infrastructure | Cisco Networking
