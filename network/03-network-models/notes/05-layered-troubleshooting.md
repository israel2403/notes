# Layered Troubleshooting for Docker and AWS

The value of a network model becomes concrete when a service is unreachable. Work from evidence and isolate the failing layer.

## Layer-by-layer questions

| Layer | Question | Docker example | AWS example |
|---|---|---|---|
| L1 Physical | Is there a working medium or interface? | Host interface state | Usually abstracted by AWS |
| L2 Data Link | Can local neighbors exchange frames? | Bridge, `veth`, container attachment | ENI and local VPC infrastructure |
| L3 Network | Is addressing and routing correct? | Container subnet and host routes | VPC CIDR, subnets, route tables, IGW/NAT |
| L4 Transport | Can the required port establish communication? | Port publishing, host firewall | Security Groups, NACLs, target port |
| L5–L7 | Is the application protocol working? | DNS name, HTTP response, TLS | Route 53, ALB rules, health checks, TLS |

Cloud platforms hide much of L1 and L2, but those layers still exist. The customer usually controls logical configuration from L3 upward.

## Example: container API is unreachable

```text
Symptom: curl http://localhost:8080 fails
```

1. **Application:** Is the process running inside the container?
2. **Application binding:** Is it listening on `0.0.0.0:8080`, not only `127.0.0.1:8080`?
3. **L4:** Was container port `8080` published to the expected host port?
4. **L3/L2:** Is the container attached to the intended Docker network?
5. **Policy:** Is a host firewall rejecting the connection?

## Example: AWS application times out

1. **L7:** Does DNS resolve to the correct load balancer?
2. **L7:** Are listener rules and target health checks correct?
3. **L4:** Does the load balancer Security Group allow the client port?
4. **L4:** Does the target Security Group allow traffic from the load balancer?
5. **L3:** Do subnet route tables provide the required forward and return paths?
6. **L3/L4:** Do Network ACLs allow the traffic in both directions?

## Timeout versus refusal

- **Connection refused:** the destination was reached, but nothing is listening on that port or a device actively rejected it.
- **Timeout:** traffic or its response may be silently dropped, misrouted, or unable to reach the destination.
- **HTTP error response:** transport succeeded; investigate the application layer and upstream dependencies.

These are clues, not absolute proof. Packet captures, logs, route inspection, and connection tests provide stronger evidence.

## Related

- [[04-networking-for-docker-and-aws|Why Networking Matters for Docker and AWS]]
- [[02-tcp-ip-model|The TCP/IP Model]]
- [[03-osi-model|The OSI Model]]
