# How TCP Provides Reliable Delivery

## TCP's abstraction

TCP provides applications with a **reliable, ordered byte stream**. An application writes bytes; TCP divides them into segments for transmission and reconstructs the stream at the receiver.

TCP does not preserve application message boundaries. Two application writes may arrive through one read, or one write may require multiple reads.

## Simplified loss-recovery example

```text
Sender                                      Receiver
  │── bytes starting at sequence 1 ──────────>│
  │── bytes starting at sequence 1001 ── X    │  lost
  │── bytes starting at sequence 2001 ───────>│  out of order
  │<─ ACK: next expected byte is 1001 ─────────│
  │── retransmit bytes from sequence 1001 ────>│
  │<─ cumulative ACK ──────────────────────────│
```

The numbers represent positions in a byte stream, not simply “packet 1, packet 2, packet 3.” Sequence numbers allow TCP to detect missing, duplicate, and out-of-order data.

## Core mechanisms

### Sequence numbers

Identify the position of bytes within the stream.

### Acknowledgments

An acknowledgment normally states the **next byte expected**. TCP acknowledgments are cumulative: acknowledging byte position `3001` confirms receipt of the contiguous bytes before it.

### Retransmission

The sender retransmits data when it infers loss, commonly through:

- A retransmission timeout
- Repeated acknowledgments and fast retransmit
- Selective acknowledgment information when supported

### Checksum

Detects corruption affecting the TCP header or payload. Corrupted segments are discarded rather than repaired in place; missing data is recovered through retransmission.

### Receive window and flow control

The receiver advertises how much data it can currently accept. This prevents a fast sender from overwhelming the receiver's buffers.

### Congestion control

The sender adjusts its transmission rate in response to signs of network congestion. This protects the network, while flow control protects the receiving endpoint.

## What TCP does not guarantee

- That a server application is healthy
- That an HTTP request is valid
- That data has been committed to a database
- A maximum delivery time
- Continued delivery after a permanent network failure

A successful TCP connection proves transport connectivity, not business success.

## HTTP relationship

HTTP/1.1 and HTTP/2 commonly rely on TCP for reliable transport. HTTP itself defines web request/response semantics; TCP supplies the ordered byte stream below it. HTTP/3 instead uses QUIC over UDP and obtains reliability from QUIC.

## Related

- [[03-http-request-response|HTTP Request–Response Communication]]
- [[04-ports-and-multiplexing|Ports and Multiplexing]]
- [[05-layer-interactions|Adjacent Layers and Peer Communication]]

