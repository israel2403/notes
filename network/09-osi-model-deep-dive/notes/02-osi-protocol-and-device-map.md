# OSI Protocol and Device Map

Layer mappings are useful approximations, not immutable laws.

## Reference map

| OSI layer | Protocols/concepts | Characteristic devices or functions |
|---:|---|---|
| 7 Application | HTTP, DNS, SMTP, SSH | Application proxy, WAF, API gateway, L7 load balancer |
| 6 Presentation | Encoding, serialization, encryption | TLS termination, codecs, format translators |
| 5 Session | Dialog/session coordination | Session-aware gateways and application software |
| 4 Transport | TCP, UDP, ports | Stateful firewall, L4 load balancer |
| 3 Network | IPv4, IPv6, ICMP | Router, L3 switch |
| 2 Data Link | Ethernet, Wi-Fi framing, PPP, HDLC | Ethernet switch, bridge, wireless access point |
| 1 Physical | Copper, fiber, radio, signaling | Cables, transceivers, repeaters, antennas |

## Why mappings are approximate

Many systems inspect or implement multiple layers:

- A firewall may filter IPs and ports, track TCP state, and inspect HTTP.
- A load balancer may terminate TCP/TLS and route HTTP requests.
- A wireless access point processes radio signals, Wi-Fi frames, and bridging behavior.
- A host runs applications while its operating system and interface implement lower layers.
- Ethernet standards specify important L1 and L2 behavior.

Calling something an “L7 device” identifies its highest relevant decision-making or advertised function. It does not mean the box is unaware of every lower-layer mechanism needed to communicate.

## Common application-layer equipment

| Function | What it examines or changes |
|---|---|
| Forward/reverse proxy | Terminates and creates application connections |
| Web Application Firewall (WAF) | Applies policy using HTTP/application information |
| API gateway | Routes, authenticates, transforms, and limits API requests |
| L7 load balancer | Selects targets using hostname, path, headers, or other application data |

Not every firewall is application-aware. A simple packet filter may operate mainly with L3/L4 fields.

## Common lower-layer equipment

- **Router:** forwards IP packets between different networks.
- **Switch:** forwards frames inside an L2 broadcast domain/VLAN.
- **Access point:** connects wireless stations to a network and bridges Wi-Fi and Ethernet behavior.
- **Repeater/media converter:** regenerates or converts physical-layer signaling.

## Related

- [[03-multilayer-devices|Multilayer Devices and Home Routers]]
- [[05-media-access-and-switching|Media Access and Ethernet Switching]]
- [[03-routing-and-forwarding|Routing and Forwarding]]

