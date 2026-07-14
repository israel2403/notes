# TCP/IP and OSI Comparison

## Layer mapping

The mapping is conceptual rather than exact.

| OSI model | Five-layer Internet model | Four-layer TCP/IP model |
|---|---|---|
| 7 Application | Application | Application |
| 6 Presentation | Application | Application |
| 5 Session | Application | Application |
| 4 Transport | Transport | Transport |
| 3 Network | Network / Internet | Internet |
| 2 Data Link | Data Link | Link |
| 1 Physical | Physical | Link |

```text
OSI                 TCP/IP
7 Application ┐
6 Presentation├─── Application
5 Session     ┘
4 Transport   ──── Transport
3 Network     ──── Internet
2 Data Link   ┐
1 Physical    ┴─── Link
```

## The practical distinction

| TCP/IP | OSI |
|---|---|
| Practical Internet architecture and protocol suite | Conceptual reference model |
| Usually represented with four layers | Defines seven layers |
| Describes technologies used in real networks | Provides detailed terminology for reasoning about them |
| Developed around working Internet protocols | Defines services and responsibilities independently of a specific suite |

TCP/IP “won” operationally because it became the basis of the Internet. OSI did not disappear: its layer model remains the dominant shorthand for describing where technologies and failures operate.

## Avoid these mistakes

- Do not say OSI is the protocol suite used by the Internet.
- Do not assume every protocol fits perfectly into one OSI layer.
- Do not confuse TCP/IP's four layers with the five-layer teaching model.
- Do not use a layer number without knowing which model is being referenced.
- Do not interpret “Layer 7” as meaning only HTTP; it broadly means application-layer awareness.

## Senior-engineer takeaway

Use **TCP/IP to understand what the network actually runs** and **OSI terminology to describe responsibilities and isolate problems**.

## Related

- [[01-why-network-models-exist|Why Network Models Exist]]
- [[02-tcp-ip-model|The TCP/IP Model]]
- [[03-osi-model|The OSI Model]]

