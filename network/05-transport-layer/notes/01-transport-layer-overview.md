# Transport Layer Overview

## Responsibility

The **transport layer** provides process-to-process communication for application-layer protocols.

Its two foundational Internet protocols are:

- **TCP — Transmission Control Protocol**
- **UDP — User Datagram Protocol**

> [!warning]
> The correct name is UDP, not “UDEV,” and it expands to **User Datagram Protocol**, not “User Data Gram Protocol.”

## Services associated with the transport layer

Depending on the protocol, the transport layer may provide:

| Service | Purpose |
|---|---|
| Multiplexing | Allow many application processes to share the network |
| Segmentation | Divide application data into transferable units |
| Reassembly | Reconstruct data for the receiving application |
| Error detection | Detect corrupted transport data with a checksum |
| Reliable delivery | Detect loss and retransmit data |
| Ordered delivery | Present data to the application in the correct order |
| Flow control | Avoid overwhelming the receiver |
| Congestion control | Adapt sending behavior to network conditions |

TCP provides the reliability, ordering, flow-control, and congestion-control behaviors listed here. UDP intentionally provides a much smaller service.

## TCP versus UDP at a glance

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Reliable byte stream | Best-effort datagrams |
| Preserves byte order | Does not guarantee order |
| Retransmits lost data | No protocol-level retransmission |
| Flow and congestion control | No built-in flow or congestion control |
| More state and overhead | Small header and low overhead |

Neither is universally “better.” The application's requirements determine the appropriate transport behavior.

## Layer service relationship

Each layer uses services from the layer below and provides services to the layer above:

```text
Application → uses process delivery from Transport
Transport   → uses host delivery from Internet/IP
Internet    → uses local delivery from Link
```

## Related

- [[02-tcp-reliability|How TCP Provides Reliable Delivery]]
- [[03-udp|UDP]]
- [[04-ports-and-multiplexing|Ports and Multiplexing]]

