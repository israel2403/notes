# Routing and Forwarding

Routing and forwarding are related but distinct.

## Routing: building the map

**Routing** is the process of learning, calculating, selecting, and maintaining paths to destination prefixes.

Routes may come from:

- Directly connected networks
- Static configuration
- A default route
- Dynamic routing protocols such as OSPF or BGP
- Cloud control-plane configuration, such as an AWS route table

The result is routing information that can be used to forward traffic.

## Forwarding: moving one packet

**Forwarding** is the data-plane action performed for an individual packet:

1. Receive a packet on an interface.
2. Inspect its destination IP address.
3. Look up the best matching route.
4. Decrease the IPv4 TTL or IPv6 Hop Limit.
5. Send the packet through the selected outgoing interface toward the next hop.

```text
incoming interface → route lookup → outgoing interface / next hop
```

## Simplified routing table

| Destination prefix | Next hop | Interface |
|---|---|---|
| `10.0.1.0/24` | Directly connected | `eth0` |
| `10.0.2.0/24` | `10.0.1.1` | `eth0` |
| `0.0.0.0/0` | `192.0.2.1` | `eth1` |

The default route `0.0.0.0/0` matches any IPv4 destination, but more-specific matching routes are preferred.

## Longest-prefix match

Routers normally choose the matching route with the longest prefix—the most specific destination range.

```text
Destination: 10.0.2.50

10.0.0.0/8   matches
10.0.2.0/24  matches and is more specific → selected
0.0.0.0/0    also matches but is least specific
```

If multiple candidates have the same prefix length, administrative preference and metrics help select among them. The selected route is not necessarily the physically shortest, fastest, or most reliable; it is the best route according to the routing system's policy and metrics.

## Control plane versus data plane

| Plane | Responsibility |
|---|---|
| Control plane | Learns/selects routes and programs forwarding state |
| Data plane | Forwards packets using that state |

This distinction appears in physical routers, Linux networking, Kubernetes, and cloud platforms.

## Related

- [[02-ip-addressing-and-networks|IP Addressing and Network Prefixes]]
- [[04-packet-journey|A Packet's Journey]]
- [[06-network-layer-in-docker-and-aws|Network Layer in Docker and AWS]]

