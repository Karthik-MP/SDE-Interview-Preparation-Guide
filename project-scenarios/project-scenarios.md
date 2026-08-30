# Project & Real-World Scenario Interview Questions & Answers

---

### Q1: Tell me about the services you have built.

- **Category**: Real-World Experience / Project Discussion
- **Difficulty**: Intermediate

#### Key Answer / Explanation

#### Sample Structured Response:
> "In my recent experience as a Java Backend Engineer, I worked on an **E-Commerce & Order Management Platform** handling ~500,000 daily active users. Key microservices I designed and built include:
>
> 1. **Order Processing Service**: Built with **Java 17, Spring Boot, and PostgreSQL**. Managed order creation, status transitions, inventory reservation, and idempotency handling.
> 2. **Payment Integration Gateway**: Integrated third-party payment providers (Stripe/PayPal) asynchronously using **Apache Kafka** to handle webhooks and payment reconciliation.
> 3. **Notification Service**: Event-driven service consuming Kafka events to send transactional emails/SMS notifications using Spring Boot and AWS SES."

---

### Q2: Explain your project architecture.

- **Category**: System Architecture
- **Difficulty**: Advanced

#### Key Answer / Explanation

#### Architectural Blueprint & Flow:

```
[ Client / Mobile App / Web ]
             │
             ▼
    [ API Gateway ]  (Spring Cloud Gateway - Auth, Rate Limiting, CORS)
             │
      ┌──────┴──────────────────────────┐
      ▼                                 ▼
[ Order Service ]             [ Product Catalog Service ]
  (Spring Boot)                 (Spring Boot + Redis Cache)
      │                                 │
      ├── (PostgreSQL DB)               └── (MongoDB)
      │
      ▼
  [ Apache Kafka Event Bus ]
      │
      ├────────────────────────┐
      ▼                        ▼
[ Payment Service ]   [ Notification Service ]
  (PostgreSQL)           (SES / Push API)
```

#### Key Architecture Highlights:
- **API Gateway Layer**: Routes incoming client requests, verifies JWT tokens, and enforces rate-limiting.
- **Database per Service**: Decoupled persistence models (PostgreSQL for transactional domain data, MongoDB for catalog items, Redis for caching hot data).
- **Asynchronous Event-Driven Messaging**: Kafka acts as the backbone for inter-service communications to ensure low latency and high availability.
- **Observability**: Prometheus & Grafana for metrics monitoring; Zipkin/Jaeger for distributed tracing across microservices.

---

### Q3: What happens when an API request reaches your service?

- **Category**: Web Fundamentals & Spring Boot Internals
- **Difficulty**: Intermediate

#### Key Answer / Explanation

End-to-end lifecycle when a request like `POST /api/v1/orders` reaches the backend service:

1. **Network Ingress & Web Container**:
   - The TCP connection hits Tomcat's acceptor thread pool. Tomcat wraps the HTTP stream in a `HttpServletRequest` object.
2. **Spring Security Filter Chain**:
   - The request passes through security filters (e.g. `JwtAuthenticationFilter`) to validate the Authorization bearer header, populate `SecurityContextHolder`, or return `401 Unauthorized`.
3. **`DispatcherServlet` Processing**:
   - `DispatcherServlet` queries `HandlerMapping` to resolve the matching controller method (`OrderController.createOrder()`).
4. **Validation & Controller Layer**:
   - Request body payload is deserialized via Jackson `ObjectMapper`. `@Valid` triggers Bean Validation; if invalid, `@RestControllerAdvice` returns `400 Bad Request`.
5. **Service Layer & Transaction Boundaries**:
   - Method enters `@Transactional OrderService`.
   - Business validation (e.g. stock availability) runs, followed by database operations via Spring Data JPA / Hibernate.
6. **Persistence & Flush**:
   - Hibernate generates SQL INSERT queries. The transaction commits to PostgreSQL.
7. **Response Mapping**:
   - Controller converts DTO to JSON, returns `201 Created` HTTP response with `Location` header back down the Tomcat thread stack to the client.

---

### Q4: How much time does your API normally take to respond?

- **Category**: Performance Metrics & SLAs
- **Difficulty**: Intermediate

#### Key Answer / Explanation

#### Sample Response with Latency Breakdown:
> "We measure API performance using Percentile Latencies (**P50, P95, P99**) monitored via Grafana dashboards:
>
> - **Read APIs** (e.g. `GET /products/{id}` with Redis cache):
>   - **P50**: **~15ms – 25ms**
>   - **P99**: **< 80ms**
> - **Write APIs** (e.g. `POST /orders` involving DB write + Kafka event publish):
>   - **P50**: **~80ms – 120ms**
>   - **P99**: **< 250ms**
>
> **SLA Requirement**: All core transaction endpoints maintain a Target SLA of **P99 < 300ms**."

---

### Q5: Tell me about a performance issue you faced and how you fixed it.

- **Category**: Real-World Problem Solving & Troubleshooting
- **Difficulty**: Advanced

#### Key Answer / Explanation

#### Real-World Scenario: Hibernate N+1 Query Problem & Slow API Response

- **Problem**:
  During load testing, the `GET /orders/history` endpoint latency spiked to **2,800ms** under high request volume.
