# Hybrid VPN Lab

A personal VirtualBox networking project that demonstrates secure connectivity between Ubuntu Server virtual machines using static routing, NAT, SSH port forwarding, WireGuard, and strongSwan IPsec.

## Project Overview

This project was built as a 3-node virtual network to practice Linux networking and VPN configuration in a realistic lab environment. The setup connects two LAN segments through a router VM, keeps outbound internet access through NAT, enables remote administration over SSH, and validates encrypted communication with two different VPN technologies.

Main objectives:

- Route traffic between `192.168.100.0/24` and `192.168.200.0/24`
- Enable internet access for the internal nodes through NAT on `VM2`
- Use SSH port forwarding for remote access to the VMs
- Configure a WireGuard tunnel between `VM1` and `VM3`
- Configure a policy-based IKEv2/IPsec tunnel between `VM1` and `VM2`
- Verify connectivity with `ping`, `sudo wg`, and `sudo ipsec statusall`

## Topology

- `VM1`: client node
- `VM2`: router and VPN gateway
- `VM3`: remote peer

Project files:

- `topology.png` contains the network diagram
- `IPsecWG.pkt` contains the Packet Tracer topology

Addressing used in the final setup:

| VM | Role | Addresses |
| --- | --- | --- |
| VM1 | Client | `192.168.100.10/24`, `10.10.10.1/24` on `wg0`, `10.20.20.1/32` on `lo` for IPsec testing |
| VM2 | Router / VPN gateway | `192.168.100.20/24`, `192.168.200.20/24`, `10.20.20.2/32` on `lo` for IPsec testing |
| VM3 | Remote peer | `192.168.200.30/24`, `10.10.10.2/24` on `wg0` |

## Implemented Networking Components

### Static Routing and NAT

`VM2` routes traffic between both LANs and provides outbound internet access through NAT. Static routes on `VM1` and `VM3` send cross-subnet traffic through `VM2`.

### SSH Access

The environment was managed remotely using SSH port forwarding, which made it possible to configure and troubleshoot the VMs from the host machine.

### WireGuard

WireGuard was configured between `VM1` and `VM3` using the tunnel network `10.10.10.0/24`. Connectivity was verified with `sudo wg` and successful ping tests between `10.10.10.1` and `10.10.10.2`.

### IPsec

strongSwan IKEv2/IPsec was configured between `VM1` and `VM2` using policy-based selectors `10.20.20.1/32` and `10.20.20.2/32`. To validate actual traffic, loopback IP addresses were added temporarily on both peers and reverse path filtering was disabled during testing.

Validation was confirmed by:

- `ESTABLISHED` and `INSTALLED, TUNNEL` state in `sudo ipsec statusall`
- non-zero `bytes_i` and `bytes_o` on both peers
- successful ping replies between `10.20.20.1` and `10.20.20.2`

## Verification

Final outputs and evidence are stored in `docs/verification/`.

Included verification:

- `ip a` from all three VMs
- `ip route` from `VM1` and `VM3`
- `sudo wg` from `VM1` and `VM3`
- `sudo ipsec statusall` from `VM1` and `VM2`
- Successful ping tests for WireGuard and IPsec connectivity

## Repository Structure

```text
hybrid-vpn-lab/
|-- README.md
|-- .gitignore
|-- topology.png
|-- IPsecWG.pkt
|-- configs/
|   |-- routing-nat/
|   |-- wireguard/
|   `-- ipsec/
|-- docs/
|   |-- verification/
|   `-- troubleshooting/
```

## What I Learned

- How to build and route a multi-subnet VirtualBox lab on Ubuntu Server
- How Linux forwarding and NAT affect communication between internal networks and the internet
- Practical differences between WireGuard and policy-based IPsec
- How to verify encrypted connectivity with both tunnel status and traffic tests
- How to troubleshoot networking issues using `ip a`, `ip route`, `sudo wg`, `ping`, and `sudo ipsec statusall`