# UDP and Best-Effort Delivery

## What UDP provides

UDP provides a minimal, connectionless **datagram** service. It adds source and destination ports plus a checksum around application data and passes each datagram to IP.

UDP preserves datagram boundaries: one sent datagram is conceptually one received datagram, if it arrives.

## What UDP does not provide

UDP itself does not guarantee:

- Delivery
- Ordering
- Duplicate suppression
- Retransmission
- Flow control
- Congestion control

An application can implement any needed behavior itself. QUIC, for example, runs over UDP but adds connections, security, reliability, stream multiplexing, and congestion control.

## Why use UDP?

- Small protocol overhead
- No TCP connection handshake
- Application controls timing and retransmission policy
- Supports multicast where available
- Useful when late data is less valuable than missing data

## Common examples

| Technology | Why UDP is useful |
|---|---|
| DNS | Small request/response exchanges; TCP is also used when needed |
| DHCP | A host can request configuration before having a usable IP setup |
| Voice/video | Timeliness may matter more than retransmitting old media |
| Online games | Applications often prioritize current state over old updates |
| QUIC / HTTP/3 | Builds modern secure transport behavior in user space over UDP |

> [!important]
> “UDP is fast” is an oversimplification. It provides fewer built-in services. Whether the overall application is faster depends on its design and network conditions.

## Related

- [[01-transport-layer-overview|Transport Layer Overview]]
- [[02-tcp-reliability|TCP Reliability]]
- [[04-ports-and-multiplexing|Ports and Multiplexing]]

