# Encapsulation at the Sender

## Definition

**Encapsulation** is the process by which each protocol layer wraps data from the layer above with the control information needed to provide its service.

This control information is usually placed in a **header**. Some protocols also use a **trailer**.

## Sender flow

Assume a browser sends an HTTP/1.1 request using TCP over IPv4 and Ethernet.

### 1. Application layer

The application constructs an HTTP message:

```http
GET /products/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

The request line and header fields are parts of the HTTP message. `GET` is not itself a generic “HTTP header.”

### 2. Transport layer

TCP treats the HTTP message as bytes and adds TCP control information:

```text
[ TCP header | HTTP message ]
```

The TCP header includes source/destination ports, sequence and acknowledgment information, flags, windows, and a checksum.

### 3. Network layer

IP treats the TCP segment as its payload and adds an IP header:

```text
[ IP header | TCP header | HTTP message ]
```

The IP header includes source/destination IP addresses and identifies TCP as its payload protocol.

### 4. Data Link layer

Ethernet places the IP packet inside a frame:

```text
[ Ethernet header | IP header | TCP header | HTTP message | FCS ]
```

The Ethernet header identifies the local source and next-hop destination. The Frame Check Sequence is a trailer used for error detection.

### 5. Physical layer

The interface encodes the frame into a stream of physical symbols/signals and transmits it over copper, fiber, or radio.

## Payload is relative

“Payload” means the data carried by the protocol currently being discussed:

- The HTTP message is TCP payload.
- The TCP segment is IP payload.
- The IP packet is Ethernet payload.

## Layer abstraction

Conceptually, each layer treats the higher-layer unit as opaque payload. Real implementations may use checksum offload, segmentation offload, encryption, firewalls, or deep packet inspection, so software and hardware boundaries are not always as clean as the model suggests.

## Related

- [[02-decapsulation|Decapsulation at the Receiver]]
- [[03-pdu-names|Protocol Data Units]]
- [[03-http-request-response|HTTP Request–Response Communication]]

