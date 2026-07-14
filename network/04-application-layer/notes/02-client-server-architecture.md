# Client–Server Architecture

## Definition

**Client–server** is an architecture in which:

- A **client** initiates a request for a service.
- A **server** listens for requests and provides that service.

These terms describe roles played by software processes—not necessarily separate kinds of physical computers.

```text
Client process ── request ──> Server process
Client process <─ response ── Server process
```

A single machine can run both roles. A service can also be a server to one system while acting as a client to another.

```text
Browser → API service → Database
 client    server/client   server
```

## Web example

1. A browser acts as an HTTP client.
2. It requests a resource from a server.
3. The web server interprets the request.
4. The server returns an HTTP response.
5. The browser processes the response body.

The client initiates the exchange, but this does not mean all communication is limited to one request followed by one response. HTTP streaming, WebSockets, and server-sent events support longer-lived interaction patterns.

## Server identity

A client normally needs:

| Information | Example | Purpose |
|---|---|---|
| Scheme/protocol | `https` | Selects communication behavior |
| Hostname | `api.example.com` | Identifies the destination by name |
| Port | `443` | Identifies the server process/service |
| Resource path | `/orders/42` | Identifies a resource within the service |

```text
https://api.example.com:443/orders/42
└─scheme─┘ └────host────┘ port └──path──┘
```

Ports belong to the [[02-tcp-ip-model|transport layer]], while HTTP and URLs belong to the application layer. Layers cooperate to complete the exchange.

## Other architectures

Client–server is common but not universal. Other patterns include peer-to-peer communication, publish–subscribe messaging, event streaming, and queue-based processing. Even these often contain client and server roles at the protocol level.

## Related

- [[01-application-layer|The TCP/IP Application Layer]]
- [[03-http-request-response|HTTP Request–Response Communication]]
- [[04-application-layer-in-docker-and-aws|Application Layer in Docker and AWS]]

