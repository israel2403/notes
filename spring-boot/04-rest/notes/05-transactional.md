# `@Transactional` — Transaction Boundaries

## What it does

`@Transactional` tells Spring to execute a method inside a database transaction:

1. Start or join a transaction before the method.
2. Execute all participating repository operations.
3. **Commit** if the method succeeds.
4. **Roll back** if it fails with `RuntimeException` or `Error` by default.

For a checked exception, request rollback explicitly when appropriate:

```java
@Transactional(rollbackFor = PaymentException.class)
public void checkout(...) throws PaymentException { ... }
```

For query-only use cases, `readOnly = true` communicates intent and may enable optimizations:

```java
@Transactional(readOnly = true)
public Order getOrder(long id) { ... }
```

## Why it normally belongs in `@Service`

The transaction should surround the **whole business use case**, which may call several repositories.

```java
@Transactional
public void transfer(long fromId, long toId, BigDecimal amount) {
    accounts.debit(fromId, amount);   // repository call 1
    accounts.credit(toId, amount);    // repository call 2
}
```

If `credit` fails, `debit` must also roll back. A service-level boundary makes both operations atomic.

## Why not normally in the DAO/repository layer?

A repository only knows about one data-access operation. If each DAO method owns a separate transaction, a service workflow can partially commit before a later step fails. The DAO also cannot decide the correct boundary because that is a business decision.

This is **not an absolute ban**: Spring Data repository methods already have transaction behavior, and a custom repository may need transaction-specific settings. Those methods participate in the outer service transaction when one exists. The important rule is that the service defines the transaction for a multi-step use case.

## Important proxy behavior

Spring usually applies transactions through a proxy:

- Call the method through the Spring-managed bean.
- Prefer `public` transactional methods.
- A method calling another `@Transactional` method on the same object (**self-invocation**) bypasses the proxy, so the inner annotation is not newly applied.
- Do not catch and hide an exception when a rollback is required; rethrow it or explicitly mark the transaction rollback-only.
- Keep transactions short; avoid slow remote API calls while holding database locks.

## Related

- [[03-service|@Service — owner of the use-case boundary]]
- [[02-repository|@Repository — participates in the transaction]]
- [[04-rest-controller|@RestController — stays outside the transaction boundary]]
