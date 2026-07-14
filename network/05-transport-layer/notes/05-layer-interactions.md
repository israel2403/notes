# Adjacent Layers and Peer Communication

Network models describe two different relationships.

## 1. Service relationship between adjacent layers

A layer provides a service to the layer directly above it and uses the layer below it.

```text
HTTP
 │ uses a reliable byte stream
TCP
 │ uses packet delivery between hosts
IP
 │ uses delivery over the local link
Ethernet / Wi-Fi
```

This is a logical relationship inside each endpoint's networking stack.

## 2. Peer relationship across endpoints

The same layer on each endpoint follows a common protocol.

```text
Client HTTP  <···· HTTP semantics ····>  Server HTTP
Client TCP   <···· TCP semantics  ····>  Server TCP
Client IP    <····· IP semantics  ·····> Server IP
```

The dotted lines represent **logical peer communication**. In reality, TCP information travels inside IP packets and link-layer frames; one TCP implementation does not bypass lower layers to speak directly to the other.

## Headers enable protocol communication

Each protocol attaches control information understood by its peer:

- HTTP fields describe application requests and responses.
- TCP headers carry ports, sequence numbers, acknowledgments, flags, and windows.
- IP headers carry source/destination addresses and routing-related information.
- Ethernet headers carry local-link addressing and frame information.

Adding these headers as data moves down the stack is called **encapsulation**. Removing and interpreting them at the receiver is **decapsulation**.

## Why this distinction matters

An application can use TCP reliability without knowing TCP sequence numbers. TCP can use IP delivery without deciding the complete route itself. Each layer solves its problem through its peer protocol while depending on lower-layer services.

## Related

- [[01-why-network-models-exist|Why Network Models Exist]]
- [[02-tcp-reliability|How TCP Provides Reliable Delivery]]
- [[04-tcp-ip-vs-osi|TCP/IP and OSI Comparison]]

