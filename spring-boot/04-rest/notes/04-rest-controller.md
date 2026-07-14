# `@RestController` — HTTP Layer

## Meaning

`@RestController` marks a class as a web controller whose method return values are serialized into the HTTP response body, usually as JSON.

It is equivalent to `@Controller` + `@ResponseBody`.

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> create(
            @Valid @RequestBody CreateOrderRequest request) {
        Order order = service.placeOrder(request.toCommand());
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(OrderResponse.from(order));
    }
}
```

## Put here

- Route mappings (`@GetMapping`, `@PostMapping`, etc.)
- Request validation and DTO conversion
- Calling one or more use-case methods
- HTTP response status, headers, and response DTOs

## Keep it thin

Do not place business rules or database access in a controller. HTTP is only one way to invoke the application; business logic belongs in [[03-service|@Service]] so it can also be reused by jobs, messaging consumers, or tests.

`@Transactional` normally does not belong here: a transaction should cover the business operation, not request parsing or response serialization. See [[05-transactional|@Transactional]].

