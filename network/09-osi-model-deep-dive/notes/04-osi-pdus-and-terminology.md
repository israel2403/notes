# OSI PDUs and Layer Terminology

## PDU

**PDU** means **Protocol Data Unit**: the formatted information handled by a protocol at a particular layer.

Cisco and other networking material may use generic names such as:

- L1 PDU
- L2 PDU
- L3 PDU
- L4 PDU
- L7 PDU

These simply mean “the PDU associated with that layer.” In everyday engineering, the specific names are usually clearer.

## Specific names

| OSI layer | Generic term | Common specific name |
|---:|---|---|
| 7–5 | L7/L6/L5 PDU | Data or message |
| 4 | L4 PDU | TCP segment or UDP datagram |
| 3 | L3 PDU | Packet / IP datagram |
| 2 | L2 PDU | Frame |
| 1 | L1 PDU | Bits, symbols, or signals |

## Encapsulation view

```text
L7–L5  application data
          ↓
L4     [ transport header | data ]                   segment/datagram
          ↓
L3     [ IP header | transport header | data ]       packet
          ↓
L2     [ frame header | IP packet | frame trailer ]  frame
          ↓
L1     encoded symbols/signals
```

## Common layer shorthand

| Term | Meaning |
|---|---|
| L2 domain | A local switching/broadcast domain |
| L3 boundary | A point where routing occurs |
| L4 policy | Policy based on protocol and transport ports/state |
| L7 routing | Routing based on application information |
| Layer 2 switch | Forwards frames using link-layer information |
| Layer 3 switch | Performs both switching and IP routing |

## Precision rules

- Use “frame” for Ethernet/Wi-Fi L2 data.
- Use “IP packet” when referring specifically to L3.
- Use “TCP segment” or “UDP datagram” at L4.
- “Packet” is acceptable as a generic informal word, but state the layer when ambiguity matters.
- Layer numbers normally refer to OSI terminology unless another model is explicitly named.

## Related

- [[03-pdu-names|Protocol Data Units and Their Names]]
- [[01-encapsulation|Encapsulation at the Sender]]
- [[02-decapsulation|Decapsulation at the Receiver]]

