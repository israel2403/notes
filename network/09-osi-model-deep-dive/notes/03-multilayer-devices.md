# Multilayer Devices and Home Routers

## A device is rarely only one layer

Layer labels classify a device's relevant forwarding, inspection, or service function. They do not imply that the device contains only that layer.

For example, a router needs:

- L1 to send/receive signals
- L2 to communicate on each local link
- L3 to inspect IP destinations and route packets

Its defining function is L3 routing, so it is called a Layer 3 device.

## Home-router appliance

The device commonly called a “home router” is usually several systems in one enclosure:

```text
Internet/WAN
     │
[ modem/ONT function, sometimes external ]
     │
[ IP router + NAT + stateful firewall ]
     │
[ Ethernet switch ] ── wired devices
     │
[ wireless access point ] ── Wi-Fi devices
     │
[ DHCP server + DNS forwarding + web administration ]
```

## Functions by layer

| Function | Relevant layer(s) |
|---|---|
| Electrical/optical/radio transmission | L1 |
| Ethernet/Wi-Fi framing and bridging | L2 |
| IP routing and NAT address translation | Primarily L3, with NAT often also changing L4 ports |
| Stateful port filtering | L3/L4 |
| DHCP, DNS forwarding, administration UI | L7/application |

The WAN modem or optical network terminal may be a separate device, depending on the access technology and provider.

## Firewall example

“Firewall” describes a security function, not one fixed OSI layer:

- Packet-filter firewall: IPs, protocols, and ports (L3/L4)
- Stateful firewall: connection/flow state (primarily L3/L4)
- Next-generation firewall: may identify users and applications (through L7)
- Web Application Firewall: HTTP-specific policy (L7)

## Load-balancer example

- **L4 load balancer:** distributes TCP/UDP flows using addresses and ports.
- **L7 load balancer:** understands an application protocol such as HTTP and can route using hostnames, paths, or headers.

An L7 load balancer must still use lower-layer communication, but its defining decision uses L7 information.

## Senior-engineer habit

Instead of asking only “What layer is this device?”, ask:

1. Which headers or signals can it observe?
2. At which layer does it make forwarding or policy decisions?
3. Does it terminate a connection or forward it transparently?
4. Which headers or addresses can it modify?
5. Which endpoint state does it maintain?

## Related

- [[02-osi-protocol-and-device-map|OSI Protocol and Device Map]]
- [[04-router-processing|What Happens at a Router]]
- [[04-application-layer-in-docker-and-aws|Application Layer in Docker and AWS]]

