# Apache Kafka Interview Questions & Answers

---

### Q1: Explain Kafka architecture.

- **Category**: Messaging Systems / Kafka Architecture
- **Difficulty**: Intermediate

#### Key Answer / Explanation

Apache Kafka is a distributed event streaming platform built around a high-throughput append-only commit log architecture.

#### Key Architectural Components:
1. **Brokers & Cluster**: Kafka runs as a cluster of one or more server nodes called Brokers.
2. **Cluster Coordination (Zookeeper / KRaft)**:
   - Metadata, broker leader election, and topic configurations were historically managed by **Apache ZooKeeper**.
   - Modern Kafka (v3.0+) uses **KRaft (Kafka Raft Metadata Mode)** to eliminate ZooKeeper dependency.
3. **Producers**: Client applications that publish (write) events to Kafka topics.
4. **Topics & Partitions**: Messages are categorized into Topics. Topics are divided into Partitions distributed across brokers for parallel scaling.
5. **Consumers & Consumer Groups**: Client applications that read events from partitions in parallel.

---

### Q2: How does Kafka work?

- **Category**: Event Streaming Core Mechanics
- **Difficulty**: Intermediate

#### Key Answer / Explanation

1. **Publishing**: Producer serializes record `(Key, Value, Timestamp)` and sends it to a specific Topic.
2. **Partitioning & Writing**:
   - The producer partitioner decides target partition:
     - If key provided: `hash(key) % total_partitions` (ensures same key goes to same partition).
     - If key `null`: Sticky partitioning / Round-robin.
   - Message is appended sequentially to disk commit log for that partition.
3. **Replication & Persistence**:
   - One broker acts as **Partition Leader**, and zero or more brokers act as **Followers** (In-Sync Replicas - ISR). Leader handles all reads/writes; followers fetch data to maintain backup replicas.
4. **Consumption**: Consumers pull records from partition leaders, track position using offsets, and commit offsets after processing.

---

### Q3: What are Broker, Topic, Partition, Producer, Consumer and Consumer Group?

- **Category**: Kafka Terminology
- **Difficulty**: Basic

#### Key Answer / Explanation

- **Broker**: A single Kafka server instance responsible for receiving, storing, and serving messages.
- **Topic**: A logical channel or category to which messages are published (e.g. `order-created-events`).
- **Partition**: A physical commit log file slice of a topic stored on a broker. Enables horizontal scalability and throughput.
- **Producer**: Application that writes/publishes data records to Kafka topics.
- **Consumer**: Application that subscribes to and reads data records from Kafka topics.
- **Consumer Group**: A group of consumers working together to consume data from a topic. Each partition in a topic is consumed by **exactly one consumer** instance within a consumer group, enabling parallel load balancing.

---

### Q4: What is an Offset?

- **Category**: Kafka Storage & Consumption
- **Difficulty**: Basic

#### Key Answer / Explanation

An **Offset** is a unique, sequential 64-bit integer assigned to every message appended to a partition commit log.

#### Key Characteristics:
- **Scope**: Offsets are immutable and unique **per partition** (Partition 0 has offsets 0, 1, 2...; Partition 1 has offsets 0, 1, 2...).
- **Consumer Bookmark**: Consumers track their position by committing the last processed offset to a internal Kafka system topic (`__consumer_offsets`).
- **Rebalance Recovery**: If a consumer crashes and restarts, it resumes reading from its last committed offset.

---

### Q5: How do you maintain message ordering in Kafka?

- **Category**: Messaging Guarantees
- **Difficulty**: Advanced

#### Key Answer / Explanation

Kafka guarantees strict message ordering **ONLY within a single partition**, NOT across multiple partitions of a topic.

#### How to Ensure Message Ordering:
1. **Use Message Keys**:
   - Pass a consistent key (e.g. `order_id` or `user_id`) when publishing messages. Kafka's default partitioner hashes the key, guaranteeing all messages with the same key land in the **exact same partition**.
2. **Single Partition Topic** *(If total order required)*:
   - Set partition count = 1 for the topic. (*Tradeoff*: Limits topic throughput to single broker processing).
3. **Producer Configuration**:
   - Set `max.in.flight.requests.per.connection = 1` (or enablement of `enable.idempotence = true` in modern versions) to prevent re-ordering during retry bursts.

---

### Q6: How do you handle consumer failures and offset management?

- **Category**: Kafka Consumers
- **Difficulty**: Advanced

#### Key Answer / Explanation

1. **Auto vs Manual Commit**:
   - `enable.auto.commit = true`: Kafka automatically commits offsets at intervals. If a consumer crashes *after* reading but *before* fully processing a message, data loss can occur.
   - `enable.auto.commit = false`: Recommended for production. The application manually commits the offset (`commitSync()` or `commitAsync()`) *only after* the message is successfully processed and saved to the database.
2. **Consumer Rebalancing**:
   - If a consumer crashes, the Group Coordinator detects the heartbeat failure and triggers a **Rebalance**. The partition assigned to the dead consumer is reassigned to a healthy consumer in the group, which resumes reading from the last committed offset.

---

### Q7: How do you handle duplicate messages in Kafka?

- **Category**: Kafka Reliability / Exactly-Once Semantics
- **Difficulty**: Advanced

#### Key Answer / Explanation

Duplicates can happen due to Producer retries (network glitch after sending, before receiving ACK) or Consumer rebalancing (crashing before committing offset).

1. **Idempotent Producer**:
   - Set `enable.idempotence = true`. Kafka assigns a unique Producer ID (PID) and sequence number to each message. If a retry sends a duplicate sequence number, the broker ignores it.
2. **Idempotent Consumer**:
   - Consumers should rely on a unique identifier in the message payload (e.g., `transaction_id`) to perform idempotent writes to the database (e.g., using `UPSERT`, unique constraints, or checking Redis).
3. **Kafka Transactions (Exactly-Once Semantics - EOS)**:
   - Use Kafka's Transactional API when doing consume-transform-produce workloads (e.g., Kafka Streams) to ensure an event is processed exactly once across multiple topics.

---

### Q8: What is your partition and consumer strategy for high throughput?

- **Category**: Kafka Scaling & Architecture
- **Difficulty**: Intermediate

#### Key Answer / Explanation

1. **Rule of Thumb**: `Max Consumers = Number of Partitions`. A partition cannot be read by more than one consumer in the same group simultaneously. If you have 10 partitions, you can have at most 10 active consumers. Any extra consumers will sit idle.
2. **Over-Partitioning**: Having too many partitions increases Zookeeper/KRaft overhead, leader election time, and open file handlers. Aim for a balanced number (e.g., 30-50 per broker) based on required throughput.
3. **Scaling Strategy**: If a topic is lagging, increase the number of partitions and scale up the consumer instances to match the new partition count.
