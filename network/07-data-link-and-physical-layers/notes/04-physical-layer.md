# The Physical Layer

## Responsibility

The **Physical layer (OSI Layer 1)** transmits and receives a stream of bits through a physical or wireless medium by representing them as signals.

Depending on the technology, information may be represented through:

- Electrical signaling over copper
- Light pulses over fiber
- Radio-frequency signals through the air

The mapping is more sophisticated than “one simple signal equals one bit.” Real systems use line coding, modulation, symbol rates, clock recovery, and multiple signal levels to transmit data efficiently.

## What L1 specifies

Physical-layer standards can define:

- Connectors and pinouts
- Cable and fiber characteristics
- Frequencies and wavelengths
- Signal levels and modulation
- Timing and synchronization
- Supported data rates
- Maximum distances
- Duplex and negotiation behavior

## Common media

| Medium | Strengths | Common concerns |
|---|---|---|
| Twisted-pair copper | Inexpensive, supports power delivery | Distance, interference, cable category |
| Fiber optic | Long distance, high capacity, immune to electromagnetic interference | Optics, connector cleanliness, bend limits |
| Radio/Wi-Fi | Mobility, no cable to endpoint | Interference, attenuation, shared airtime |

## Typical Layer 1 symptoms

- Interface reports link down
- Damaged or incorrect cable
- Unsupported speed or transceiver
- Dirty fiber connector
- Weak wireless signal or interference
- Speed/duplex negotiation problem
- High physical error counters

## Virtual networking nuance

Virtual interfaces, bridges, and virtual cables emulate L1/L2 behavior in software. Their bytes ultimately reach physical hardware somewhere, but a container or virtual machine may see a completely virtual link.

In public cloud environments, customers generally configure logical interfaces and networks while the provider manages the underlying physical fabric.

## Related

- [[02-data-link-layer|The Data Link Layer]]
- [[01-hop-by-hop-delivery|Hop-by-Hop Delivery]]
- [[06-link-layers-in-docker-and-aws|Link Layers in Docker and AWS]]

