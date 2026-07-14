# Link Layers in Docker and AWS

Virtual infrastructure still uses interfaces, frames, and forwarding—even when no physical cable is visible to the application.

## Docker bridge path

```text
Container
  eth0 (virtual interface + MAC/IP)
    │
  veth pair
    │
Linux bridge (software L2 switch)
    │
host routing / NAT
    │
physical or virtual host interface
```

A typical Docker bridge network creates:

- A network namespace for each container
- A virtual Ethernet (`veth`) pair
- A container interface such as `eth0`
- A Linux bridge that switches frames among attached interfaces
- L3 routing/NAT rules for traffic leaving that bridge

The exact implementation depends on the Docker network driver and platform.

## Useful Docker failure categories

| Symptom | Possible area |
|---|---|
| Container not attached to expected network | Virtual L2 configuration |
| Duplicate or stale neighbor information | ARP/neighbor state |
| Container can reach peers but not remote networks | Host routing, forwarding, or NAT |
| Large transfers fail unexpectedly | MTU or path-MTU issue |
| Published port fails | L3/L4 forwarding or application binding—not necessarily L2 |

## AWS abstraction

An EC2 instance or task can receive an **Elastic Network Interface (ENI)** with:

- One or more IP addresses
- A virtual MAC address where exposed
- Security Group associations
- Placement in a subnet

AWS exposes logical networking behavior while managing the underlying switching and physical fabric. Customers generally do not configure physical switch ports, ARP infrastructure, or cabling.

## AWS is not a traditional Ethernet LAN

A VPC offers familiar IP/Ethernet-like interface semantics, but its implementation is software-defined and has platform-specific behavior. Do not assume every traditional LAN technique is available:

- Layer 2 adjacency is abstracted.
- Broadcast and arbitrary Ethernet-frame behavior are restricted.
- Security Groups enforce policy at resource interfaces.
- Route tables determine supported L3 paths.

Design using AWS's documented VPC abstractions rather than assuming control of an ordinary physical switch.

## MTU across virtual and cloud paths

Encapsulation by overlays, VPNs, or tunnels adds headers and reduces the payload that fits without fragmentation. An MTU mismatch can allow small requests while breaking large transfers or TLS sessions.

When debugging, check:

1. Interface MTUs at both endpoints.
2. Overlay, VPN, and tunnel overhead.
3. Whether Path MTU Discovery messages are permitted.
4. Whether the transport adapts its segment size correctly.

## Related

- [[06-network-layer-in-docker-and-aws|Network Layer in Docker and AWS]]
- [[06-transport-layer-in-docker-and-aws|Transport Layer in Docker and AWS]]
- [[04-physical-layer|The Physical Layer]]
