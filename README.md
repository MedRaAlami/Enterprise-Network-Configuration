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

### IP Addressing Plan

The network uses separate IPv4 subnets for each department at both sites, with a dedicated point-to-point subnet connecting the two routers.

| Site | Network | VLAN | Subnet | Default Gateway |
|---|---|---|---|---|
| Site 1 | Users | VLAN 10 | `172.16.1.0/24` | `172.16.1.1` |
| Site 1 | IT | VLAN 20 | `172.16.20.0/24` | `172.16.20.1` |
| Site 2 | Users | VLAN 10 | `172.16.2.0/24` | `172.16.2.1` |
| Site 2 | IT | VLAN 20 | `172.16.30.0/24` | `172.16.30.1` |

**Inter-Router Link**

| Device | Interface | IP Address | Subnet |
|---|---|---|---|
| R0 | GigabitEthernet0/1 | `10.0.0.1` | `10.0.0.0/30` |
| R1 | GigabitEthernet0/1 | `10.0.0.2` | `10.0.0.0/30` |

Each site's router acts as the default gateway for its local VLANs. The inter-router link provides point-to-point connectivity between the two sites.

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
│   ├── 13-connectivity-tests.png
│   ├── 14-R0-routing-table.png
│   ├── 15-R0-rip-protocols.png
│   ├── 16-R1-routing-table.png
│   ├── 17-R1-rip-protocols.png
│   ├── 18-S0-vlan-brief.png
│   ├── 19-S0-trunk-status.png
│   ├── 20-S1-vlan-brief.png
│   └── 21-S1-trunk-status.png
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

## Getting Started

### Prerequisites

- Cisco Packet Tracer installed on your computer.
- Git installed on your computer (if cloning the repository).

### Clone the Repository

Open a terminal and run:

    git clone https://github.com/MedRaAlami/Enterprise-Network-Configuration.git
    cd Enterprise-Network-Configuration

### Run the Simulation

1. Open Cisco Packet Tracer.
2. Navigate to the cloned project directory.
3. Open `simulation/Network-Simulation.pkt`.
4. Explore the network topology and inspect the connected devices.
5. Test network connectivity between devices using ICMP ping.

### Explore Device Configurations

The project includes separate configuration files for each network device:

- **Routers:** `configurations/routers/`
  - `R0.txt` — Site 1 router configuration.
  - `R1.txt` — Site 2 router configuration.
- **Switches:** `configurations/switches/`
  - `S0.txt` — Site 1 switch configuration.
  - `S1.txt` — Site 2 switch configuration.

### Additional Resources

- **Project Documentation:** `docs/Network-Simulation.pdf`
- **Network Topology:** `topology/Network-Topology.mmd`
- **Screenshots & Verification Evidence:** `screenshots/`

## Testing & Validation

The network simulation was validated through the following tests and verification commands.

### Routing Verification

- `show ip route` — verifies the routing table, including connected and dynamically learned routes.
- `show ip protocols` — verifies the RIPv2 routing process and its configured networks.

### Switching Verification

- `show vlan brief` — verifies VLAN creation and access-port assignments.
- `show interfaces trunk` — verifies trunk status and allowed VLANs.

### Connectivity Verification

- DHCP address assignment — confirms that client devices receive IP configuration automatically.
- Intra-VLAN connectivity — verifies communication between devices within the same VLAN.
- Inter-VLAN connectivity — verifies routing between different VLANs.
- Inter-site connectivity — verifies communication between devices across the two sites using ICMP ping tests.

## Author

**Mohamed Rayan EL ALAMI**

Network Engineering | Enterprise Infrastructure | Cisco Networking
