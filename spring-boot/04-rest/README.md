# REST Layering and Spring Stereotypes

Spring stereotypes tell Spring **which classes it should manage** and communicate each class's architectural responsibility.

## Notes

1. [[01-spring-stereotypes|Spring stereotypes and layer flow]]
2. [[02-repository|@Repository — persistence]]
3. [[03-service|@Service — business logic]]
4. [[04-rest-controller|@RestController — HTTP API]]
5. [[05-transactional|@Transactional — transaction boundaries]]

## Typical flow

```text
HTTP request
    ↓
@RestController  — HTTP concerns
    ↓
@Service         — use case + transaction boundary
    ↓
@Repository      — database access
    ↓
Database
```

The main rule is: **controllers translate HTTP, services execute use cases, and repositories access data.**

