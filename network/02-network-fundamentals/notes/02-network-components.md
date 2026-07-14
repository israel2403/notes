# The Five Components of a Network

Every network can be understood through five categories.

## 1. End devices

**End devices**, or **hosts**, create or consume data.

Examples: laptops, servers, phones, printers, IP cameras, virtual machines, and containers.

## 2. Network devices

Network devices move, control, or protect traffic.

| Device | Main responsibility |
|---|---|
| Switch | Connect devices in a local network and forward Ethernet frames |
| Router | Connect different IP networks and forward packets between them |
| Firewall | Allow or deny traffic according to security rules |
| Wireless access point | Connect wireless devices to a wired network |
| Load balancer | Distribute connections or requests among multiple targets |

One physical or virtual product may perform several of these roles.

## 3. Links and media

A **link** carries signals between devices:

- Copper cable: electrical signals
- Fiber-optic cable: light
- Wireless: radio waves through the air
- Virtual link: software-defined connection between virtual interfaces

Docker bridge networks and AWS VPC networking are virtual, but they implement the same fundamental communication ideas.

## 4. Protocols

A protocol defines the rules devices follow while communicating: message format, order, meaning, and expected responses.

Examples: Ethernet, IP, TCP, UDP, DNS, HTTP, and TLS.

## 5. Standards

A standard is an agreed, published specification that enables compatible implementations from different vendors.

Examples include IEEE Ethernet and Wi-Fi standards, and many Internet standards published through the IETF process.

## How the pieces work together

```text
[Client host]
     │ link
  [Switch] ── [Firewall/Router] ── Internet ── [Server host]
          protocols and standards govern every exchange
```

If any category is wrong—host configuration, device policy, link state, protocol behavior, or implementation compatibility—communication can fail.

## Related

- [[01-what-is-a-network|What Is a Network?]]
- [[03-protocols-and-standards|Protocols and Standards]]
- [[04-networking-for-docker-and-aws|Networking for Docker and AWS]]

