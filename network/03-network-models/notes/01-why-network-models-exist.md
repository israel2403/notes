# Why Network Models Exist

## Definition

A **network model** is a layered framework that describes the responsibilities, protocols, interfaces, and interactions required for network communication.

It turns one large problem—moving application data between devices—into smaller problems with clear boundaries.

## Why layers are useful

- **Interoperability:** products from different vendors can communicate.
- **Modularity:** one layer can evolve without redesigning every other layer.
- **Abstraction:** applications do not need to understand cables or radio signals.
- **Specialization:** each protocol solves a limited class of problems.
- **Troubleshooting:** engineers can isolate failures by layer.
- **Shared vocabulary:** terms such as L2, L3, and L4 have understood meanings.

## Before common standards

Early computer networks often used incompatible vendor-specific architectures and protocol suites. Organizations could become locked into one ecosystem because systems using different protocols could not communicate directly.

TCP/IP eventually became the dominant open protocol suite for internetworking and is the foundation of the Internet. Common standards allow a cable, network card, operating system, or application from one vendor to interoperate with equipment from another.

## Separation of responsibilities

```text
Higher layers → closer to users and applications
Middle layers → process delivery and routing
Lower layers  → local delivery, signals, and physical media
```

A layer should expose what the layer above needs while hiding unnecessary implementation details. For example, an HTTP client uses a transport connection without controlling how Ethernet encodes bits on a cable.

## Models are maps, not the territory

Real protocols do not always fit perfectly into one layer. Models are still valuable because they give engineers a consistent way to reason and communicate. Use the model to clarify reality, not to force every technology into a perfect box.

## Related

- [[02-tcp-ip-model|The TCP/IP Model]]
- [[03-osi-model|The OSI Model]]
- [[04-tcp-ip-vs-osi|TCP/IP and OSI Comparison]]

