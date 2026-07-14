# Network-Layer Thinking in Docker and AWS

Containers and cloud resources communicate through logical IP networks, routing tables, gateways, and policy enforcement.

## Docker bridge networking

```text
Container A          Linux host / bridge          Container B
172.18.0.2 ───────── docker bridge ───────────── 172.18.0.3
                          │
                    host routing/NAT
                          │
                       Internet
```

Docker typically:

- Assigns an IP address to each container interface.
- Connects containers to a virtual subnet through a bridge.
- Installs host routes and forwarding rules.
- Uses NAT for common outbound and published-port scenarios.

Container IPs are often ephemeral. Applications should normally use Docker DNS/service names instead of hard-coding them.

## AWS VPC routing

```text
VPC: 10.0.0.0/16
├── Public subnet:  10.0.1.0/24 → route to Internet Gateway
└── Private subnet: 10.0.2.0/24 → optional route to NAT Gateway for egress
```

An AWS route table maps destination prefixes to targets such as:

- `local` VPC routing
- Internet Gateway
- NAT Gateway
- Transit Gateway
- VPC peering connection
- VPN or other gateway/attachment

A subnet is called “public” when its routing and resource configuration provide the required path to an Internet Gateway; the name alone gives it no special behavior. An instance also needs appropriate addressing and security policy.

## Route tables are not firewalls

| Mechanism | Primary question |
|---|---|
| Route table | Where should traffic go? |
| Security Group | Is traffic allowed for this stateful resource interface? |
| Network ACL | Is traffic allowed at the subnet boundary in each direction? |

A valid route does not imply permission, and an allow rule does not create a route.

## Overlapping CIDRs

Two isolated networks can both use `10.0.0.0/16`. Problems arise when connecting them because a router cannot unambiguously determine which identical prefix is intended. CIDR planning matters before building VPC peering, VPN, or Transit Gateway architectures.

## Debugging questions

1. What source and destination IPs are actually used?
2. Are they in the same prefix or is a gateway required?
3. Which route is selected by longest-prefix match?
4. Does every hop have a route toward the destination?
5. Is there a valid return route?
6. Is NAT changing the addresses or ports?
7. Do Security Groups, NACLs, or host firewalls permit the flow?

## Related

- [[04-networking-for-docker-and-aws|Why Networking Matters for Docker and AWS]]
- [[06-transport-layer-in-docker-and-aws|Transport Layer in Docker and AWS]]
- [[03-routing-and-forwarding|Routing and Forwarding]]
