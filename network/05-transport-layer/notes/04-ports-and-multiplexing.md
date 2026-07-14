# Ports and Multiplexing

## Why ports exist

An IP address identifies a network interface on a host. A **port number** helps identify the application endpoint that should receive TCP or UDP traffic.

```text
IP address → Which host/interface?
Port       → Which transport endpoint/service?
```

Port numbers are 16-bit unsigned values, ranging from `0` to `65535`. TCP and UDP have separate port-number spaces, so TCP port 53 and UDP port 53 are distinct endpoints.

## Multiplexing and demultiplexing

**Multiplexing** allows many applications and connections to send data through the same network interface. **Demultiplexing** delivers received data to the correct socket.

```text
Browser ── source port 51001 ─┐
SSH     ── source port 51002 ─┼── one host IP ── network
App     ── source port 51003 ─┘
```

The operating system uses protocol and addressing information to distinguish traffic. A TCP connection is commonly identified by:

```text
protocol + source IP + source port + destination IP + destination port
```

This is often called a **five-tuple**.

## Server and client ports

- A server usually listens on a known or configured port.
- A client usually receives an ephemeral source port from the operating system.
- Many clients can connect to the same server port because their connection tuples differ.

## Common defaults

| Service | Transport | Default port |
|---|---|---:|
| SSH | TCP | 22 |
| DNS | UDP and TCP | 53 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| HTTP/3 | UDP | 443 |
| PostgreSQL | TCP | 5432 |

A default port is a convention, not a requirement. Services can listen on other ports.

## Port versus application

A port does not inherently prove which application protocol is running. Port 8080 often carries HTTP, but the actual protocol depends on the listening process and configuration.

## Related

- [[02-client-server-architecture|Client–Server Architecture]]
- [[01-transport-layer-overview|Transport Layer Overview]]
- [[06-transport-layer-in-docker-and-aws|Transport Layer in Docker and AWS]]

