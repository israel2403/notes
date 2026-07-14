# HTTP Request–Response Communication

## HTTP's role

**HTTP** defines how a client and server exchange requests and responses. It specifies message semantics, methods, status codes, fields, and content representation metadata.

HTTP is an application-layer protocol. It normally uses TCP as its transport for HTTP/1.1 and HTTP/2; HTTP/3 uses QUIC over UDP.

## Simplified exchange

```text
Client                                        Server
  │── GET /products/42 HTTP/1.1 ──────────────>│
  │   Host: api.example.com                    │
  │                                            │
  │<─ HTTP/1.1 200 OK ─────────────────────────│
  │   Content-Type: application/json           │
  │                                            │
  │   {"id": 42, "name": "Keyboard"}          │
```

## Request structure

```http
GET /products/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

| Part | Meaning |
|---|---|
| Method | Requested action, such as `GET` or `POST` |
| Target | Resource path and optional query string |
| Headers | Metadata and request controls |
| Body | Optional representation or submitted data |

## Response structure

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 30

{"id":42,"name":"Keyboard"}
```

| Part | Meaning |
|---|---|
| Status code | Numeric outcome of the request |
| Reason phrase | Human-readable description in HTTP/1.x |
| Headers | Response metadata |
| Body | Optional returned representation or error details |

## Common methods

| Method | Typical intent |
|---|---|
| `GET` | Retrieve a resource |
| `POST` | Submit data or create/process a resource |
| `PUT` | Replace a resource at a known URI |
| `PATCH` | Partially modify a resource |
| `DELETE` | Remove a resource |

## Common status codes

| Range | Category | Examples |
|---:|---|---|
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Redirection | `301 Moved Permanently`, `304 Not Modified` |
| `4xx` | Client-side/request problem | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| `5xx` | Server-side failure | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

`404 Not Found` has a shared meaning because both client and server implement HTTP. The browser may render a friendly page, while an API client may handle the same status programmatically.

## Important correction

The HTTP method is written as `GET`, not inside a generic “packet header.” At the application layer it is part of the HTTP request start line. Lower layers later encapsulate that HTTP message with their own headers.

This distinction becomes clearer when studying encapsulation.

## Related

- [[01-application-layer|The TCP/IP Application Layer]]
- [[02-client-server-architecture|Client–Server Architecture]]
- [[05-layered-troubleshooting|Layered Troubleshooting]]

