# Multi-VLAN DHCP Relay (Cisco Packet Tracer)

A multi-department enterprise network simulation featuring **Inter-VLAN Routing (Router-on-a-Stick)** and **centralized DHCP via DHCP Relay (`ip helper-address`)**. Five client VLANs receive their addresses from a single DHCP server placed in a dedicated server VLAN.

![Network Topology](multi-vlan-dhcp-relay-topology.png)

## Highlights

- 5 department VLANs + 1 server VLAN, each with its own /24 subnet
- Router-on-a-Stick with 802.1Q sub-interfaces as default gateways
- One central DHCP server serving all VLANs through relay
- Hierarchical Layer 2 design: access switches uplinked to a distribution switch via trunks

## Network Design

| Component | Role |
| :--- | :--- |
| `Router0` | Inter-VLAN routing and DHCP relay agent |
| `Server0` | Central DHCP server (`192.168.100.100/24`, VLAN 100) |
| `Switch5` | Distribution switch (trunk links to all access switches) |
| `Switch0` – `Switch6` | Access switches (one per floor / zone) |

### VLAN & IP Addressing Plan

| Floor / Zone | Department | VLAN | Network | Gateway | DHCP Pool Start |
| :--- | :--- | :---: | :--- | :--- | :--- |
| Floor 1 | IT (Bilgi İşlem) | 10 | `192.168.10.0/24` | `192.168.10.1` | `192.168.10.10` |
| Floor 2 | Human Resources | 20 | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.10` |
| Floor 3 | Accounting | 30 | `192.168.30.0/24` | `192.168.30.1` | `192.168.30.10` |
| Floor 4 | Sales | 40 | `192.168.40.0/24` | `192.168.40.1` | `192.168.40.10` |
| Floor 5 | Management | 50 | `192.168.50.0/24` | `192.168.50.1` | `192.168.50.10` |
| Server Zone | DHCP Server | 100 | `192.168.100.0/24` | `192.168.100.1` | Static (`.100`) |

## How DHCP Relay Works Here

DHCP Discover messages are broadcasts, and routers do not forward broadcasts. Since the server lives in VLAN 100, clients in other VLANs cannot reach it directly.

1. A client in VLAN 10–50 sends a DHCP Discover broadcast.
2. The router's sub-interface for that VLAN receives it and, because of `ip helper-address`, forwards it as a **unicast** to `192.168.100.100`.
3. The relay agent stamps the packet with the sub-interface IP (the `giaddr` field).
4. `Server0` uses `giaddr` to pick the matching address pool and replies through the router.
5. The client receives its IP, mask and default gateway.

VLAN 100 does not need a relay because the server is already in that subnet.

Example (VLAN 10 sub-interface):

```
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.100.100
```

## Verification

| Test | Result |
| :--- | :--- |
| `Router0` → DHCP server (`192.168.100.100`) | 100% success |
| `PC2` (VLAN 50) DHCP lease | `192.168.50.10/24`, gateway `192.168.50.1` |
| `PC2` → DHCP server across VLANs | 0% packet loss |

## Skills Demonstrated

VLAN design and segmentation · 802.1Q trunking · Inter-VLAN routing · DHCP relay · IP address planning · Network documentation

## How to Run

1. Download `multi-vlan-dhcp-relay.pkt` from this repository.
2. Open it with **Cisco Packet Tracer** (v8.x or newer recommended).
3. Stay in **Realtime** mode and check leases on the client PCs via **Desktop → IP Configuration → DHCP**.

## Possible Improvements

- Restrict inter-VLAN traffic with ACLs (e.g. only IT may reach the server VLAN)
- Replace Router-on-a-Stick with a Layer 3 switch (SVIs)
- Add DHCP snooping and port security on access switches
- Add redundancy (second distribution switch, EtherChannel)
