# `ResponseEntity` — Controlling the HTTP Response

## The basics: what an HTTP response contains

An HTTP response has three important parts:

1. **Status code** — tells the client what happened, such as `200 OK`, `201 Created`, or `404 Not Found`.
2. **Headers** — metadata about the response, such as its content type, cache rules, or the location of a newly created resource.
3. **Body** — the returned data, commonly serialized as JSON.

Spring can create a response automatically when a method in a [[04-rest-controller|@RestController]] returns an object:

```java
@GetMapping("/{id}")
public EmployeeResponse findById(@PathVariable UUID id) {
    return EmployeeResponse.from(service.findById(id));
}
```

This normally produces `200 OK` with the returned object in the response body.

Use `ResponseEntity<T>` when the controller needs explicit control over the status, headers, or body:

```java
@GetMapping("/{id}")
public ResponseEntity<EmployeeResponse> findById(@PathVariable UUID id) {
    Employee employee = service.findById(id);
    return ResponseEntity.ok(EmployeeResponse.from(employee));
}
```

`T` is the Java type placed in the response body. For example, `ResponseEntity<EmployeeResponse>` has an `EmployeeResponse` body, while `ResponseEntity<Void>` has no body.

## Why use it?

`ResponseEntity` makes the HTTP contract visible in controller code. It is useful when an endpoint must:

- Return a status other than the default `200 OK`.
- Add response headers.
- Return no body.
- Choose between multiple valid responses.

It belongs to the HTTP layer. Do not return `ResponseEntity` from a [[03-service|@Service]] or repository because that couples business logic to Spring MVC and HTTP.

## Common ways to build a response

### `200 OK`

```java
return ResponseEntity.ok(employeeResponse);
```

### `201 Created`

For resource creation, return the created representation and a `Location` header containing its URI:

```java
@PostMapping
public ResponseEntity<EmployeeResponse> create(
        @Valid @RequestBody CreateEmployeeRequest request) {
    Employee created = service.create(request.toCommand());
    URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(created.getId())
            .toUri();

    return ResponseEntity.created(location)
            .body(EmployeeResponse.from(created));
}
```

### `204 No Content`

Use it when an operation succeeds and there is intentionally no response body:

```java
@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable UUID id) {
    service.delete(id);
    return ResponseEntity.noContent().build();
}
```

Do not attach a body to a `204` response.

### Add a header

```java
return ResponseEntity.ok()
        .header("X-Result-Count", Integer.toString(employees.size()))
        .body(employees);
```

Prefer standard headers over custom headers when a standard one expresses the same meaning.

## A clean CRUD controller

```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {
    private final EmployeeService service;

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @GetMapping
    public ResponseEntity<List<EmployeeResponse>> findAll() {
        List<EmployeeResponse> response = service.findAll().stream()
                .map(EmployeeResponse::from)
                .toList();
        return ResponseEntity.ok(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> findById(@PathVariable UUID id) {
        Employee employee = service.findById(id);
        return ResponseEntity.ok(EmployeeResponse.from(employee));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

The controller translates between HTTP and application types. The service owns the use case and throws a domain-specific exception when an employee does not exist.

## Senior practice: centralize errors

Avoid repeating `try/catch` and response construction in every endpoint:

```java
// Avoid this repetition in controllers
try {
    return ResponseEntity.ok(service.findById(id));
} catch (EmployeeNotFoundException exception) {
    return ResponseEntity.notFound().build();
}
```

Let the service throw a meaningful exception and translate it once with `@RestControllerAdvice`:

```java
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleNotFound(
            EmployeeNotFoundException exception) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND, exception.getMessage());
        problem.setTitle("Employee not found");

        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(problem);
    }
}
```

`ProblemDetail` follows the standard problem-details format and gives error responses a consistent shape. Never expose stack traces, SQL errors, or internal implementation details to clients.

Validation errors from `@Valid` should use the same centralized error strategy.

## Senior practice: design the HTTP contract intentionally

Choose status codes based on the result of the operation, not merely on which Java method ran:

| Situation | Typical response |
|---|---|
| Successful read or update with a body | `200 OK` |
| Resource successfully created | `201 Created` + `Location` |
| Successful operation without a body | `204 No Content` |
| Invalid request syntax or validation | `400 Bad Request` |
| Missing or invalid authentication | `401 Unauthorized` |
| Authenticated but not allowed | `403 Forbidden` |
| Resource does not exist | `404 Not Found` |
| Conflict with current state | `409 Conflict` |

Also consider:

- **DTOs:** Return response DTOs, not JPA entities. This prevents accidental data exposure, lazy-loading problems, and API changes caused by persistence changes.
- **Headers:** Use `Location`, `ETag`, `Cache-Control`, and pagination links where they add real protocol value.
- **Consistency:** Define the same success and error conventions across all endpoints.
- **Documentation:** Ensure the OpenAPI contract matches actual statuses, headers, and schemas.
- **Observability:** Log safe identifiers and outcomes, but do not leak secrets or personal information.

## Do not use it everywhere without a reason

This is valid and often clearer when only the default `200 OK` response is needed:

```java
@GetMapping
public List<EmployeeResponse> findAll() {
    return service.findAll().stream()
            .map(EmployeeResponse::from)
            .toList();
}
```

Wrapping every return value in `ResponseEntity.ok(...)` does not automatically make an API more professional. Use `ResponseEntity` when it communicates or controls something meaningful about HTTP.

Avoid ambiguous generic types such as `ResponseEntity<?>` or `ResponseEntity<Object>` when the endpoint has a stable response schema. A precise type improves readability, tests, and generated API documentation.

## What about `Optional`?

Spring provides a concise conversion:

```java
return ResponseEntity.of(repository.findById(id));
```

This produces `200 OK` when a value exists and `404 Not Found` when it does not. However, calling a repository directly from the controller bypasses the service layer and can become limiting when authorization, mapping, or business rules are added. In a layered application, prefer a service use case and centralized exception handling.

## Testing the response contract

Test observable HTTP behavior rather than the internal builder calls:

```java
mockMvc.perform(get("/api/employees/{id}", employeeId))
        .andExpect(status().isOk())
        .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_JSON))
        .andExpect(jsonPath("$.id").value(employeeId.toString()));
```

For creation, also verify the status and `Location` header:

```java
mockMvc.perform(post("/api/employees")
        .contentType(MediaType.APPLICATION_JSON)
        .content(requestJson))
        .andExpect(status().isCreated())
        .andExpect(header().string("Location", containsString("/api/employees/")));
```

## Practical rule

Use `ResponseEntity` in controllers when you need explicit control over the HTTP response. Keep business decisions in the service, translate exceptions centrally, return DTOs instead of entities, and make each status code part of a deliberate API contract.

Related: [[04-rest-controller|@RestController]], [[03-service|@Service]], [[05-transactional|@Transactional]].
