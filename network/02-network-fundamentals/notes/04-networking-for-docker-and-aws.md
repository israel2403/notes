# Why Networking Matters for Docker and AWS

Docker and AWS do not replace networking fundamentals; they create **software-defined versions** of familiar network components.

## Concept mapping

| Fundamental concept | Docker example | AWS example |
|---|---|---|
| Host/end device | Container | EC2 instance, ECS task, Lambda ENI |
| Network | Bridge or overlay network | VPC |
| Network interface | Container `eth0`, host `veth` | Elastic Network Interface (ENI) |
| IP network segment | Docker subnet | VPC subnet |
| Router/gateway | Bridge and host routing | VPC router, Internet Gateway, NAT Gateway |
| Firewall policy | Host firewall/published ports | Security Group, Network ACL |
| Name resolution | Docker embedded DNS | Route 53, VPC DNS |
| Load balancing | Reverse proxy or ingress | ALB, NLB |

## Docker example

```text
Browser → host port 8080 → published-port/NAT rule
        → container IP:8080 → application process
```

Questions to ask:

- Is the container running?
- Is the application listening on `0.0.0.0`, not only `127.0.0.1`?
- Is the container port published to the host?
- Are both containers attached to the correct network?
- Is the client using the correct DNS name and port?

`EXPOSE` documents a container port; by itself it does not publish that port to the host.

## AWS example

```text
Internet → Internet Gateway → public subnet route
         → load balancer security group → ALB
         → application security group → EC2/ECS target
```

Questions to ask:

- Does DNS resolve to the intended endpoint?
- Does the subnet route table contain the required route?
- Do Security Groups permit the flow?
- Do Network ACLs permit both directions?
- Is the service listening on the target port?
- Does the target pass its health check?

## A repeatable troubleshooting order

1. **Application:** Is the process running and listening on the expected port/interface?
2. **Name resolution:** Does the name resolve to the expected address?
3. **Addressing:** Are source and destination IP addresses correct?
4. **Routing:** Is there a valid forward and return path?
5. **Security:** Do firewall rules, Security Groups, and ACLs allow the traffic?
6. **Transport:** Is the TCP/UDP port correct? Can TCP establish a connection?
7. **Application protocol:** Is HTTP/TLS/DNS behaving correctly?

This layered approach is more reliable than changing random settings.

## Learning path toward senior-level understanding

```text
Network components
  → OSI and TCP/IP models
  → encapsulation
  → Ethernet and switching
  → IP addressing and subnetting
  → routing
  → TCP, UDP, ports, and sockets
  → DNS, HTTP, and TLS
  → NAT and firewalls
  → Docker networking
  → AWS VPC design
```

## Related

- [[01-what-is-a-network|What Is a Network?]]
- [[02-network-components|The Five Components of a Network]]
- [[03-protocols-and-standards|Protocols and Standards]]
