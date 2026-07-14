# Responsibilities of the Seven OSI Layers

## Layer 7 — Application

Provides network services directly useful to application processes.

Examples: HTTP, DNS, SMTP, IMAP, SSH, and FTP.

A browser is an application; HTTP is an application-layer protocol it implements. `GET` is an HTTP method used in a request—it is not a general command provided by the OSI model.

## Layer 6 — Presentation

Describes how information is represented so communicating systems can interpret it consistently.

Conceptual responsibilities include:

- Character and data encoding
- Serialization and syntax translation
- Compression
- Encryption/decryption

Examples often associated with these concerns include UTF-8, JSON, image formats, and cryptographic representation. In TCP/IP systems, these functions are commonly implemented by application protocols or libraries rather than a distinct L6 protocol stack.

## Layer 5 — Session

Describes establishing, coordinating, synchronizing, and ending dialogs between applications.

Possible responsibilities include:

- Session establishment and termination
- Dialog control
- Checkpoints and recovery of long exchanges
- Maintaining logical conversation state

Modern protocols distribute these responsibilities across applications, libraries, transport protocols, authentication systems, and application protocols. A web login session is not automatically “an OSI Layer 5 protocol.”

## Layer 4 — Transport

Provides process-to-process communication.

Responsibilities can include:

- Port-based multiplexing
- Segmentation and reassembly
- Reliable and ordered delivery
- Error detection and recovery
- Flow control
- Congestion control
- Connection establishment and termination

TCP provides all of these categories in some form. UDP provides ports, datagrams, and checksum protection without TCP's connection and reliability behavior.

> [!important]
> **Flow control** protects the receiver from an overly fast sender. **Congestion control** adapts to pressure in the network. They solve different problems.

## Layer 3 — Network

Provides logical addressing and packet delivery across different networks.

Responsibilities include:

- IP addressing and prefixes
- Route selection
- Packet forwarding
- TTL/Hop Limit handling
- Internetwork communication

IP is the central protocol. Routers are the characteristic L3 forwarding device.

## Layer 2 — Data Link

Provides local-link delivery using frames.

Responsibilities depend on the technology and can include:

- Framing
- Link-layer addressing
- Medium access
- Error detection
- Frame switching

MAC addresses are often called **physical addresses**, but that name can mislead: MAC addresses may be virtual, randomized, or changed in software. **Link-layer address** is more precise.

## Layer 1 — Physical

Defines how information is transmitted as symbols and signals through a medium.

Responsibilities include:

- Electrical, optical, and radio signaling
- Connectors and pinouts
- Frequencies and timing
- Modulation and line coding
- Link speeds and distance limits
- Physical media specifications

## Related

- [[03-osi-model|OSI Model Overview]]
- [[02-osi-protocol-and-device-map|OSI Protocol and Device Map]]
- [[05-why-layering-matters|Why Layering Matters]]

