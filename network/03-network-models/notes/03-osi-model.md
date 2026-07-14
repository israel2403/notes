# The OSI Model

## What it is

The **Open Systems Interconnection (OSI) model** is a seven-layer reference model standardized by ISO. It is not the protocol suite that runs the Internet, but it remains extremely useful for education, design discussions, product descriptions, and troubleshooting.

## The seven layers

| Layer | Name | Main responsibility | Common examples or concepts |
|---:|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Representation, encoding, compression, encryption | JSON, UTF-8, serialization, TLS concepts |
| 5 | Session | Establish and manage logical dialogs | Session management, checkpoints |
| 4 | Transport | Process-to-process delivery | TCP, UDP, ports |
| 3 | Network | Logical addressing and routing | IP, ICMP, routers |
| 2 | Data Link | Local delivery using frames | Ethernet, Wi-Fi, MAC addresses, switches |
| 1 | Physical | Transmit raw bits as signals | Copper, fiber, radio, connectors |

> [!note]
> Examples at Layers 5–7 are approximate. Modern Internet protocols often combine responsibilities that OSI separates.

## Common engineering vocabulary

**Layer** is commonly abbreviated as **L**:

| Term | Meaning |
|---|---|
| L1 | Physical layer |
| L2 switch | Switches frames using information such as MAC addresses |
| L3 switch | Switch hardware that can also route IP packets |
| L4 filtering | Filtering using transport information such as TCP/UDP ports |
| L7 load balancer | Routes using application data such as HTTP hostnames or paths |

Examples:

- “The interface is down” → likely L1 or interface configuration.
- “Hosts in the same subnet cannot communicate” → investigate L2.
- “There is no route to the subnet” → L3.
- “TCP port 443 is blocked” → L4 policy.
- “The server returns HTTP 503” → L7/application behavior.

## Why engineers still use OSI

- Its seven layers provide precise troubleshooting vocabulary.
- Vendors describe switches, firewalls, and load balancers using OSI layer numbers.
- It separates physical, local-link, routing, and transport concerns clearly.
- It provides a technology-neutral reference model.

## Related

- [[02-tcp-ip-model|The TCP/IP Model]]
- [[04-tcp-ip-vs-osi|TCP/IP and OSI Comparison]]
- [[05-layered-troubleshooting|Layered Troubleshooting]]

