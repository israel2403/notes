# Lab 2: Populate `info.*` with Production-Grade Metadata

**Project:** `03-actuator-demo`
**Goal:** Enrich the `/actuator/info` endpoint with realistic metadata that ops teams rely on in production.

---

## Prerequisites

- [Lab 1](./01-properties-to-yaml.md) completed (app running on port 8081 with `application.yml`)
- `curl` or HTTPie (`http`) installed

---

## Step 1 — Understand what we have

Current `application.yml`:

```yaml
info:
  app:
    name: My Super Cool App
    description: A crazy fun app, yoohoo!
    version: 1.0.0
```

Hit the endpoint:

```bash
curl http://localhost:8081/actuator/info | python -m json.tool
```

This is fine for development. In production you need more.

---

## Step 2 — Add operational metadata

Edit `application.yml` and expand the `info:` block:

```yaml
info:
  app:
    name: My Super Cool App
    description: A crazy fun app, yoohoo!
    version: 1.0.0
    environment: development
    region: eu-west-1
    build-number: 3849
    commit-sha: a1b2c3d4e5f6
    deployment-date: 2026-06-09T10:00:00Z
    maintainer: dev-team@company.com
    sla: 99.95
```

Restart the app and verify:

```bash
curl http://localhost:8081/actuator/info | python -m json.tool
```

---

## Step 3 — Add on-call & runbook links (critical services)

Extend `info` with contact and escalation details:

```yaml
info:
  app:
    name: My Super Cool App
    description: A crazy fun app, yoohoo!
    version: 1.0.0
    environment: development
    region: eu-west-1
    build-number: 3849
    commit-sha: a1b2c3d4e5f6
    deployment-date: 2026-06-09T10:00:00Z
    maintainer: dev-team@company.com
    sla: 99.95
    severity: critical
    on-call: +1-555-0123
    runbook: https://runbooks.internal/coolapp-outage
    dashboard: https://grafana.internal/d/coolapp
    slack-channel: "#alerts-coolapp"
```

**Why this matters:** When something breaks at 3 AM, the on-call engineer hits `/actuator/info` and immediately knows who to call and where the runbook is.

---

## Step 4 — Add dependency tracking

```yaml
info:
  app:
    name: My Super Cool App
    description: A crazy fun app, yoohoo!
    version: 1.0.0
    # ... previous fields ...
  dependencies:
    redis: 7.2
    postgres: 15
    kafka: 3.6
  upstream:
    api: inventory-service:8080
    api-fallback: inventory-fallback:8081
```

Verify:

```bash
curl -s http://localhost:8081/actuator/info | python -m json.tool
```

Expected:

```json
{
  "app": { "...": "..." },
  "dependencies": {
    "redis": "7.2",
    "postgres": "15",
    "kafka": "3.6"
  },
  "upstream": {
    "api": "inventory-service:8080",
    "api-fallback": "inventory-fallback:8081"
  }
}
```

---

## Step 5 — Add compliance metadata (audited services)

```yaml
info:
  app:
    name: My Super Cool App
    description: A crazy fun app, yoohoo!
    version: 1.0.0
    # ... previous fields ...
  compliance:
    soc2: compliant
    pci-dss: not-applicable
    gdpr: data-processor
    audit-level: verbose
    data-retention-days: 365
    last-pentest: 2026-05-01
```

---

## Step 6 — Verify everything together

```bash
# Full info response
curl -s http://localhost:8081/actuator/info | python -m json.tool

# Health still works
curl -s http://localhost:8081/actuator/health | python -m json.tool
```

Your `/actuator/info` should now look something like:

```json
{
  "app": {
    "name": "My Super Cool App",
    "description": "A crazy fun app, yoohoo!",
    "version": "1.0.0",
    "environment": "development",
    "region": "eu-west-1",
    "build-number": "3849",
    "commit-sha": "a1b2c3d4e5f6",
    "deployment-date": "2026-06-09T10:00:00Z",
    "maintainer": "dev-team@company.com",
    "sla": "99.95",
    "severity": "critical",
    "on-call": "+1-555-0123",
    "runbook": "https://runbooks.internal/coolapp-outage",
    "dashboard": "https://grafana.internal/d/coolapp",
    "slack-channel": "#alerts-coolapp"
  },
  "dependencies": {
    "redis": "7.2",
    "postgres": "15",
    "kafka": "3.6"
  },
  "upstream": {
    "api": "inventory-service:8080",
    "api-fallback": "inventory-fallback:8081"
  },
  "compliance": {
    "soc2": "compliant",
    "pci-dss": "not-applicable",
    "gdpr": "data-processor",
    "audit-level": "verbose",
    "data-retention-days": "365",
    "last-pentest": "2026-05-01"
  },
  "env": { "...": "..." }
}
```

---

## Step 7 — Production tip: profile-specific metadata

Don't put production metadata in the default `application.yml`. Use profiles:

**`application-dev.yml`:**

```yaml
info:
  app:
    environment: development
    maintainer: dev-team@company.com
    severity: low
```

**`application-prod.yml`:**

```yaml
info:
  app:
    environment: production
    region: us-east-1
    maintainer: on-call@company.com
    severity: critical
    on-call: +1-555-0123
    runbook: https://runbooks.internal/coolapp
    compliance:
      soc2: compliant
```

Run with `--spring.profiles.active=prod` to get production metadata.

---

## Step 8 — Challenge: inject via build tools

Try moving values like `version`, `build-number`, and `commit-sha` to build-time injection:

1. In `pom.xml`, add the `maven-resources-plugin` with `@` delimiters
2. Change YAML to use `@project.version@`, `@build.timestamp@`
3. Rebuild: `./mvnw clean package -DskipTests`
4. Verify the compiled JAR has the real values

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| New keys not showing in `/actuator/info` | YAML indentation wrong — all `info.*` keys must be under `info:` |
| `/actuator/info` returns `{}` or missing data | Check `management.endpoints.web.exposure.include=info` in YAML |
| Server won't start | YAML syntax error — check for tabs vs spaces |
