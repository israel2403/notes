# Getting Started with Spring Boot 4

## Overview

Spring Boot 4 is built on Spring Framework 7 and requires **Java 17+** (Java 21 recommended).

**Key value propositions:**
- Auto-configuration — sensible defaults, override only what you need
- Embedded servers — Tomcat, Jetty, Undertow (no WARs)
- Production-ready — Actuator, metrics, health checks out of the box
- Externalized config — properties, YAML, env vars, CLI args

## Creating a project

- **Web UI:** https://start.spring.io
- **Spring CLI:** `spring init -d=web,actuator my-project`
- **IDE:** IntelliJ Ultimate → New Project → Spring Initializr
- **Manual:** Generate from start.spring.io, extract, import into IDE

## Project structure

```
my-project/
├── pom.xml (or build.gradle)
├── mvnw / mvnw.cmd / gradlew / gradlew.bat
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── DemoApplication.java        ← entry point
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   └── model/
│   │   └── resources/
│   │       ├── application.properties       ← config file
│   │       ├── static/                      ← static files
│   │       └── templates/                   ← templates (Thymeleaf, etc.)
│   └── test/
│       └── java/com/example/demo/
│           └── DemoApplicationTests.java
```

## `@SpringBootApplication` — the entry point

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

It combines three annotations:

| Annotation | Role |
|---|---|
| `@SpringBootConfiguration` | Marks the class as a config source |
| `@EnableAutoConfiguration` | Auto-configures beans based on classpath |
| `@ComponentScan` | Scans the package & sub-packages for `@Component`, `@Service`, `@Controller`, `@Repository` |

## Key annotations

| Annotation | Purpose |
|---|---|
| `@RestController` | `@Controller` + `@ResponseBody` — returns JSON |
| `@RequestMapping("path")` | Maps HTTP methods to handler methods |
| `@GetMapping`, `@PostMapping`, etc. | Shorthand for `@RequestMapping(method=GET/POST/...)` |
| `@PathVariable` | Extract path variable (`/users/{id}`) |
| `@RequestParam` | Extract query param (`?page=1`) |
| `@RequestBody` | Deserialize JSON request body |
| `@Service` | Business logic stereotype |
| `@Repository` | Data access stereotype |
| `@Autowired` | Constructor/field injection (prefer constructor!) |

## Running the app

```bash
# With Maven wrapper (no Maven installation needed)
./mvnw spring-boot:run

# With Gradle wrapper
./gradlew bootRun

# Package & run as JAR
./mvnw clean package -DskipTests
java -jar target/demo-0.0.1-SNAPSHOT.jar

# With runtime overrides
java -jar target/demo.jar \
  --server.port=9090 \
  --spring.profiles.active=prod
```

## DevTools (hot reload)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

Restarts automatically on file changes. Disable in production:
```properties
spring.devtools.restart.enabled=false
```
