# A Packet's Journey Across Networks

## Example topology

```text
Client                 Router A          Router B               Server
192.168.1.10 ───────── 192.168.1.1 ──── 203.0.113.9 ───────── 10.20.0.15
```

Assume the client determines that the server is outside its local prefix.

## Step-by-step

1. The application creates data for the server.
2. The transport layer adds source and destination ports.
3. IP adds the client's source IP and server's destination IP.
4. The client consults its routing table and selects its default gateway.
5. The link layer delivers a frame to the gateway on the local network.
6. The router removes the incoming link-layer framing and examines the IP packet.
7. It selects a route, decreases TTL/Hop Limit, and creates new link-layer framing for the next hop.
8. Each router repeats the network-layer forwarding process.
9. The destination host recognizes its IP, removes the IP header, and passes the payload upward.
10. The transport layer delivers the data to the correct application endpoint.

## What normally stays and what changes

Without NAT or tunneling:

| Information | Across router hops |
|---|---|
| Source/destination IP | Usually stays end-to-end |
| Source/destination transport port | Usually stays end-to-end |
| Link-layer source/destination | Changes at every routed link |
| IPv4 TTL / IPv6 Hop Limit | Decreases at every router |
| Link-layer frame | Replaced at every routed link |

NAT can rewrite IP addresses and ports. Tunnels can add an outer set of headers, so real paths may be more complex.

## Forward and return paths

Communication requires the response to find a valid route back. The return path does not have to be identical to the forward path, but stateful firewalls and NAT devices can make asymmetric routing problematic.

## Related

- [[03-routing-and-forwarding|Routing and Forwarding]]
- [[05-network-layer-encapsulation|IP Headers and Encapsulation]]
- [[05-layer-interactions|Adjacent Layers and Peer Communication]]

