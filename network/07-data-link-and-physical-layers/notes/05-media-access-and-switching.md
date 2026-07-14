# Media Access and Ethernet Switching

## Media access

When multiple devices share a communication medium, a protocol needs rules governing when and how they transmit.

### Historical shared Ethernet

Half-duplex Ethernet with hubs used **CSMA/CD**:

- Listen before transmitting.
- Detect a collision if two devices transmit together.
- Stop, wait for a randomized interval, and retry.

### Modern switched Ethernet

Modern Ethernet normally uses point-to-point, full-duplex links between a device and a switch. Each direction can transmit simultaneously, so collisions and CSMA/CD are not part of normal full-duplex operation.

### Wi-Fi

Wi-Fi shares radio airtime and commonly uses **CSMA/CA** plus acknowledgments and retransmissions. Wireless devices attempt to avoid collisions because reliably detecting them while transmitting is difficult.

Therefore, “L2 prevents two devices from ever sending simultaneously” is too broad. Access behavior depends on the link technology and topology.

## How an Ethernet switch forwards frames

A switch learns which source MAC addresses appear on which ports.

```text
MAC address table
AA:AA:AA:AA:AA:AA → port 1
BB:BB:BB:BB:BB:BB → port 4
```

When a frame arrives, the switch:

1. Learns the source MAC on the incoming port.
2. Looks up the destination MAC.
3. Forwards a known unicast frame through the matching port.
4. Floods an unknown unicast within the relevant broadcast domain.
5. Floods broadcasts to eligible ports in that broadcast domain.

## Switch versus router

| Switch (L2) | Router (L3) |
|---|---|
| Forwards Ethernet frames | Forwards IP packets |
| Uses a MAC address table | Uses a routing/forwarding table |
| Connects devices within a LAN/VLAN | Connects different IP networks |
| Does not normally decrease IP TTL | Decreases TTL/Hop Limit |

A Layer 3 switch combines high-speed Ethernet switching with IP routing capabilities.

## Broadcast domains and VLANs

A VLAN creates a logical Layer 2 broadcast domain on switched infrastructure. Routing is required for ordinary communication between different VLANs/IP subnets.

VLANs provide segmentation, but they are not by themselves a complete security control; routing and policy must enforce the intended isolation.

## Related

- [[03-ethernet-frames-and-mac-addresses|Ethernet Frames and MAC Addresses]]
- [[03-routing-and-forwarding|Routing and Forwarding]]
- [[03-osi-model|The OSI Model]]

