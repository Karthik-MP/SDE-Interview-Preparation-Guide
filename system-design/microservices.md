# Microservices & System Design Interview Questions & Answers

---

### Q1: Suppose createOrder() has 3 steps — save order, call payment service, update payment status. What happens if one step fails?

- **Category**: Microservices / Distributed Transactions
- **Difficulty**: Intermediate

#### Key Answer / Explanation

In a distributed microservice environment where Order Service and Payment Service have separate databases:

- **Failure at Step 1 (Save Order fails)**: Request fails early. No downstream external network calls are made. State remains clean.
- **Failure at Step 2 (Payment Call fails/times out)**: Order is saved in `PENDING` state, but payment fails. The order must be transitioned to `FAILED` or `CANCELLED`.
- **Failure at Step 3 (Update Payment Status fails after successful payment)**: Payment succeeded on Payment Gateway/Service, but Order Service fails to update database status to `PAID` (e.g. DB network timeout or host crash). This leads to **data inconsistency** (money deducted from user, but order remains `PENDING` or `FAILED`).

---

### Q2: Payment succeeds, but the database transaction later rolls back. What happens?

- **Category**: Distributed Systems / Partial Failures
- **Difficulty**: Advanced

#### Key Answer / Explanation

This scenario represents a classic **Dual Write Problem / Partial Failure**:

- **Issue**: The external Payment Service successfully captured user funds, but the local database transaction in Order Service encountered an exception (e.g. constraint violation, secondary query failure) and performed a local `ROLLBACK`.
- **Consequence**:
  1. The user's account has been debited.
  2. The local database has **no record** of a completed order (or order record rolled back).
  3. The system is in an inconsistent state, leading to customer complaints and lost orders.

---

### Q3: How would you handle this in a real microservices architecture?

- **Category**: System Design Patterns / Distributed Transactions
- **Difficulty**: Advanced

#### Key Answer / Explanation

Modern microservices handle distributed transaction consistency using one of the following architectural patterns:

1. **Saga Pattern (Orchestration or Choreography)**:
   - Break the multi-step transaction into a series of local transactions.
   - If a step fails, execute explicit **Compensating Transactions** in reverse order to undo prior changes (e.g. trigger `refundPayment()` if DB update fails after payment).

2. **Transactional Outbox Pattern + Eventual Consistency (Kafka/RabbitMQ)**:
   - Instead of calling Payment Service directly via synchronous HTTP during local DB transaction:
     1. Save Order and insert an `OrderCreated` event into an `outbox` table in the **same local DB transaction**.
     2. Outbox poller / Debezium CDC publishes event to Kafka.
     3. Payment Service consumes event, processes payment, and emits `PaymentSuccess` / `PaymentFailed` event.
     4. Order Service listens to event and updates status asynchronously.

3. **Two-Phase Commit (2PC) / XA Transactions**:
   - Coordinator locks resources across DBs and services (`Prepare` phase -> `Commit` phase).
   - *Note*: Generally avoided in cloud-native microservices due to low throughput, blocking latency, and single-point-of-failure issues.

---

### Q4: How would you handle an already existing order?

- **Category**: Microservices Resilience / Idempotency
- **Difficulty**: Intermediate

#### Key Answer / Explanation

To handle duplicate or existing order creation attempts gracefully:

1. **Client-Provided Idempotency Key**:
   - Require `order_reference_id` or `idempotency_key` in the request header/body.
2. **Lookup Before Execution**:
   - Query DB/Cache before starting processing:
     ```sql
     SELECT * FROM orders WHERE idempotency_key = :key;
     ```
   - If an existing order is found:
     - If status is `COMPLETED`: Return `200 OK` with existing order data (do not re-execute payment).
     - If status is `IN_PROGRESS`: Return `409 Conflict` or request status lock response.
3. **Database Unique Constraints**:
   - Enforce `UNIQUE(client_reference_id)` at database layer so concurrent duplicate requests fail fast cleanly.

---

### Q5: How do you implement Resilience, Circuit Breakers, Retries, and Timeouts?

- **Category**: Microservices Resilience
- **Difficulty**: Advanced

#### Key Answer / Explanation

In a microservices architecture, network calls to other services can fail or experience high latency. Resilience patterns prevent cascading failures:

1. **Timeout**: Set a hard limit on how long a service will wait for a response (e.g., 2 seconds). If the downstream service is too slow, abort the request to free up threads.
2. **Retry**: If a request fails due to a transient network error (e.g., HTTP 503), retry the request. Use **Exponential Backoff** (wait 1s, 2s, 4s...) to avoid overwhelming a struggling service. Note: Retries should only be applied to **idempotent** operations.
3. **Circuit Breaker** (e.g., Resilience4j):
   - **CLOSED**: Requests flow normally.
   - **OPEN**: If the failure rate exceeds a threshold (e.g., 50% failures in the last 100 calls), the circuit opens. Subsequent requests fail immediately without calling the downstream service (Fast Failure).
   - **HALF-OPEN**: After a timeout, allow a few test requests to see if the downstream service has recovered. If they succeed, close the circuit.
4. **Fallback**: Provide a default response when the circuit is open (e.g., returning cached data instead of a live database query).

---

### Q6: How do you handle API Versioning?

- **Category**: API Design
- **Difficulty**: Intermediate

#### Key Answer / Explanation

When introducing breaking changes (e.g., renaming a field, removing an endpoint, changing a payload structure), you must version your APIs to avoid breaking existing clients.

Common strategies:
1. **URI Versioning** (Most common): `/api/v1/orders` -> `/api/v2/orders`. Easy to route at the API Gateway level.
2. **Header Versioning**: `Accept-Version: v1`. Keeps URLs clean but harder to test in a browser.
3. **Query Parameter Versioning**: `/api/orders?version=1`.
4. **Content Negotiation (Media Type)**: `Accept: application/vnd.mycompany.order.v1+json`. Restful and semantic but complex for clients to implement.

---

### Q7: What are microservices and their challenges?

- **Category**: Microservices Fundamentals
- **Difficulty**: Basic

#### Key Answer / Explanation

**Microservices Architecture** is a design approach where a large application is built as a suite of small, independent, loosely coupled services. Each service models a specific business domain, runs its own process, and communicates via lightweight mechanisms (like REST or Kafka).

**Core Challenges of Microservices:**
1. **Distributed System Complexity**: Network latency, timeouts, and partial failures are inevitable. Designing for resilience (Circuit Breakers, Retries) is mandatory.
2. **Data Consistency**: Because each service owns its database, distributed transactions and ensuring consistency across boundaries (using Sagas/Outbox patterns) is difficult.
3. **Observability & Debugging**: Tracking a request across 10 different services requires robust distributed tracing (Zipkin/Jaeger) and centralized logging (ELK stack).
4. **Deployment & DevOps Overhead**: Managing pipelines, container orchestration (Kubernetes), and infrastructure for dozens of services is vastly more complex than a monolith.
