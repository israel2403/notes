# `@Repository` — Persistence Layer

## Meaning

`@Repository` marks a class whose responsibility is **accessing persistent data**. It is the DAO/persistence layer, not the place for business workflows.

Spring can translate supported persistence exceptions into its consistent `DataAccessException` hierarchy.

```java
@Repository
public class JdbcOrderRepository {
    private final JdbcTemplate jdbc;

    public JdbcOrderRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public Optional<Order> findById(long id) {
        // Query and map database data
        return Optional.empty();
    }
}
```

With Spring Data JPA, an interface extending `JpaRepository` is discovered automatically; writing `@Repository` on that interface is usually unnecessary.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {}
```

## Put here

- Queries and persistence operations
- Entity/database mapping concerns
- Data-access-specific code

## Do not put here

- HTTP status codes or request objects
- A complete business use case
- Coordination across multiple repositories

The repository participates in a transaction started by [[03-service|the service]]. See [[05-transactional|why the transaction boundary normally belongs to the service]].

