# The TCP/IP Model

## What it is

The **TCP/IP model** is the practical architecture behind the Internet. It organizes a suite of interoperable protocols into layers.

TCP and IP are two important protocols in the suite, but “TCP/IP” refers to the broader architecture—not only those two protocols.

## The four-layer model

| Layer | Responsibility | Examples |
|---|---|---|
| Application | Services used by applications | HTTP, DNS, SSH, DHCP, TLS |
| Transport | Process-to-process communication | TCP, UDP, QUIC |
| Internet | Addressing and routing across networks | IPv4, IPv6, ICMP |
| Link | Delivery over the directly connected network | Ethernet, Wi-Fi, ARP/Neighbor Discovery |

```text
Application  HTTP request, DNS query, SSH session
Transport    TCP/UDP ports and process delivery
Internet     IP addresses and routing
Link         local frames, interfaces, and physical transmission
```

## The five-layer teaching model

Many courses and engineering discussions split TCP/IP's Link layer into two layers:

| Layer | Responsibility |
|---|---|
| Application | Application network services |
| Transport | End-to-end process communication |
| Network / Internet | Routing packets between networks |
| Data Link | Frames and local-network delivery |
| Physical | Bits, signals, connectors, and radio |

This is often called the **five-layer Internet model**. It is useful for diagnostics because “the cable has no signal” and “the Ethernet frame cannot reach its neighbor” are different failure classes.

> [!important]
> Always identify which model a layer number refers to. “Layer 2” normally uses OSI terminology, not the four-layer TCP/IP numbering.

## RFCs and the IETF

Internet technologies are documented in the **RFC series** (“Request for Comments”). The RFC Editor publishes the series, while standards work is commonly developed through the **Internet Engineering Task Force (IETF)**.

Not every RFC is a standard. An RFC may be standards-track, informational, experimental, a best-current-practice document, or have another status.

Useful primary sources:

- [RFC Editor](https://www.rfc-editor.org/)
- [IETF Datatracker](https://datatracker.ietf.org/)

## Related

- [[03-protocols-and-standards|Protocols and Standards]]
- [[03-osi-model|The OSI Model]]
- [[04-tcp-ip-vs-osi|TCP/IP and OSI Comparison]]

