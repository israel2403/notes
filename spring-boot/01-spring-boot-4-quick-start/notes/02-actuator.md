# Actuator — Production-Ready Features

## Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

## Exposing endpoints

```properties
management.endpoints.web.exposure.include=health,info,metrics,env
```

By default only `health` is exposed over HTTP. Always explicitly declare what you expose.

## Endpoint reference

| Endpoint | Path | Use |
|---|---|---|
| `health` | `/actuator/health` | App + dependency health (DB, Redis, Kafka, disk...) |
| `info` | `/actuator/info` | Custom app metadata (version, team, runbook...) |
| `metrics` | `/actuator/metrics` | JVM, CPU, memory, HTTP counters |
| `env` | `/actuator/env` | Environment properties (sanitised) |
| `beans` | `/actuator/beans` | All Spring beans |
| `configprops` | `/actuator/configprops` | All `@ConfigurationProperties` |
| `mappings` | `/actuator/mappings` | All request mappings |
| `loggers` | `/actuator/loggers` | View/change log levels at runtime |
| `threaddump` | `/actuator/threaddump` | Thread dump |
| `heapdump` | `/actuator/heapdump` | Heap dump (large, enable carefully) |

## Health details

```properties
management.endpoint.health.show-details=always
management.endpoint.health.show-components=always   # Spring Boot 3+
```

Auto-configured health indicators run for: DataSource, Mongo, Redis, Elasticsearch, Cassandra, Kafka, RabbitMQ, LDAP, Neo4j, disk space, ping.

## Actuator in production

- Protect behind a reverse proxy (Nginx, Spring Security)
- Never expose `env`, `configprops`, `heapdump` to the internet
- Use ` management.endpoints.web.base-path=/internal` for isolation
- Combine with Micrometer + Prometheus for metrics
