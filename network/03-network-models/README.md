# Section 3 — Network Models: TCP/IP and OSI

> [!abstract] Goal
> Understand why network models exist, how TCP/IP and OSI organize communication, and how engineers use layer terminology to design and troubleshoot real systems.

## Prerequisite

- [[01-what-is-a-network|What Is a Network?]]
- [[02-network-components|The Five Components of a Network]]
- [[03-protocols-and-standards|Protocols and Standards]]

## Notes

1. [[01-why-network-models-exist|Why Network Models Exist]]
2. [[02-tcp-ip-model|The TCP/IP Model]]
3. [[03-osi-model|The OSI Model]]
4. [[04-tcp-ip-vs-osi|TCP/IP and OSI Comparison]]
5. [[05-layered-troubleshooting|Layered Troubleshooting for Docker and AWS]]

## Core mental model

Each layer provides a service to the layer above it and relies on the layer below it.

```text
Application data
      ↓
Transport between processes
      ↓
Routing between networks
      ↓
Delivery over the local link
      ↓
Signals and bits
```

TCP/IP is the protocol architecture used by real Internet networks. OSI is primarily a reference model and shared technical vocabulary. Engineers use both.

## Next topic

- Encapsulation and decapsulation
- Protocol Data Units (data, segment, packet, frame, bits)
- How headers are added and removed across a network path

