# Decapsulation at the Receiver

## Definition

**Decapsulation** is the reverse of encapsulation. Each receiving layer validates and interprets its protocol information, removes or logically consumes it, and passes the remaining payload upward.

“De-encapsulation” is sometimes understood, but **decapsulation** is the standard English term.

## Receiver flow

### 1. Physical layer

The network interface receives physical signals and reconstructs the transmitted bit/symbol stream.

### 2. Data Link layer

Ethernet processing:

- Recognizes frame boundaries.
- Checks whether the destination is acceptable.
- Validates the FCS when available to the receiver.
- Uses EtherType to identify the upper-layer protocol.
- Passes the IP packet upward.

An interface may accept more than frames addressed to its individual MAC. Broadcast, subscribed multicast, and promiscuous-mode traffic are important exceptions.

### 3. Network layer

IP processing:

- Validates relevant header fields.
- Determines whether the packet is for this host or must be forwarded.
- Uses its protocol/next-header field to identify TCP, UDP, ICMP, or another payload.
- Passes the payload to the appropriate protocol.

### 4. Transport layer

TCP processing can:

- Validate the checksum.
- Associate the segment with a connection/socket.
- Process sequence numbers and acknowledgments.
- Reorder data and trigger retransmission behavior.
- Deliver contiguous application bytes to the process bound to the destination port.

UDP instead delivers a valid datagram to the matching socket without TCP's connection, ordering, or retransmission mechanisms.

### 5. Application layer

The HTTP implementation parses the request line, header fields, and optional message body. The server application receives the resulting request and executes application logic.

## Validation can stop processing

At any layer, data may be dropped instead of passed upward:

- Invalid Ethernet FCS
- Unsupported EtherType
- Invalid IP header or expired TTL/Hop Limit
- No local route/ownership for the destination
- Invalid transport checksum
- No socket listening on the destination port
- Firewall policy rejection
- Malformed HTTP message

The exact behavior may include silent discard or an error response such as ICMP, TCP RST, or an HTTP status code.

## Related

- [[01-encapsulation|Encapsulation at the Sender]]
- [[04-router-processing|What Happens at a Router]]
- [[06-encapsulation-troubleshooting|Encapsulation-Based Troubleshooting]]