- **Root Cause Analysis**:
  Inspecting SQL query logs revealed the **N+1 select problem**. Fetching 50 orders triggered 1 query for orders followed by 50 individual queries to fetch `OrderItems` associated with each order:
  ```sql
  SELECT * FROM orders WHERE user_id = 123; -- 1 query
  SELECT * FROM order_items WHERE order_id = 1; -- + 50 queries!
  ```
- **Solution & Implementation**:
  1. Updated the JPA repository method to use `JOIN FETCH` (Entity Graph) to retrieve orders and their items in a **single SQL query**:
     ```java
     @Query("SELECT o FROM Order o JOIN FETCH o.orderItems WHERE o.userId = :userId")
     List<Order> findOrdersWithItemsByUserId(@Param("userId") Long userId);
     ```
  2. Applied `@BatchSize(size = 25)` for secondary collections.
  3. Added a Redis caching layer for order history data with a 5-minute TTL.
- **Outcome / Result**:
  Query count dropped from **51 queries to 1 query**. Average response latency dropped from **2,800ms to 45ms** (a **98.4% speedup**).

---

### Q6: How would you design a system to handle 10K+ Transactions Per Second (TPS)?

- **Category**: System Design / Scalability
- **Difficulty**: Advanced

#### Key Answer / Explanation

Handling 10K+ TPS requires scaling across multiple layers:
1. **Load Balancing & API Gateway**: Distribute incoming traffic horizontally across stateless application servers using AWS ALB or NGINX.
2. **Stateless Services**: Ensure backend services (Spring Boot) hold no session state. Auto-scale based on CPU/Memory metrics (e.g., Kubernetes HPA).
3. **Database Scaling**:
   - **Reads**: Implement Read Replicas and offload query traffic from the primary database.
   - **Writes**: Use Database Sharding or Partitioning.
4. **Caching Layer**: Place Redis/Memcached in front of the database to absorb read-heavy traffic (Look-aside or Write-through cache).
5. **Asynchronous Processing**: Offload heavy or non-critical tasks (notifications, analytics) to Kafka/RabbitMQ to return fast HTTP responses to clients.
6. **Connection Pooling**: Optimize HikariCP for maximum concurrent database connections without overwhelming the DB.

---

### Q7: Where and how do you use Redis in your architecture?

- **Category**: System Design / Caching
- **Difficulty**: Intermediate

#### Key Answer / Explanation

Redis is an in-memory data structure store used primarily as a cache and message broker.
1. **Distributed Caching**: Caching DB query results (e.g., user profiles, product catalogs). Spring Boot integration via `@Cacheable`.
2. **Session Storage**: Centralized storage for user sessions (Spring Session) in a multi-instance stateless architecture.
3. **Rate Limiting**: Using Redis atomic increment (`INCR`) and TTL to implement API rate limiting (e.g., max 100 requests per minute).
4. **Distributed Locks**: Using Redisson or SETNX to ensure only one microservice instance executes a scheduled job or critical task at a time.

---

### Q8: How do you implement Distributed Tracing in Microservices?

- **Category**: System Design / Observability
- **Difficulty**: Advanced

#### Key Answer / Explanation

In a microservices architecture, a single user request might span 5 different services. Distributed tracing is essential to visualize the flow and pinpoint latency.
1. **Trace ID and Span ID**: 
   - A **Trace ID** represents the entire request lifecycle. It is generated at the API Gateway and passed in HTTP headers (e.g., `X-B3-TraceId`) to every downstream service.
   - A **Span ID** represents a specific unit of work (e.g., a DB query or an HTTP call to another service).
2. **Tools (Sleuth/Micrometer & Zipkin/Jaeger)**:
   - Spring Cloud Sleuth (or Micrometer Tracing in Spring Boot 3) automatically intercepts requests, generates Trace/Span IDs, and injects them into logs and outbound HTTP/Kafka headers.
   - Traces are exported to **Zipkin** or **Jaeger** for UI visualization, showing a waterfall graph of service latencies.

---

### Q9: How do you approach Production Troubleshooting when an alert fires?

- **Category**: Real-World Problem Solving
- **Difficulty**: Advanced

#### Key Answer / Explanation

A structured approach to an active production incident (e.g., P1 alert for High API Latency or 5xx Errors):
1. **Acknowledge & Triage**: Claim the alert, check customer impact, and gather the incident response team.
2. **Metrics & Dashboards (Grafana / Datadog)**: 
   - Look at the "Four Golden Signals": Latency, Traffic, Errors, and Saturation (CPU/Memory/DB Connections).
   - Identify which specific service or endpoint is failing.
3. **Logs & Traces (ELK Stack / Splunk / Zipkin)**:
   - Filter logs by the failing service and time window. Look for `Exception` stack traces or specific `Trace ID`s of failed requests.
4. **Immediate Mitigation**: 
   - If a recent deployment caused it, **rollback immediately**.
   - If traffic spiked, **scale up** instances or enable **rate limiting**.
   - If a downstream dependency is down, manually open the **circuit breaker** or enable **fallback** mode.
5. **Post-Mortem**: After resolving, write a Root Cause Analysis (RCA) document detailing *why* it happened and action items to prevent recurrence.
