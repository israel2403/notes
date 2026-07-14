# Section 2 — Network Fundamentals

> [!abstract] Goal
> Build the vocabulary and mental model needed to understand TCP/IP, Docker networking, and AWS networking.

## Notes

1. [[01-what-is-a-network|What Is a Network?]]
2. [[02-network-components|The Five Components of a Network]]
3. [[03-protocols-and-standards|Protocols and Standards]]
4. [[04-networking-for-docker-and-aws|Why Networking Matters for Docker and AWS]]

## Core mental model

```text
Source host → network devices + links → destination host
                 governed by
             protocols + standards
```

A network exists to move information between devices. To reason like a senior engineer, always ask:

1. Who is the source and who is the destination?
2. What path does the data take?
3. Which protocol and port are used?
4. Which device or rule may allow, route, translate, or block it?
5. At which layer is the failure occurring?

## Next topics

- TCP/IP and OSI models
- Encapsulation and decapsulation
- Ethernet, MAC addresses, and switches
- IP addressing, subnets, and routers
- TCP, UDP, ports, DNS, HTTP, and TLS

