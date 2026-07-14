# Protocols and Standards

## Protocol

A **protocol** is a set of rules for communication between participants. It defines some combination of:

- Message format
- Meaning of each field
- Order of messages
- Valid responses
- Error handling
- Timing and state transitions

A telephone conversation is a useful analogy:

```text
Caller dials → receiver answers → greeting → identification → conversation
```

The shared sequence prevents both people from behaving incompatibly. Network protocols provide precise, machine-readable rules.

### Examples

| Protocol | Purpose |
|---|---|
| IP | Address and route packets across networks |
| TCP | Provide a reliable, ordered byte stream |
| UDP | Send independent datagrams with low overhead |
| DNS | Translate names into IP addresses and other records |
| HTTP | Exchange web requests and responses |
| TLS | Protect communication with encryption and authentication |

## Standard

A **standard** is a documented specification accepted by a standards body, industry group, or broad convention. Its purpose is interoperability: independently built systems can work together.

A standard may define:

- A communication protocol
- A physical connector or signal
- Cable wiring and pin assignments
- Data formats or system behavior

Therefore, **protocol** and **standard** are not opposites:

- A protocol describes communication rules.
- A standard gives a specification recognized for interoperable use.
- A protocol can also be standardized.

HTTP and TCP/IP protocols are defined in Internet standards. Cable pinouts can be standards without being communication protocols.

## Important organizations

| Organization | Area |
|---|---|
| IETF | Internet protocols, published mainly as RFCs |
| IEEE | LAN technologies such as Ethernet (`802.3`) and Wi-Fi (`802.11`) |
| ISO | International standards; known in networking for the OSI reference model |

> [!note]
> An **RFC** is a publication in the IETF stream. Not every RFC is an Internet Standard; its status matters.

## Why standards matter

Without common standards, a browser from one vendor might not communicate with a server from another, or one network card might require vendor-specific cabling. Standards make the global Internet and multi-vendor networks possible.

## Related

- [[02-network-components|The Five Components of a Network]]
- [[04-networking-for-docker-and-aws|Networking for Docker and AWS]]

