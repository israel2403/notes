# What Happens at a Router

A router is neither the original application sender nor the final application receiver. It processes enough of the stack to move a packet to the next network.

## Simplified router flow

```text
Incoming signals
      ↓ L1 receive
Incoming Ethernet frame
      ↓ validate and remove incoming L2 framing
IP packet
      ↓ inspect destination, select route, decrement TTL/Hop Limit
IP packet
      ↓ add new outgoing L2 framing
Outgoing frame
      ↓ L1 transmit
Outgoing signals
```

## Frame changes at every routed Ethernet hop

```text
Host A → Router
[MAC A → MAC R1 | IP A → IP B | TCP | Data]

Router → next hop
[MAC R1 → MAC R2 | IP A → IP B | TCP | Data]
```

The link-layer addresses change because each frame serves only the current link. The IP destination normally stays the same because it identifies the end destination.

## What the router modifies

For ordinary forwarding without NAT or tunneling, the router typically:

- Removes/validates incoming L2 framing.
- Decreases IPv4 TTL or IPv6 Hop Limit.
- Updates fields affected by that change, such as the IPv4 header checksum.
- Creates new L2 framing for the outgoing link.

It does not normally remove TCP and HTTP information and deliver it upward to an application.

## Important exceptions

Real network devices may inspect or modify higher layers:

- Firewalls inspect transport state and ports.
- NAT rewrites IP addresses and sometimes ports.
- Load balancers may terminate TCP or HTTP.
- Proxies terminate and create new application connections.
- VPNs and tunnels add or remove outer headers.
- Deep packet inspection analyzes application data.

These devices perform more than basic IP routing, even if routing is one of their functions.

## Related

- [[03-routing-and-forwarding|Routing and Forwarding]]
- [[01-hop-by-hop-delivery|Hop-by-Hop Delivery]]
- [[05-complete-data-flow|Complete Client-to-Server Data Flow]]

