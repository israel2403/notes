# Network Layer Overview

## Responsibility

The **network layer** provides logical addressing and packet delivery across interconnected networks.

Its central protocol in the TCP/IP suite is **IP — Internet Protocol**:

- IPv4
- IPv6

IP is not the only relevant protocol. ICMP supports error reporting and diagnostics, while protocols such as OSPF and BGP help routers exchange routing information.

## Main functions

| Function | Question answered |
|---|---|
| Logical addressing | Which interface/network is the source or destination? |
| Routing | Which paths should be known or preferred? |
| Forwarding | Where should this specific packet go next? |
| Internetworking | How can traffic cross multiple different networks? |
| Hop-limit control | How is endless circulation prevented? |

## IP service model

IP provides **connectionless, best-effort delivery**. Each packet is handled independently.

IP does not guarantee:

- Delivery
- Ordering
- Duplicate prevention
- A maximum delay
- Application correctness

TCP can add reliable, ordered delivery above IP. UDP exposes a more direct best-effort datagram service to applications.

## Nearby versus remote destinations

Applications usually communicate the same way whether the destination is nearby or on another continent. Lower layers determine how packets reach it.

```text
Same IP network:  send directly to the destination through the local link
Remote IP network: send to a router/default gateway for onward forwarding
```

The application supplies data and a destination; it does not need to know every intermediate router.

## Postal analogy

An IP address resembles a postal destination, and routers resemble sorting centers. The analogy is useful but imperfect:

- IP addresses identify network interfaces/locations in a logical topology, not people.
- Packets from one conversation can take different paths.
- Routers forward using network prefixes, not a full semantic understanding of an address.
- IP delivery is best effort; it does not provide postal-style proof of receipt.

## Related

- [[02-ip-addressing-and-networks|IP Addressing and Network Prefixes]]
- [[03-routing-and-forwarding|Routing and Forwarding]]
- [[02-tcp-reliability|How TCP Provides Reliable Delivery]]

