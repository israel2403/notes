# IP Addressing and Network Prefixes

## What an IP address identifies

An IP address is normally assigned to a **network interface**, not permanently to an entire device or person.

A host may have several interfaces and addresses:

```text
Laptop
├── Wi-Fi interface:     192.168.1.20
├── VPN interface:       10.8.0.4
└── Loopback interface:  127.0.0.1
```

An address can change when the device connects to another network or receives a new DHCP lease.

## Uniqueness has a scope

An address must be unambiguous within the scope where it is routed.

- A public unicast IP address must be globally unique while assigned.
- Private IPv4 addresses can be reused in different isolated networks.
- The same private address cannot normally identify two interfaces in one overlapping routing domain without additional mechanisms.
- Loopback and link-local addresses have still narrower scopes.

Therefore, “every device has a globally unique address” is not generally correct.

## Addresses are hierarchical

An IP address is interpreted together with a **prefix length** that identifies a network prefix.

```text
192.168.10.42/24
└ network ─┘ host/interface part

Network prefix: 192.168.10.0/24
```

The prefix groups addresses for scalable routing. A router can store one route for an entire prefix instead of one route for every host.

## CIDR notation

**Classless Inter-Domain Routing (CIDR)** notation uses `/n` to state how many leading bits form the network prefix.

| Prefix | Number of IPv4 addresses | Typical interpretation |
|---|---:|---|
| `/8` | 16,777,216 | Very large prefix |
| `/16` | 65,536 | Large prefix |
| `/24` | 256 | Common small subnet size |
| `/32` | 1 | One IPv4 address/host route |

Not every address in an IPv4 subnet is assignable to a host; network, broadcast, and platform-reserved addresses may reduce usable capacity.

## Address versus port

```text
IP address → locates an interface through the network
Port       → identifies a transport endpoint on a host
```

For example, `192.168.10.42:8080` combines an IP address and a port, but the two belong to different layers.

## Related

- [[04-ports-and-multiplexing|Ports and Multiplexing]]
- [[03-routing-and-forwarding|Routing and Forwarding]]
- [[01-network-layer-overview|Network Layer Overview]]

