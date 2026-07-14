# Encapsulation-Based Troubleshooting

Encapsulation gives engineers an ordered way to test a failing connection instead of treating “the network” as one component.

## Map evidence to layers

| Evidence | What it suggests |
|---|---|
| Interface has no link | Physical/interface problem |
| FCS or physical error counters increase | L1/L2 transmission problem |
| ARP/neighbor resolution fails | Local L2/L3 adjacency problem |
| No matching route | Network-layer configuration problem |
| TCP SYN gets no response | Route, firewall, return path, or listener problem |
| TCP RST returns | Host reached; port closed or connection actively rejected |
| TLS handshake fails | Transport worked; investigate identity, trust, versions, or interception |
| HTTP `404` returns | HTTP path reached a server, but resource/routing is wrong |
| HTTP `503` returns | Application/proxy is available enough to respond, but service/upstream is unavailable |

## Packet-capture thinking

A packet capture exposes headers at several layers:

```text
Ethernet: source/destination MAC, EtherType
IP:       source/destination IP, TTL, next protocol
TCP:      source/destination port, flags, sequence/ACK numbers
HTTP:     method, target, status, fields—if visible and decoded
```

HTTPS encrypts HTTP contents, so a normal network capture can usually see IP/TCP or UDP/QUIC metadata but not plaintext paths, headers, or bodies.

## Capture location matters

The same flow looks different at different points:

- Before versus after NAT
- Host interface versus container interface
- Client side versus server side
- Before versus after a proxy or load balancer
- Host capture versus actual wire due to checksum/segmentation offload

Always record **where** the observation was made.

## Docker example

```text
Client → host published port → NAT/forwarding → container interface → process
```

Capture or inspect progressively:

1. Is the process listening inside the container?
2. Does traffic arrive at the host interface?
3. Does the publishing/NAT rule translate it?
4. Does it reach the container interface?
5. Does the response traverse the reverse path?

## AWS example

AWS does not expose ordinary packet capture at every managed hop, so combine:

- Application and proxy logs
- Load-balancer access logs and target health
- VPC Flow Logs
- Reachability Analyzer
- Route-table inspection
- Security Group and Network ACL review
- Packet capture on controlled EC2 instances when necessary

VPC Flow Logs contain flow metadata, not application payloads.

## Related

- [[05-layered-troubleshooting|Layered Troubleshooting]]
- [[04-application-layer-in-docker-and-aws|Application Layer in Docker and AWS]]
- [[06-link-layers-in-docker-and-aws|Link Layers in Docker and AWS]]
