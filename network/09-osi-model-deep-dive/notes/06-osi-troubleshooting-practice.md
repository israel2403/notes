# OSI Troubleshooting Practice

Use layers to organize evidence, but do not blindly test every layer in the same order. Start with the symptom and the cheapest discriminating test.

## Scenario: an HTTPS API is unreachable

| Layer | Question | Example evidence/tool |
|---:|---|---|
| L1 | Is the relevant interface/link operational? | Interface state and physical counters |
| L2 | Can the host reach its local next hop? | Neighbor/ARP state, VLAN configuration |
| L3 | Is there a forward and return route? | IP configuration, routing tables, traceroute |
| L4 | Can TCP establish a connection to port 443? | Connection test, SYN/SYN-ACK/RST capture |
| L5/L6 | Can the secure session and representation be established? | TLS handshake, certificate, protocol negotiation |
| L7 | Does the API accept and process the request? | HTTP status/body, application and proxy logs |

## Interpret useful symptoms

- **DNS failure:** application-layer name resolution; lower layers may still work to other IPs.
- **No route to host/network:** local L3 knowledge or an explicit network error.
- **Timeout:** silent drop, broken route/return path, unavailable host, or application delay.
- **Connection refused:** destination/nearby device actively rejected the transport connection.
- **TLS certificate error:** connectivity usually reached the TLS endpoint; identity/trust failed.
- **HTTP 401/403:** application-layer authentication/authorization response.
- **HTTP 404:** an HTTP endpoint responded but did not map the requested resource.
- **HTTP 502/503:** proxy/service dependency or availability problem at L7.

## Docker mapping

```text
L2: container attached to bridge, veth state
L3: container subnet, gateway, host forwarding/NAT
L4: published TCP/UDP port, listener
L7: service DNS name, HTTP path, application response
```

## AWS mapping

```text
L3: VPC CIDRs, subnet routes, gateways, peering/transit paths
L4: Security Groups, NACL protocol/ports, NLB listeners
L7: ALB listener rules, target health, HTTP/TLS behavior
```

AWS abstracts most customer-visible L1/L2 infrastructure. Troubleshoot the controls the platform exposes rather than assuming access to physical switches.

## Senior-engineer workflow

1. State the exact source, destination, protocol, and expected result.
2. Separate name resolution from IP reachability.
3. Separate routing from security policy.
4. Separate transport establishment from application success.
5. Observe both forward and return traffic when possible.
6. Identify every connection-terminating intermediary, such as NAT, proxy, firewall, or load balancer.
7. Record where each piece of evidence was collected.

## Related

- [[05-layered-troubleshooting|Layered Troubleshooting for Docker and AWS]]
- [[06-encapsulation-troubleshooting|Encapsulation-Based Troubleshooting]]
- [[03-multilayer-devices|Multilayer Devices and Home Routers]]
