# Application Properties — Configuration Deep Dive

## The config file

Located at `src/main/resources/application.properties` (or `application.yml`). Spring Boot loads it automatically.

## `.properties` vs `.yml`

| Aspect | `.properties` | `.yml` |
|---|---|---|
| Format | Flat key=value | Hierarchical with indentation |
| Readability | Repetitive for nested keys | Clean for nested config |
| IDE support | Universal | YAML plugins required |
| Lists | `key[0]=a`, `key[1]=b` | `key:\n  - a\n  - b` |
| Multi-document | Separate files per profile | Single file with `---` |

Both are valid. Use whatever your team prefers.

## Property binding

Spring Boot binds properties to fields via:

1. **Direct access** — `@Value("${server.port}")`
2. **Type-safe beans** — `@ConfigurationProperties(prefix = "info.app")`

```java
@Component
@ConfigurationProperties(prefix = "info.app")
public class AppInfoProperties {
    private String name;
    private String description;
    private String version;
    // getters + setters
}
```

## Property priority (highest wins)

| Priority | Source |
|---|---|
| 1 (highest) | Command-line arguments (`--server.port=9090`) |
| 2 | JNDI attributes |
| 3 | System properties (`-Dserver.port=9090`) |
| 4 | OS environment variables (`SERVER_PORT=9090`) |
| 5 | `application-{profile}.properties` (outside JAR) |
| 6 | `application-{profile}.properties` (inside JAR) |
| 7 | `application.properties` (outside JAR) |
| 8 | `application.properties` (inside JAR) |
| 9 (lowest) | `@PropertySource` on config classes |

## Profile-specific config

```properties
# application-dev.properties
server.port=8080
logging.level.root=DEBUG

# application-prod.properties
server.port=8080
logging.level.root=WARN
```

Activate: `--spring.profiles.active=dev`, environment variable `SPRING_PROFILES_ACTIVE=dev`, or programmatically.

## Common properties

| Property | Default | Description |
|---|---|---|
| `server.port` | `8080` | HTTP port |
| `server.servlet.context-path` | `/` | Base path |
| `spring.application.name` | — | Service name |
| `spring.profiles.active` | — | Active profiles |
| `logging.level.root` | `INFO` | Root log level |
| `spring.datasource.url` | — | JDBC URL |
| `spring.jpa.hibernate.ddl-auto` | `create-drop` (embedded) | DDL mode |
