# Multi-VLAN DHCP Relay Topology (Cisco Packet Tracer)

A multi-department enterprise network simulation built in **Cisco Packet Tracer**, implementing **Inter-VLAN Routing (Router-on-a-Stick)** and centralized dynamic IP allocation via **DHCP Relay (`ip helper-address`)** across 5 client VLANs and a dedicated server VLAN.

![Network Topology](multi-vlan-dhcp-relay-topology.png)

## Architecture Overview

- **Inter-VLAN Routing (`Router0`):** Configured with 802.1Q sub-interfaces (`GigabitEthernet0/0/0.10` – `.50` and `.100`) acting as default gateways for each subnet.
- **Centralized DHCP (`Server0`):** Located in `VLAN 100` (`192.168.100.100/24`), hosting dedicated DHCP address pools for all departmental VLANs.
- **DHCP Relay (`ip helper-address`):** Configured on `Router0` sub-interfaces (`.10`–`.50`) to forward broadcast DHCP Discover packets across subnets directly to `192.168.100.100`.
- **Layer 2 Switching (`Switch0` – `Switch6`):** Access switches isolate department traffic per floor (`VLAN 10`–`50`) and server traffic (`VLAN 100`), connected via 802.1Q trunk links through distribution switch `Switch5`.

## VLAN & IP Addressing Plan

| Floor / Zone | Department | VLAN ID | Network | Subnet Mask | Default Gateway | DHCP Pool Start |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| Kat 1 | Bilgi İşlem | 10 | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | `192.168.10.10` |
| Kat 2 | İnsan Kaynakları | 20 | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | `192.168.20.10` |
| Kat 3 | Muhasebe | 30 | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` | `192.168.30.10` |
| Kat 4 | Satış | 40 | `192.168.40.0/24` | `255.255.255.0` | `192.168.40.1` | `192.168.40.10` |
| Kat 5 | Yönetim | 50 | `192.168.50.0/24` | `255.255.255.0` | `192.168.50.1` | `192.168.50.10` |
| Server Zone | DHCP Server | 100 | `192.168.100.0/24` | `255.255.255.0` | `192.168.100.1` | Static (`192.168.100.100`) |

## Verification & Testing

- **Gateway to DHCP Server Connectivity:** `Router0` successfully pings `192.168.100.100` (`100%` success rate).
- **Dynamic IP Lease (`PC2` - VLAN 50):** Obtained `192.168.50.10/24` with Default Gateway `192.168.50.1` via DHCP relay.
- **End-to-End Reachability:** `PC2` successfully pings `192.168.100.100` across VLAN boundaries (`0%` packet loss).

## How to Run

1. Download `multi-vlan-dhcp-relay.pkt` from this repository.
2. Open the file in **Cisco Packet Tracer** (v8.x or newer recommended).
3. Ensure the simulation mode is set to **Realtime** and verify DHCP leases on client PCs via **Desktop > IP Configuration > DHCP**.
