# The TCP/IP Application Layer

## Responsibility

The TCP/IP **application layer** contains protocols that provide network services to application processes.

It defines how applications exchange information, not how the complete application is implemented or presented to a user.

```text
Application: Google Chrome, Firefox, curl
Protocol:    HTTP

Application: Outlook, Thunderbird, Apple Mail
Protocols:   SMTP, IMAP, POP3
```

Different programs can communicate because they implement the same protocol.

## Application versus application-layer protocol

| Application | Application-layer protocol |
|---|---|
| Executable software | Agreed communication rules |
| Has a user interface and business behavior | Defines message syntax and semantics |
| May support several protocols | Can be implemented by many applications |
| Examples: Firefox, Nginx, `curl` | Examples: HTTP, DNS, SMTP |

A browser is not part of the TCP/IP model. It is software that implements protocols such as HTTP, DNS, and TLS using operating-system networking services.

## Common protocols

| Protocol | Service |
|---|---|
| HTTP | Web requests and responses |
| DNS | Name resolution |
| SMTP | Sending email between mail systems |
| IMAP | Synchronizing and managing server-hosted mail |
| POP3 | Downloading mail from a server |
| FTP | Traditional file transfer |
| SSH | Secure remote login and command execution |
| DHCP | Automatic host network configuration |

## Standardization and interoperability

Protocols allow independently developed clients and servers to communicate. A valid HTTP client can communicate with Apache, Nginx, a Spring Boot service, or an AWS load balancer because they share HTTP semantics.

> [!important]
> Browser rendering differences usually involve HTML, CSS, JavaScript, browser APIs, or implementation bugs—not HTTP itself. HTTP transports representations; web-platform standards define how much of their content behaves and renders.

## Relationship to OSI

TCP/IP's Application layer broadly combines the responsibilities represented by OSI Layers 5–7:

```text
OSI 7 Application  ┐
OSI 6 Presentation ├── TCP/IP Application
OSI 5 Session      ┘
```

In real systems, boundaries are not always exact. TLS, for example, provides presentation/security functions but is commonly discussed as part of the application protocol stack.

## Related

- [[02-client-server-architecture|Client–Server Architecture]]
- [[03-http-request-response|HTTP Request–Response Communication]]
- [[02-tcp-ip-model|The TCP/IP Model]]

