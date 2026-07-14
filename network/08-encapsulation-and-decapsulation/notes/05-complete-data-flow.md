# Complete Client-to-Server Data Flow

## Scenario

A browser requests:

```text
https://api.example.com/products/42
```

The complete operation includes more than one packet and often more than one protocol exchange.

## Before the HTTP request

1. **DNS** resolves `api.example.com` to an IP address, unless already cached.
2. The host checks its routing table to select a local path or default gateway.
3. **ARP** or IPv6 Neighbor Discovery resolves the local next-hop link address, unless cached.
4. A transport connection is established: TCP for HTTP/1.1 or HTTP/2, or QUIC over UDP for HTTP/3.
5. For HTTPS, TLS authenticates the server and establishes encryption keys.

## Sending the request

```text
Browser creates HTTP request
  ↓
TLS encrypts application bytes (HTTPS)
  ↓
TCP segments the byte stream
  ↓
IP creates packets
  ↓
Ethernet/Wi-Fi creates frames
  ↓
Physical layer transmits signals
```

## Across the network

Each router:

1. Receives a frame on one link.
2. Extracts and examines the IP packet.
3. Selects the next hop.
4. Encapsulates the packet for the next link.

Switches inside an Ethernet LAN forward frames without normally removing the IP packet for routing.

## At the server

```text
Signals received
  ↑ reconstruct frame
Ethernet/Wi-Fi frame
  ↑ extract IP packet
IP packet
  ↑ deliver to TCP/UDP
Transport data
  ↑ reassemble/decrypt as applicable
HTTP request
  ↑ parse
Server application
```

The server then creates an HTTP response, which follows the same encapsulation process in the reverse traffic direction. Its network route need not be identical to the request path.

## One request is not one packet

An application message can span multiple TCP segments and IP packets. Conversely, optimizations and protocol behavior may combine data. Do not assume a one-to-one relationship among:

- Application requests
- TCP writes or segments
- IP packets
- Ethernet frames

## Related

- [[03-http-request-response|HTTP Request–Response Communication]]
- [[02-tcp-reliability|How TCP Provides Reliable Delivery]]
- [[04-packet-journey|A Packet's Journey Across Networks]]

