# Section 6 — Network Layer: IP Addressing and Routing

> [!abstract] Goal
> Understand how the network layer identifies interfaces, moves packets across multiple networks, and separates route selection from packet forwarding.

## Prerequisite

- [[01-transport-layer-overview|Transport Layer Overview]]
- [[04-ports-and-multiplexing|Ports and Multiplexing]]
- [[05-layer-interactions|Adjacent Layers and Peer Communication]]

## Notes

1. [[01-network-layer-overview|Network Layer Overview]]
2. [[02-ip-addressing-and-networks|IP Addressing and Network Prefixes]]
3. [[03-routing-and-forwarding|Routing and Forwarding]]
4. [[04-packet-journey|A Packet's Journey Across Networks]]
5. [[05-network-layer-encapsulation|IP Headers and Encapsulation]]
6. [[06-network-layer-in-docker-and-aws|Network-Layer Thinking in Docker and AWS]]

## Core mental model

```text
Source process → destination port       Transport layer
Source host    → destination IP         Network layer
Next hop       → next hop               Link layer
```

IP provides logical addressing and best-effort packet delivery. Routers use destination network prefixes to forward packets toward their destination.

## Next topics

- IPv4 addresses, CIDR, and subnetting
- Routing tables and longest-prefix matching
- Default gateways
- Encapsulation and decapsulation
- IPv4 versus IPv6

