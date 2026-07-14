# Section 4 — Application Layer and Client–Server Architecture

> [!abstract] Goal
> Understand what the TCP/IP application layer defines, how client–server communication works, and how HTTP allows different applications to interoperate.

## Prerequisite

- [[02-tcp-ip-model|The TCP/IP Model]]
- [[03-osi-model|The OSI Model]]
- [[04-tcp-ip-vs-osi|TCP/IP and OSI Comparison]]

## Notes

1. [[01-application-layer|The TCP/IP Application Layer]]
2. [[02-client-server-architecture|Client–Server Architecture]]
3. [[03-http-request-response|HTTP Request–Response Communication]]
4. [[04-application-layer-in-docker-and-aws|Application-Layer Thinking in Docker and AWS]]

## Core mental model

```text
Client application                 Server application
       │                                  │
       └──── request using a protocol ───>│
       │<─── response using the protocol ─┘
```

The application layer defines **communication services and rules**. It does not define the complete applications that use those rules.

## Next topics

- Transport layer: TCP, UDP, ports, and sockets
- Encapsulation and decapsulation
- HTTP headers, methods, status codes, and message bodies

