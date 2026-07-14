# What Is a Network?

## Definition

A **computer network** is a group of interconnected devices that can send and receive data using agreed rules.

The simplest useful abstraction is a cloud that provides communication:

```text
Device A ── sends data ──> [ Network ] ──> Device B
Device A <─ receives data ─ [ Network ] <── Device B
```

The cloud hides many details: cables, Wi-Fi, switches, routers, firewalls, addressing, and protocols. During troubleshooting, we progressively reveal those details.

## Three perspectives

### Home user

The network is usually a router that connects phones, laptops, and TVs to each other and to the Internet.

### Business user

The network enables the organization to operate: applications, calls, printing, file storage, security, and Internet access.

### Network engineer

The network is a designed system of hosts, links, switches, routers, firewalls, addressing, routes, and policies. It is segmented to control performance, reliability, and security.

These perspectives describe the same thing at different levels of abstraction: **devices exchanging information**.

## Essential vocabulary

| Term | Meaning |
|---|---|
| Network | Interconnected devices that exchange data |
| Node | Any device connected to a network |
| Host / end device | A node that sends or consumes data |
| Link | The medium connecting devices |
| Traffic | Data moving across a network |
| Packet | A formatted unit of data sent through a packet-switched network |

## Senior-engineer habit

Do not treat “the network” as one opaque thing. Replace that statement with a testable question:

- Can the source resolve the destination name?
- Does it have a route to the destination IP?
- Is the destination port reachable?
- Is a firewall or security policy blocking traffic?
- Is the application listening on the expected interface and port?

## Related

- [[02-network-components|The Five Components of a Network]]
- [[03-protocols-and-standards|Protocols and Standards]]
- [[04-networking-for-docker-and-aws|Networking for Docker and AWS]]

