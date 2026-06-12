# Section 1: Spring Boot 4 Quick Start

Get a Spring Boot app running from scratch, understand its structure, and configure it with both `.properties` and `.yml`.

## Learning objectives

- Scaffold a Spring Boot 4 project
- Understand the project layout and key annotations
- Run the app with Maven/Gradle and as a packaged JAR
- Configure the app with `application.properties` and `application.yml`
- Expose production-ready endpoints via Actuator
- Enrich Actuator `/info` with real-world metadata

## Contents

### Notes (concepts + reference)

| # | Topic | File |
|---|-------|------|
| 1 | Getting started — project setup, structure, annotations, running | [notes/01-getting-started.md](./notes/01-getting-started.md) |
| 2 | Actuator — endpoints, health checks, metrics | [notes/02-actuator.md](./notes/02-actuator.md) |
| 3 | Application properties — config deep dive, priority, profiles | [notes/03-application-properties.md](./notes/03-application-properties.md) |
| 4 | `info.app.*` properties — real-world metadata patterns | [notes/04-info-app-properties.md](./notes/04-info-app-properties.md) |

### Labs (hands-on exercises)

| # | Exercise | File |
|---|----------|------|
| 1 | Convert `.properties` → `.yml` & enrich Actuator `/info` | [labs/01-properties-to-yaml.md](./labs/01-properties-to-yaml.md) |
| 2 | Populate `info.*` with production-grade metadata | [labs/02-info-app-in-production.md](./labs/02-info-app-in-production.md) |
