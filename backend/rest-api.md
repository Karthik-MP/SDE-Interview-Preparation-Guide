# REST API Design Interview Questions & Answers

---

### Q1: For creating an Order API, which HTTP method and endpoint would you use?

- **Category**: REST API Design / HTTP Standards
- **Difficulty**: Basic

#### Key Answer / Explanation

- **HTTP Method**: `POST`
- **Endpoint**: `/api/v1/orders` (plural nouns, lowercase, standard URI formatting)
- **Request Body**: JSON payload containing order details (e.g. `customer_id`, `items`, `shipping_address`, `payment_method`).

---

### Q2: Why POST?

- **Category**: REST API Design / HTTP Semantics
- **Difficulty**: Basic

#### Key Answer / Explanation

1. **Resource Creation**: According to HTTP/1.1 specifications (RFC 7231), `POST` is designed to submit an entity to a specified resource collection, requesting that the server accept and store it.
2. **Non-Idempotent Semantics**: `POST` is non-idempotent. Executing multiple identical `POST /api/v1/orders` requests creates multiple distinct order resources with unique server-generated resource IDs.
3. **Payload Flexibility**: Allows passing complex, structured JSON payloads in the request body without length constraints present in URI query strings.

---

### Q3: Which HTTP status codes would you return?

- **Category**: REST API / HTTP Status Codes
- **Difficulty**: Intermediate

#### Key Answer / Explanation

| Status Code | Scenario | Description / Headers |
| :--- | :--- | :--- |
| **`201 Created`** | **Success** | Returned when an order is successfully created. Includes `Location` header (e.g., `Location: /api/v1/orders/10492`) and created object in body. |
| **`400 Bad Request`** | **Validation Failure** | Invalid payload structure, missing required fields (e.g., missing `customer_id`), or negative quantities. |
| **`409 Conflict`** | **Duplicate Order** | Attempting to submit a duplicate order using an existing idempotency key or duplicate client reference ID. |
| **`422 Unprocessable Entity`**| **Business Rule Violation** | Payload is syntactically valid JSON but fails domain rules (e.g., item out of stock or invalid coupon). |
| **`500 Internal Server Error`**| **System Failure** | Unhandled exception or database connection failure during request execution. |

---

### Q4: How would you handle duplicate orders?

- **Category**: REST API Security & Reliability / Idempotency
- **Difficulty**: Advanced

#### Key Answer / Explanation

To protect against duplicate order creation caused by network timeouts, user double-clicks, or automated retries:

1. **Idempotency Key Header (`X-Idempotency-Key`)**:
   - The client generates a unique UUID for each order attempt and sends it in the `X-Idempotency-Key` header.
   - When the API receives the request:
     - Check Redis/Cache for `X-Idempotency-Key`.
     - If key exists: Return cached response immediately without reprocessing.
     - If key is new: Store key in Redis with status `IN_PROGRESS`, process order inside DB transaction, save final response in Redis with TTL (e.g., 24 hours), and return `201 Created`.

2. **Unique Database Constraint**:
   - Add a composite unique index on `(customer_id, client_order_reference_id)` in the database.
   - If a duplicate request attempts to insert the same combination, the DB throws a unique constraint violation exception, which API handles by returning `409 Conflict`.

3. **Optimistic Locking / State Validation**:
   - Ensure checkout sessions transition state from `CART -> PROCESSING -> ORDER_CREATED`. Once transitioned, subsequent checkout attempts for the same session fail.

---

### Q5: What is the difference between REST and SOAP?

- **Category**: Web Services Architecture
- **Difficulty**: Intermediate

#### Key Answer / Explanation

| Feature | REST (Representational State Transfer) | SOAP (Simple Object Access Protocol) |
| :--- | :--- | :--- |
| **Protocol Type** | Architectural Style | Formal Protocol |
| **Data Formats** | JSON, XML, HTML, Plain Text | Strictly XML |
| **State** | Stateless | Can be Stateful or Stateless |
| **Coupling** | Loosely coupled (uses standard HTTP verbs) | Tightly coupled (requires WSDL for contract definitions) |
| **Performance & Caching** | Fast, lightweight, supports HTTP caching | Heavier payload (XML wrappers), harder to cache |
| **Security** | Typically relies on HTTPS and OAuth2/JWT | Built-in WS-Security (highly robust for enterprise/banking) |
