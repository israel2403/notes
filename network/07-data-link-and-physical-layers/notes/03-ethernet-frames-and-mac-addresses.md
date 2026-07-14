# Ethernet Frames and MAC Addresses

## Ethernet frame

Ethernet carries an upper-layer payload inside a frame.

```text
[ Destination MAC | Source MAC | Type | Payload | FCS ]
       header          header    header           trailer
```

This is simplified; transmitted Ethernet also has synchronization and inter-frame details handled near the physical/MAC boundary.

## Important fields

| Field | Purpose |
|---|---|
| Destination MAC | Intended local recipient or group |
| Source MAC | Sender on the current Ethernet link |
| EtherType | Identifies payload such as IPv4, IPv6, or ARP |
| Payload | Usually a network-layer packet |
| Frame Check Sequence (FCS) | Detects transmission corruption using a CRC |

Ethernet adds both a **header** and a **trailer**. The FCS is in the trailer.

## MAC addresses

A traditional Ethernet MAC address is 48 bits, commonly written in hexadecimal:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses have link-local significance. Routers do not use an Ethernet MAC address as the end-to-end destination across the Internet.

MAC addresses are not perfect permanent hardware identities:

- Virtual interfaces receive software-assigned MAC addresses.
- Operating systems can randomize or override them.
- Duplicate addresses can occur through misconfiguration.
- Other link technologies use different addressing rules.

## Finding the next-hop MAC address

Before sending an IPv4 packet over Ethernet, a host commonly uses **ARP** to map a next-hop IPv4 address to a MAC address. IPv6 uses **Neighbor Discovery**, which is part of ICMPv6.

```text
Remote destination IP
    → routing table selects gateway IP
    → ARP resolves gateway IP to gateway MAC
    → Ethernet frame is sent to gateway MAC
```

## Encapsulation example

```text
Ethernet frame
┌─────────────────────────────────────────────────────────┐
│ Ethernet header │ IP header │ TCP header │ HTTP │ FCS  │
└─────────────────────────────────────────────────────────┘
```

The switch primarily uses Ethernet information. The router removes the frame and uses the IP header to decide the next hop.

## Related

- [[05-network-layer-encapsulation|IP Headers and Encapsulation]]
- [[05-media-access-and-switching|Media Access and Ethernet Switching]]
- [[01-hop-by-hop-delivery|Hop-by-Hop Delivery]]

