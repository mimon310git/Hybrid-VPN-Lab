# Hybrid VPN Lab

A 3-node virtual networking lab built in VirtualBox to practice static routing, NAT, SSH access, WireGuard, and strongSwan IPsec on Ubuntu Server.

## Overview

This project connects two LAN segments through a router VM, keeps internet access through NAT, uses SSH port forwarding for remote access, builds a WireGuard tunnel between VM1 and VM3, and builds a policy-based IKEv2/IPsec tunnel between VM1 and VM2.

## Topology

Use `topology.png` for the visual diagram and `IPsecWG.pkt` for the Packet Tracer source file.

Example addressing used in this lab:

| VM | Role | Addresses |
| --- | --- | --- |
| VM1 | Client | `192.168.100.10/24`, `10.10.10.1/24` (WireGuard), `10.20.20.1/32` on `lo` for IPsec testing |
| VM2 | Router / VPN gateway | `192.168.100.20/24`, `192.168.200.20/24`, `10.20.20.2/32` on `lo` for IPsec testing |
| VM3 | Remote peer | `192.168.200.30/24`, `10.10.10.2/24` (WireGuard) |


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

## Routing and NAT

Routing and forwarding notes belong in `configs/routing-nat/`.

Recommended content:

- Static routes from VM1 and VM3 toward the opposite LAN through VM2
- IPv4 forwarding settings on VM2
- NAT rules or firewall notes used to keep internet access
- SSH port forwarding notes if you want to document remote access into the lab

## WireGuard

WireGuard files belong in `configs/wireguard/`.

Recommended content:

- Sanitized `wg0.conf` examples for VM1 and VM3
- Peer addressing and `AllowedIPs`
- Endpoint and port notes
- A short verification note with `sudo wg` output and ping results

Expected verification:

```bash
sudo wg
ping 10.10.10.2
ping 10.10.10.1
```

## IPsec

IPsec files belong in `configs/ipsec/`.

This lab uses strongSwan in policy-based mode between VM1 and VM2. The test traffic selectors are:

- VM1: `10.20.20.1/32`
- VM2: `10.20.20.2/32`

To validate actual traffic, temporary loopback IP addresses were added on both peers and reverse path filtering was disabled during testing:

```bash
sudo ip addr add 10.20.20.1/32 dev lo
sudo ip addr add 10.20.20.2/32 dev lo
sudo sysctl -w net.ipv4.conf.all.rp_filter=0
sudo sysctl -w net.ipv4.conf.default.rp_filter=0
```

Expected verification:

```bash
sudo ipsec statusall
ping -I 10.20.20.1 10.20.20.2
```

Success indicators:

- `ESTABLISHED`
- `INSTALLED, TUNNEL`
- non-zero `bytes_i` and `bytes_o` on both peers
- successful ping replies between `10.20.20.1` and `10.20.20.2`

## Verification

Command checklist and evidence notes live in `docs/verification/`.

Recommended artifacts:

- `ip a` from all three VMs
- `ip route` from VM1 and VM3
- `sudo wg` from VM1 and VM3
- `sudo ipsec statusall` from VM1 and VM2
- Ping outputs for WireGuard and IPsec validation

## Troubleshooting

Common lab issues are documented in `docs/troubleshooting/common-issues.md`.

## What I Learned

- Building a routed multi-subnet lab in a virtual environment
- Keeping package access available with NAT while testing internal networking
- Configuring WireGuard between edge nodes
- Configuring strongSwan IKEv2/IPsec between two peers
- Debugging tunnel traffic with `ip route`, `wg`, and `ipsec statusall`

