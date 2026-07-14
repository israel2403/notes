# `@Service` — Business Layer

## Meaning

`@Service` marks a class that implements **business use cases**. It coordinates repositories, validates business rules, and defines an operation that should succeed or fail as one unit.

```java
@Service
public class OrderService {
    private final OrderRepository orders;
    private final InventoryRepository inventory;

    public OrderService(OrderRepository orders, InventoryRepository inventory) {
        this.orders = orders;
        this.inventory = inventory;
    }

    @Transactional
    public Order placeOrder(CreateOrder command) {
        inventory.reserve(command.productId(), command.quantity());
        return orders.save(Order.from(command));
    }
}
```

## Why it matters

- Keeps business rules independent from HTTP and database details.
- Gives controllers a small, use-case-oriented API.
- Coordinates multiple [[02-repository|repositories]].
- Provides the natural [[05-transactional|transaction boundary]].

## Put here

- Business validation and calculations
- Use-case orchestration
- Authorization decisions tied to business rules
- Transaction boundaries

## Do not put here

- Parsing HTTP requests or choosing status codes
- SQL/JPA query implementation
- Mere pass-through methods with no useful abstraction

Called by [[04-rest-controller|@RestController]]; calls [[02-repository|@Repository]].

