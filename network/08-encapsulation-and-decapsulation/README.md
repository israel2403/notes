# Section 8 — Encapsulation and Decapsulation

> [!abstract] Goal
> Understand how application data becomes transport data, an IP packet, an Ethernet frame, and physical signals—and how the receiver reverses that process.

## Prerequisite

- [[05-layer-interactions|Adjacent Layers and Peer Communication]]
- [[05-network-layer-encapsulation|IP Headers and Encapsulation]]
- [[03-ethernet-frames-and-mac-addresses|Ethernet Frames and MAC Addresses]]
- [[01-hop-by-hop-delivery|Hop-by-Hop Delivery]]

## Notes

1. [[01-encapsulation|Encapsulation at the Sender]]
2. [[02-decapsulation|Decapsulation at the Receiver]]
3. [[03-pdu-names|Protocol Data Units and Their Names]]
4. [[04-router-processing|What Happens at a Router]]
5. [[05-complete-data-flow|Complete Client-to-Server Data Flow]]
6. [[06-encapsulation-troubleshooting|Encapsulation-Based Troubleshooting]]

## Core mental model

```text
Sender                         Network                       Receiver

Application data                                              ↑
   ↓ add TCP/UDP information                         remove application information
Transport segment/datagram                                    ↑
   ↓ add IP header                                   remove TCP/UDP information
IP packet                                                     ↑
   ↓ add link header/trailer                         remove IP header
Frame                                                         ↑
   ↓ encode as signals                               remove link header/trailer
Bits/signals ────────────────────────────────────────────────> L1
```

**Encapsulation** moves down the sender's stack. **Decapsulation** moves up the receiver's stack.

