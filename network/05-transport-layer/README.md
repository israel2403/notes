# Section 5 — Transport Layer: TCP, UDP, and Ports

> [!abstract] Goal
> Understand how the transport layer delivers application data between processes, why TCP and UDP provide different services, and how ports enable multiple applications to share a host.

## Prerequisite

- [[02-tcp-ip-model|The TCP/IP Model]]
- [[01-application-layer|The TCP/IP Application Layer]]
- [[02-client-server-architecture|Client–Server Architecture]]
- [[03-http-request-response|HTTP Request–Response Communication]]

## Notes

1. [[01-transport-layer-overview|Transport Layer Overview]]
2. [[02-tcp-reliability|How TCP Provides Reliable Delivery]]
3. [[03-udp|UDP and Best-Effort Delivery]]
4. [[04-ports-and-multiplexing|Ports and Multiplexing]]
5. [[05-layer-interactions|Adjacent Layers and Peer Communication]]
6. [[06-transport-layer-in-docker-and-aws|Transport-Layer Thinking in Docker and AWS]]

## Core mental model

```text
Application process                         Application process
      │                                           │
      └── TCP or UDP, identified by ports ────────┘
                    │
               IP network
```

The network layer delivers data to a **host**. The transport layer helps deliver it to the correct **process** on that host.

## Next topics

- TCP connection establishment and termination
- TCP sequence numbers, acknowledgments, windows, and retransmission
- Encapsulation and Protocol Data Units
- Sockets and connection identification

