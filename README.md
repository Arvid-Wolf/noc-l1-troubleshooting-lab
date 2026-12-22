# NOC L1 Troubleshooting Lab (Cisco Packet Tracer)
## Stage 0. Physical Build & Inventory (L1)

Topology screenshot: `screenshots/01-topology.png`  
Baseline lab file: `noc-l1-lab-baseline.pkt`

At this stage, the physical topology is wired in Cisco Packet Tracer with port labels enabled (`Always Show Port Labels`). Access and trunk links on `SW1` and `SW2` are up (green), while the router interfaces on `R1` and `R2` remain administratively down (red) until L3 configuration.

### Network Devices

| Name | Model / Type | Role in Lab | Stage 0 Status |
| :--- | :--- | :--- | :--- |
| `R1` | Cisco 2911 | Edge / Branch router (router-on-a-stick + transit) | Interfaces `down` (unconfigured) |
| `R2` | Cisco 2911 | Core / ISP simulation + Loopback `8.8.8.8/32` | Interfaces `down` (unconfigured) |
| `SW1` | Cisco 2960-24TT | L2 access & trunk switch | Wired, L2 baseline not applied yet |
| `SW2` | Cisco 2960-24TT | L2 switch for Mgmt segment | Wired, L2 baseline not applied yet |
| `PC1` | PC-PT | Users host (VLAN 10, `192.168.10.0/24`) | Link `up`, no IP assigned |
| `PC2` | PC-PT | Mgmt host (VLAN 20, `192.168.20.0/24`) | Link `up`, no IP assigned |
| `SRV1` | Server-PT | Simulated DNS / DHCP / HTTP behind `R2` | Link `down` (awaiting `no shutdown` on `R2`) |

### Cabling Table

| # | Device A | Port A | Cable Type | Device B | Port B | Link Purpose |
| :- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `R1` | `Gig0/0` | Copper Straight-Through | `SW1` | `Gig0/1` | Router-on-a-Stick uplink (VLAN 10, 20, 99) |
| 2 | `SW1` | `Gig0/2` | Copper Straight-Through | `SW2` | `Gig0/2` | Inter-switch trunk link |
| 3 | `SW1` | `Fa0/10` | Copper Straight-Through | `PC1` | `Fa0` | Access port for VLAN 10 (Users) |
| 4 | `SW2` | `Fa0/20` | Copper Straight-Through | `PC2` | `Fa0` | Access port for VLAN 20 (Mgmt) |
| 5 | `R1` | `Gig0/1` | Copper Cross-Over | `R2` | `Gig0/1` | Transit link `10.0.12.0/30` |
| 6 | `R2` | `Gig0/0` | Copper Straight-Through | `SRV1` | `Fa0` | Server segment behind `R2` |
