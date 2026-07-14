# Protocol Data Units and Their Names

## PDU definition

A **Protocol Data Unit (PDU)** is the formatted unit handled by a protocol at a particular layer.

## Common terminology

| Layer | Common PDU name | Example |
|---|---|---|
| Application | Data or message | HTTP request, DNS message |
| Transport with TCP | Segment | TCP header + application bytes |
| Transport with UDP | Datagram | UDP header + application message |
| Network | Packet or IP datagram | IP header + transport payload |
| Data Link | Frame | Ethernet header + IP packet + FCS |
| Physical | Bits, symbols, or signals | Electrical, optical, or radio transmission |

```text
Application: DATA
Transport:   [ TCP | DATA ]                         segment
Network:     [ IP | TCP | DATA ]                    packet
Data Link:   [ ETH | IP | TCP | DATA | FCS ]        frame
Physical:    010... / encoded symbols and signals
```

## Vocabulary nuances

- **Packet** is often used informally for almost any network unit. In precise layered discussion, it usually means an IP packet.
- TCP is a byte-stream protocol; “segment” describes a TCP transmission unit, not an application message boundary.
- UDP's transport unit is a datagram, and IP packets are also historically called datagrams. State the layer when ambiguity matters.
- The physical layer does not merely receive a neat list of abstract bits; it encodes and recovers symbols/signals according to the physical technology.
- Hardware offloads can make a packet capture on a host appear different from what is transmitted on the wire.

## English and Spanish reference

| English | Spanish |
|---|---|
| Data / message | Datos / mensaje |
| Segment | Segmento |
| Packet | Paquete |
| Frame | Trama |
| Bits | Bits |
| Header | Cabecera / encabezado |
| Trailer | Cola / tráiler |
| Payload | Carga útil |
| Encapsulation | Encapsulación |
| Decapsulation | Desencapsulación |

## Related

- [[01-encapsulation|Encapsulation at the Sender]]
- [[02-tcp-reliability|How TCP Provides Reliable Delivery]]
- [[03-ethernet-frames-and-mac-addresses|Ethernet Frames and MAC Addresses]]

