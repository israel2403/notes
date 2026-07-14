# Application-Layer Thinking in Docker and AWS

Docker and AWS infrastructure can deliver traffic successfully while an application-layer request still fails. A senior engineer separates **reachability** from **correct application behavior**.

## Docker example

```text
curl → host port 8080 → container port 8080 → Spring Boot → HTTP response
```

Possible outcomes:

| Result | Likely interpretation |
|---|---|
| Connection refused | Nothing is listening or the port mapping is wrong |
| Timeout | Traffic may be dropped or routed incorrectly |
| `404 Not Found` | Network and HTTP exchange worked; route/resource is absent |
| `500 Internal Server Error` | Request reached the application; application processing failed |
| Invalid JSON | HTTP succeeded, but representation or contract is wrong |

Receiving an HTTP error proves that several lower-layer operations already succeeded.

## Service discovery in Docker Compose

Containers on the same Compose network normally reach one another using the **service name** and the container's listening port:

```text
http://orders-api:8080/orders
```

From another container, `localhost` refers to that container itself—not to the host and not to another service.

## AWS request path

```text
Client
  → Route 53 DNS
  → Application Load Balancer
  → listener rule based on host/path
  → target service
  → HTTP response
```

An **Application Load Balancer (ALB)** understands application-layer HTTP information such as hostnames, paths, methods, and headers. A **Network Load Balancer (NLB)** primarily operates with transport-layer connections and addresses.

## Health checks

A target may be reachable at L3/L4 but considered unhealthy at L7 because:

- The health-check path returns the wrong status.
- The application expects a different `Host` header.
- Startup is incomplete.
- A required dependency is unavailable.
- HTTP redirects or authentication conflict with the configured check.

## Debugging sequence

1. Confirm DNS resolves to the expected endpoint.
2. Confirm a transport connection can reach the port.
3. Inspect the exact HTTP method, hostname, path, headers, and body.
4. Inspect the HTTP status, headers, and response body.
5. Correlate the request with proxy, load-balancer, and application logs.
6. Trace downstream calls made by the server acting as another client.

## Related

- [[04-networking-for-docker-and-aws|Why Networking Matters for Docker and AWS]]
- [[05-layered-troubleshooting|Layered Troubleshooting]]
- [[03-http-request-response|HTTP Request–Response Communication]]
