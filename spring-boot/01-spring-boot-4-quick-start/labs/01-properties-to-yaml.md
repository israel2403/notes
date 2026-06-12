# Lab 1: Convert `application.properties` → `application.yml`

**Project:** `03-actuator-demo`
**Goal:** Migrate from flat `.properties` to hierarchical `.yml` and verify the app still works.

---

## Step 1 — Review current `.properties`

`src/main/resources/application.properties`:

```properties
server.port=8081
spring.application.name=coolapp
management.endpoints.web.exposure.include=health,info
management.info.env.enabled=true

info.app.name=My Super Cool App
info.app.description=A crazy fun app, yoohoo!
info.app.version=1.0.0
```

---

## Step 2 — Convert to YAML

Create `src/main/resources/application.yml` with the **exact same** logic:

```yaml
server:
  port: 8081

spring:
  application:
    name: coolapp

management:
  endpoints:
    web:
      exposure:
        include: health,info
  info:
    env:
      enabled: true

info:
  app:
    name: My Super Cool App
    description: A crazy fun app, yoohoo!
    version: 1.0.0
```

**Conversion rules applied:**

| `.properties` | `.yml` |
|---|---|
| `server.port=8081` | `server:\n  port: 8081` |
| `spring.application.name=coolapp` | `spring:\n  application:\n    name: coolapp` |
| `management.endpoints.web.exposure.include=health,info` | `management:\n  endpoints:\n    web:\n      exposure:\n        include: health,info` |
| `info.app.name=My Super Cool App` | `info:\n  app:\n    name: My Super Cool App` |

**Common pitfalls:**
- YAML is **indentation-sensitive** — use 2 spaces per level (no tabs)
- Colon must be followed by a space: `name: coolapp` ✅ vs `name:coolapp` ❌
- Strings with special chars should be quoted: `"a crazy fun app, yoohoo!"`
- Lists use `- ` prefix (not used here, but good to know)

---

## Step 3 — Remove or rename the old `.properties`

Spring Boot loads both `application.properties` and `application.yml`. If both exist, **`.properties` wins** over `.yml` for overlapping keys, and non-overlapping keys from both files are merged.

To avoid confusion:

```bash
# Rename as backup (recommended during learning)
mv src/main/resources/application.properties src/main/resources/application.properties.bak

# Or delete once confirmed
rm src/main/resources/application.properties
```

---

## Step 4 — Build & run

```bash
./mvnw clean package -DskipTests
java -jar target/03-actuator-demo-0.0.1-SNAPSHOT.jar
```

Watch the startup log — it should show `Tomcat started on port 8081`.

---

## Step 5 — Verify the Actuator endpoints

```bash
# Health
curl http://localhost:8081/actuator/health

# Info (with your converted YAML)
curl http://localhost:8081/actuator/info
```

**Expected `/actuator/info` response:**

```json
{
  "app": {
    "name": "My Super Cool App",
    "description": "A crazy fun app, yoohoo!",
    "version": "1.0.0"
  }
}
```

If the response is identical to before, your conversion was correct.

---

## Step 6 — Verify `management.info.env.enabled`

Because you kept `management.info.env.enabled: true`, the `/actuator/info` response should also include environment info (Java version, OS):

```json
{
  "app": { ... },
  "build": { ... },
  "env": {
    "java": { "version": "21.0.1", "vendor": "..." },
    "os": { "name": "Linux", "version": "..." }
  }
}
```

If `env` is missing, check:
- `management.info.env.enabled: true` is present in your YAML (indentation!)
- `spring-boot-starter-actuator` is on the classpath

---

## Step 7 — Test with runtime overrides (YAML still works)

```bash
java -jar target/03-actuator-demo-0.0.1-SNAPSHOT.jar --server.port=9090
curl http://localhost:9090/actuator/health
```

Overrides via CLI args always win — YAML doesn't block that.

---

## Bonus: Profile-specific YAML

Create `application-dev.yml`:

```yaml
server:
  port: 8082

info:
  app:
    description: Development environment
    environment: dev
```

Run with:

```bash
java -jar target/03-actuator-demo-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
```

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| App starts on 8080 instead of 8081 | YAML indentation broken — `server.port` not parsed |
| `/actuator/info` returns `{}` | `info.*` keys misindented or `management.info.env.enabled` misindented |
| YAML parse error on startup | Tabs used instead of spaces, or colon without trailing space |
| App ignores YAML entirely | Still have `application.properties` with same keys (`.properties` wins) |
