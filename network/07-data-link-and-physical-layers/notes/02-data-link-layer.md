# The Data Link Layer

## Responsibility

The **Data Link layer (OSI Layer 2)** provides delivery over a local link. It organizes network-layer packets into **frames** suitable for a particular link technology.

Common responsibilities include:

- Framing
- Local/link-layer addressing
- Medium-access rules
- Frame error detection
- Identifying the encapsulated network-layer protocol
- Switching frames within a LAN

The exact services depend on the technology.

## Link-layer technologies

| Technology | Context |
|---|---|
| Ethernet (`IEEE 802.3`) | Dominant wired LAN technology |
| Wi-Fi (`IEEE 802.11`) | Wireless LAN technology |
| PPP | Point-to-point links |
| Frame Relay | Legacy WAN technology |
| X.25 | Legacy packet-switched WAN technology |

Ethernet and Wi-Fi dominate modern local networks. Frame Relay and X.25 remain historically useful but are rarely selected for new systems.

## Data Link versus Network layer

```text
IP address  → identifies the L3 destination across networks
MAC address → identifies an L2 interface on the local Ethernet link
```

A host sending to a remote IP does not normally put the remote host's MAC address in its local Ethernet frame. It uses the MAC address of its local next hop—usually the default gateway.

## Error detection is not recovery

Ethernet's Frame Check Sequence can detect many corrupted frames. A receiver normally discards an invalid frame; Ethernet itself does not provide TCP-style retransmission.

Recovery may happen elsewhere:

- A wireless link technology may retry locally.
- TCP may retransmit missing bytes end-to-end.
- An application protocol may retry an operation.

## Two IEEE sublayers

IEEE 802 commonly describes L2 using:

- **LLC — Logical Link Control**
- **MAC — Media Access Control**

In everyday engineering, “MAC layer” often refers to framing, link addressing, and access behavior specific to Ethernet or Wi-Fi.

## Related

- [[03-ethernet-frames-and-mac-addresses|Ethernet Frames and MAC Addresses]]
- [[05-media-access-and-switching|Media Access and Ethernet Switching]]
- [[01-network-layer-overview|Network Layer Overview]]

