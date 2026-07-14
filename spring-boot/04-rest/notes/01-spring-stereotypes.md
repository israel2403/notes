# Spring Stereotypes and Layer Flow

## What is a stereotype?

A stereotype is an annotation that marks a class as a Spring-managed component (a **bean**) and expresses its responsibility.

| Annotation | Responsibility | Typical dependency |
|---|---|---|
| `@RestController` | Receive HTTP requests and return HTTP responses | `@Service` |
| `@Service` | Execute business rules and coordinate a use case | `@Repository` |
| `@Repository` | Read and write persistent data | Database/JPA |

All three are specialized forms of `@Component`, so component scanning discovers them. Place them under the package containing `@SpringBootApplication` (or configure scanning explicitly).

## Why use them?

- Spring creates and injects the objects for us.
- The code's architecture is visible from the class declaration.
- Each layer has one clear reason to change.
- Layers can be tested independently.
- Some stereotypes add behavior: `@Repository` enables persistence-exception translation, and `@RestController` writes return values to the HTTP response body.

Use constructor injection; a single constructor does not need `@Autowired`.

```java
@Service
public class OrderService {
    private final OrderRepository orders;

    public OrderService(OrderRepository orders) {
        this.orders = orders;
    }
}
```

## Related

- [[02-repository|@Repository]]
- [[03-service|@Service]]
- [[04-rest-controller|@RestController]]
- [[05-transactional|@Transactional]]

