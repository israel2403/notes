# Hop-by-Hop Delivery

## End-to-end versus local delivery

The network and link layers solve related problems at different scopes.

| Layer | Scope | Main question |
|---|---|---|
| Network (L3) | Across interconnected networks | Which IP destination and route? |
| Data Link (L2) | Across the current local link | Which local interface receives this frame next? |
| Physical (L1) | Across the medium | How are bits represented as signals? |

```text
Host A ──link 1── Router 1 ──link 2── Router 2 ──link 3── Host B
         L1/L2                L1/L2                L1/L2
       <────────────── L3 packet journey ──────────────>
```

Each router ends one link-layer delivery and starts another:

1. Receive signals on an interface.
2. Reconstruct and validate a frame.
3. Extract the IP packet.
4. Select the next hop using the destination IP.
5. Encapsulate the packet in a new frame suitable for the outgoing link.
6. Transmit that frame as signals.

## What changes at a router

Without NAT or tunneling:

| Information | Behavior |
|---|---|
| Source and destination IP | Usually remain end-to-end |
| Source and destination MAC address | Replaced for every Ethernet-routed hop |
| Frame check information | Recalculated for the new frame |
| IPv4 TTL / IPv6 Hop Limit | Decreased by the router |
| Physical representation | May change with every link technology |

A route could cross Ethernet, fiber, Wi-Fi, or another link technology while carrying the same logical IP packet toward its destination.

## “Directly connected” needs context

At L3, two interfaces are directly connected when they share a reachable link/network without an intervening router. They do not need a dedicated cable between them; several hosts can share the same switched Ethernet LAN or Wi-Fi network.

## Related

- [[02-data-link-layer|The Data Link Layer]]
- [[04-physical-layer|The Physical Layer]]
- [[04-packet-journey|A Packet's Journey Across Networks]]

