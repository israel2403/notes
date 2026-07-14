# Section 7 — Data Link and Physical Layers

> [!abstract] Goal
> Understand how data moves across one local link as frames, bits, and signals—and how switches, MAC addresses, network interfaces, and physical media support an end-to-end IP journey.

## Prerequisite

- [[01-network-layer-overview|Network Layer Overview]]
- [[03-routing-and-forwarding|Routing and Forwarding]]
- [[04-packet-journey|A Packet's Journey Across Networks]]
- [[05-network-layer-encapsulation|IP Headers and Encapsulation]]

## Notes

1. [[01-hop-by-hop-delivery|Hop-by-Hop Delivery]]
2. [[02-data-link-layer|The Data Link Layer]]
3. [[03-ethernet-frames-and-mac-addresses|Ethernet Frames and MAC Addresses]]
4. [[04-physical-layer|The Physical Layer]]
5. [[05-media-access-and-switching|Media Access and Ethernet Switching]]
6. [[06-link-layers-in-docker-and-aws|Link Layers in Docker and AWS]]

## Core mental model

```text
End-to-end journey:  source IP ───────────────> destination IP

Hop-by-hop delivery: host → router → router → destination
                      frame   frame    frame
                      signal  signal   signal
```

The network layer decides where a packet should go next. The Data Link and Physical layers deliver it across the current link.

## Next topics

- Complete encapsulation and decapsulation
- Ethernet switching and MAC address tables
- ARP and IPv6 Neighbor Discovery
- Network cabling and interface negotiation

