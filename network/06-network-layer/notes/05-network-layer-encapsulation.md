# IP Headers and Encapsulation

## Moving down the sender's stack

Each layer treats the higher layer's output as payload and adds its own control information.

```text
Application: [ HTTP message ]
Transport:   [ TCP header | HTTP message ]
Network:     [ IP header  | TCP header | HTTP message ]
Link:        [ frame hdr  | IP header  | TCP header | HTTP message | trailer ]
```

The complete IP unit is called an **IP packet**. TCP's unit is commonly called a **segment**, UDP's a **datagram**, and the link-layer unit a **frame**.

## Important IP header information

An IPv4 or IPv6 header contains information used for network delivery, including:

- Source IP address
- Destination IP address
- Identification of the next encapsulated protocol, such as TCP or UDP
- TTL (IPv4) or Hop Limit (IPv6)
- Length and other protocol-specific control fields

Routers primarily inspect network-layer information to forward ordinary IP traffic. Firewalls and other middleboxes may inspect transport or application information too.

## At the receiver

The process is reversed:

```text
Frame received
  → validate/remove link information
  → inspect/remove IP header
  → inspect TCP/UDP information
  → deliver application data to the correct process
```

This is **decapsulation**.

## Protocol example correction

HTTP commonly uses TCP for HTTP/1.1 and HTTP/2. DNS commonly uses both UDP and TCP. Any valid application/transport combination depends on the protocol design; the example stack is not universal.

## Related

- [[05-layer-interactions|Adjacent Layers and Peer Communication]]
- [[03-http-request-response|HTTP Request–Response Communication]]
- [[02-tcp-reliability|How TCP Provides Reliable Delivery]]
- [[04-packet-journey|A Packet's Journey]]

