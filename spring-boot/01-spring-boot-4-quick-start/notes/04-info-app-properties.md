# `info.app.*` Properties — Real-World Patterns

The `info.app.*` properties populate the `/actuator/info` endpoint. They are **free-form key-value pairs** — you decide what metadata your ops team needs.

## How it works

```properties
info.app.name=my-service
info.app.version=1.0.0
```

Returns:

```json
{
  "app": {
    "name": "my-service",
    "version": "1.0.0"
  }
}
```

## Real-world patterns

### 1. Multi-environment metadata

```properties
info.app.name=payment-service
info.app.description=Payment processing microservice
info.app.version=2.5.1
info.app.environment=production
info.app.region=us-east-1
info.app.build-number=3849
info.app.commit-sha=a1b2c3d
info.app.deployment-date=2026-06-09T10:00:00Z
info.app.maintainer=team-payments@company.com
info.app.sla=99.95
```

### 2. On-call & runbook info

```properties
info.app.name=user-auth-service
info.app.on-call=+1-555-0123
info.app.runbook=https://runbooks.internal/auth-outage
info.app.dashboard=https://grafana.internal/d/auth-service
info.app.severity=critical
info.app.owner=security-team
info.app.slack-channel=#alerts-auth
```

### 3. Dependency & upstream tracking

```properties
info.app.name=order-processor
info.app.dependencies.redis=7.2
info.app.dependencies.postgres=15
info.app.dependencies.kafka=3.6
info.app.upstream-api=inventory-service:8080
info.app.upstream-api-fallback=inventory-fallback:8081
```

### 4. Feature flags

```properties
info.app.name=checkout-service
info.app.version=2.0.0-rc.3
info.app.feature.new-checkout-flow=enabled
info.app.feature.dark-mode=enabled
info.app.feature.one-click-buy=disabled
```

### 5. Compliance & audit

```properties
info.app.name=ledger-service
info.app.compliance.soc2=compliant
info.app.compliance.pci-dss=compliant
info.app.compliance.gdpr=data-processor
info.app.audit-level=verbose
info.app.data-retention-days=365
info.app.last-pentest=2026-05-01
```

## Build-time injection (Maven)

```properties
info.app.name=@project.name@
info.app.version=@project.version@
info.app.build-time=@build.timestamp@
```

pom.xml:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <configuration>
        <delimiters><delimiter>@</delimiter></delimiters>
        <useDefaultDelimiters>false</useDefaultDelimiters>
    </configuration>
</plugin>
```

## Gradle

```groovy
springBoot {
    buildInfo()
}
```

This generates `META-INF/build-info.properties` → auto-exposed at `info.build.*`.

## Pro tips

| Rule | Why |
|---|---|
| Keep it human-readable | Ops dashboards consume this |
| Inject at build time | Always accurate, never stale |
| Avoid secrets | Actuator can sanitise, but don't rely on it |
| Use any `info.*` prefix | Not limited to `info.app.*` |
| Combine with Git plugin | `git-commit-id-plugin` exposes `info.git.*` |
