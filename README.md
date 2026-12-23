# NOC L1 Troubleshooting Lab (Cisco Packet Tracer)

Baseline lab file: `noc-l1-lab-baseline.pkt`
Topology screenshot: ![Topology](screenshots/01-topology.png)
Baseline verification screenshot: ![Baseline Ping](screenshots/02-baseline-ping.png)

## Stage 1–2. Baseline Build & Verification (Completed)

At this stage, L2 switching, router-on-a-stick subinterfaces, transit routing to `8.8.8.8/32`, and host IP addressing are configured and verified. All active links between `R1`, `SW1`, `SW2`, `PC1`, `PC2`, and `R2` are up (green), while `R2 Gig0/0` — `SRV1` remains administratively down (red) outside the baseline scenario.

### Addressing & VLAN Plan

| VLAN ID | Name / Segment | Subnet | Default Gateway | Role / Notes |
| :--- | :--- | :--- | :--- | :--- |
| 10 | Users | `192.168.10.0/24` | `192.168.10.1` (`R1 Gi0/0.10`) | `PC1` on `SW1 Fa0/10` (access) |
| 20 | Mgmt | `192.168.20.0/24` | `192.168.20.1` (`R1 Gi0/0.20`) | `PC2` on `SW2 Fa0/20` (access) |
| 99 | Native / Unused | — | — | Trunk native VLAN hygiene |
| — | Transit (`R1–R2`) | `10.0.12.0/30` | — | Point-to-point link (`10.0.12.1` / `10.0.12.2`) |
| — | External Loopback | `8.8.8.8/32` | — | `Loopback0` on `R2` (reachability target) |

### Network Devices (Current Baseline Status)

| Name | Model / Type | Role in Lab | Baseline Status |
| :--- | :--- | :--- | :--- |
| `R1` | Cisco 2911 | Edge / Branch router (RoAS + transit + default route) | Subinterfaces `.10`/`.20`/`.99` and `Gi0/1` `up/up` |
| `R2` | Cisco 2911 | Core / ISP simulation + `Loopback0` `8.8.8.8/32` | `Gi0/1` and `Loopback0` `up/up`, static routes set |
| `SW1` | Cisco 2960-24TT | L2 access & trunk switch | VLANs 10/20/99, access `Fa0/10`, trunks `Gi0/1–2` |
| `SW2` | Cisco 2960-24TT | L2 switch for Mgmt segment | VLANs 10/20/99, access `Fa0/20`, trunk `Gi0/2` |
| `PC1` | PC-PT | Users host (VLAN 10) | `192.168.10.10/24`, GW `192.168.10.1`, ping/tracert OK |
| `PC2` | PC-PT | Mgmt host (VLAN 20) | `192.168.20.10/24`, GW `192.168.20.1`, ping OK |
| `SRV1` | Server-PT | Simulated DNS / DHCP / HTTP behind `R2` | Link `down` (`R2 Gi0/0` administratively down) |

### Cabling Table

| # | Device A | Port A | Cable Type | Device B | Port B | Link Purpose |
| :- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `R1` | `Gig0/0` | Copper Straight-Through | `SW1` | `Gig0/1` | Router-on-a-Stick trunk (VLAN 10, 20, 99) |
| 2 | `SW1` | `Gig0/2` | Copper Straight-Through | `SW2` | `Gig0/2` | Inter-switch trunk link |
| 3 | `SW1` | `Fa0/10` | Copper Straight-Through | `PC1` | `Fa0` | Access port for VLAN 10 (Users) |
| 4 | `SW2` | `Fa0/20` | Copper Straight-Through | `PC2` | `Fa0` | Access port for VLAN 20 (Mgmt) |
| 5 | `R1` | `Gig0/1` | Copper Cross-Over | `R2` | `Gig0/1` | Transit link `10.0.12.0/30` |
| 6 | `R2` | `Gig0/0` | Copper Straight-Through | `SRV1` | `Fa0` | Server segment behind `R2` (kept down in baseline) |

### Completed Build Checklist
- [x] Created VLANs `10`, `20`, `99` on `SW1` and `SW2`.
- [x] Configured access ports (`Fa0/10`, `Fa0/20`) and trunk links with explicit native VLAN `99`.
- [x] Configured `R1` subinterfaces (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.99`) and removed conflicting IP on `Gi0/0`.
- [x] Configured `R1–R2` transit (`10.0.12.0/30`), `R2 Loopback0` (`8.8.8.8/32`), return routes, and `R1` default route.
- [x] Assigned static IP/GW on `PC1` and `PC2`, verified `ping` and `tracert 8.8.8.8`, and saved `noc-l1-lab-baseline.pkt`.
