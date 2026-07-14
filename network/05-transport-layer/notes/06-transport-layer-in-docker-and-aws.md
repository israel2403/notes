# Transport-Layer Thinking in Docker and AWS

Docker port publishing, AWS Security Groups, load balancers, and health checks all depend heavily on transport protocols and ports.

## Docker port publishing

```text
Client → host TCP port 8080 → container TCP port 8080 → application
```

Example:

```yaml
services:
  api:
    image: orders-api
    ports:
      - "8080:8080"
```

The first port is the host port; the second is the container port. Publishing TCP does not automatically publish UDP. UDP must be declared explicitly when required:

```yaml
ports:
  - "5353:5353/udp"
```

Containers communicating on the same Docker network normally use the container's service port directly, not its host-published port.

## AWS security rules

A Security Group rule includes a protocol and port range, plus a source or destination. Allowing TCP 443 does not allow UDP 443; this distinction matters for HTTP/3.

```text
Source → protocol + destination port → destination
```

Security Groups are stateful: return traffic for an allowed connection is automatically permitted. Network ACLs are stateless, so their inbound and outbound rules must independently allow the necessary traffic, including return traffic on ephemeral ports.

## ALB and NLB

| Service | Primary awareness |
|---|---|
| Application Load Balancer | HTTP/HTTPS application data (L7) |
| Network Load Balancer | TCP, UDP, and TLS connections/flows (L4) |

The selected load balancer must support the required transport and application protocol.

## Practical symptoms

| Symptom | Transport-layer clue |
|---|---|
| Connection refused | Destination reachable, but no listener or an active rejection |
| TCP timeout | SYN or response may be dropped, misrouted, or filtered |
| TCP connects but request hangs | Transport established; application or downstream dependency may be stuck |
| Intermittent resets | Process, proxy, load balancer, timeout, or network-path issue |
| UDP request gets no response | Could be loss, filtering, wrong port, or application behavior; UDP has no handshake |

## Debugging questions

1. Is the application listening on TCP or UDP?
2. Which local address and port is it bound to?
3. Is Docker publishing the correct protocol and port?
4. Do Security Groups and NACLs allow that protocol and port?
5. Is the load balancer configured for the correct transport?
6. Does the return path work, including ephemeral ports where required?

## Related

- [[04-application-layer-in-docker-and-aws|Application Layer in Docker and AWS]]
- [[04-ports-and-multiplexing|Ports and Multiplexing]]
- [[05-layered-troubleshooting|Layered Troubleshooting]]
