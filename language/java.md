# Java Core Interview Questions & Answers

---

### Q1: How does HashMap.get() work internally?

- **Category**: Java Collections / Hashing
- **Difficulty**: Advanced

#### Key Answer / Explanation

`HashMap.get(Object key)` retrieves a value associated with a key in `O(1)` average time complexity. The internal step-by-step process is as follows:

1. **Null Check & Hash Code Calculation**:
   - If the key is `null`, its hash is assigned as `0`. The map then searches for a node with a `null` key within the bucket at index `0`.
   - Otherwise, it computes the hash value using the helper `hash(key)` function (which applies a bit-shift XOR `key.hashCode() ^ (h >>> 16)` to minimize hash collisions).

2. **Calculate Bucket Index**:
   - The array index is calculated using bitwise AND: `index = (n - 1) & hash`, where `n` is the current table capacity (always a power of 2).

3. **Traverse the Bucket**:
   - The bucket at `table[index]` holds a linked list node (or a Red-Black Tree node in Java 8+ if the bin length exceeds `TREEIFY_THRESHOLD = 8`).
   - The algorithm iterates through the nodes checking two conditions:
     ```java
     if (e.hash == hash && ((k = e.key) == key || (key != null && key.equals(k))))
     ```
   - If both the hash matches AND either object identity (`==`) or equality (`.equals()`) returns `true`, the matching Node's value is returned.

4. **Return Result**:
   - If no matching key is found after checking all nodes in the bucket, `null` is returned.

---

### Q2: Explain the equals() and hashCode() contract.  ✅

- **Category**: Java Core / Object Methods
- **Difficulty**: Basic

#### Key Answer / Explanation

The contract between `equals()` and `hashCode()` is defined in the Java `Object` class:

1. **Equal Objects Must Have Equal Hash Codes**:
   - If two objects are equal according to the `equals(Object)` method, calling `hashCode()` on each of the two objects **must produce the same integer result**.
   ```java
   a.equals(b) == true  ==>  a.hashCode() == b.hashCode()
   ```

2. **Same Hash Code Does Not Imply Equality (Hash Collisions)**:
   - If two objects have the same `hashCode()`, they are **not required** to be equal via `equals()`. This situation is known as a hash collision.

3. **Consistency**:
   - Whenever `hashCode()` is invoked on the same object multiple times during an execution, it must consistently return the same integer, provided no information used in `equals` comparisons is modified.

---

### Q3: What happens if we override equals() but not hashCode()?

- **Category**: Java Core / Collections Gotchas
- **Difficulty**: Intermediate

#### Key Answer / Explanation

If you override `equals()` without overriding `hashCode()`, you break the contract of the `Object` class. The consequences include:

1. **HashMap / HashSet Retrieval Failure**:
   - Two logically identical objects will inherit the default `hashCode()` implementation from `Object` (based on internal memory address).
   - Therefore, two equal objects will produce **different hash codes** and get routed to **different buckets** in a `HashMap` or `HashSet`.
   - When calling `map.get(key2)` using an object equal to `key1`, `HashMap` calculates `key2`'s hash code, searches a different bucket, fails to locate `key1`, and returns `null`.

2. **Duplicate Elements in HashSet**:
   - A `HashSet` will allow duplicate logically equal objects to be inserted because it checks `hashCode()` first before checking `equals()`.

---

### Q4: ArrayList vs LinkedList?

- **Category**: Java Collections
- **Difficulty**: Basic

#### Key Answer / Explanation

| Feature | `ArrayList` | `LinkedList` |
| :--- | :--- | :--- |
| **Underlying Data Structure** | Resizable Object Array (`Object[]`) | Doubly Linked List (`Node<E>`) |
| **Random Access (`get(i)`)** | **`O(1)`** (Fast constant time) | **`O(n)`** (Must traverse from start/end) |
| **Insertion / Deletion (Middle)** | **`O(n)`** (Requires array element shifting) | **`O(1)`** once the node reference is located (otherwise `O(n)` search time) |
| **Insertion / Deletion (End)** | **Amortized `O(1)`** | **`O(1)`** |
| **Memory Overhead** | Low (Only stores element references; occasional capacity resize padding) | High (Each node requires pointers to `prev`, `next`, and `data`) |
| **Cache Locality** | High CPU cache locality (contiguous memory blocks) | Low CPU cache locality (nodes allocated across heap) |

---

### Q5: If 100 threads increment a counter, what will be the output?

- **Category**: Concurrency / Thread Safety
- **Difficulty**: Intermediate

#### Key Answer / Explanation

If 100 threads concurrently execute `counter++` on a shared primitive variable `int counter = 0;` without synchronization:

- **Output**: Unpredictable result **`<= 100`** (often significantly less than 100).
- **Reason**: The operation `counter++` is **not atomic**. It consists of 3 distinct bytecode operations:
  1. **Read**: Load `counter` value from memory into thread cache/register.
  2. **Modify**: Increment the value by 1.
  3. **Write**: Store the updated value back to memory.

When multiple threads perform these steps simultaneously, thread interleaving causes **race conditions** and **lost updates** (e.g., two threads read `counter = 5` simultaneously, both increment to `6`, and both write `6` back, resulting in 1 increment lost).

#### Fixes:
- Use `AtomicInteger`: `counter.incrementAndGet()` (Lock-free CAS).
- Use `synchronized` keyword or `ReentrantLock`.

---

### Q6: What is Atomic?

- **Category**: Java Concurrency
- **Difficulty**: Basic

#### Key Answer / Explanation

An **atomic operation** is an operation that completes in a single step relative to other threads. It is **indivisible**: it either completes fully or does not execute at all. No intermediate or partially updated state is visible to other threads.

In Java:
- Reads and writes for reference variables and most primitive variables (except non-volatile `long` and `double`) are atomic.
- The `java.util.concurrent.atomic` package provides atomic classes (`AtomicInteger`, `AtomicBoolean`, `AtomicReference`, `LongAdder`) that perform atomic operations without blocking/locking using hardware-level **Compare-And-Swap (CAS)** instructions (`LOCK CMPXCHG`).

---

### Q7: What does thread-safe mean?

- **Category**: Concurrency Concepts
- **Difficulty**: Basic

#### Key Answer / Explanation

A piece of code, class, or data structure is **thread-safe** if it functions correctly when accessed by multiple concurrent threads, without requiring additional synchronization or coordination at the caller side.

#### Characteristics of Thread-Safe Classes:
1. **Correct Execution**: Guarantees data integrity and absence of race conditions, deadlocks, and stale data reads.
2. **Encapsulation of Synchronization**: Handles internal state mutability safely via immutability, atomic variables, thread-local storage, or explicit locks (`synchronized`, `ReentrantLock`).
3. **Examples**: `ConcurrentHashMap`, `CopyOnWriteArrayList`, `AtomicInteger` are thread-safe, whereas `HashMap`, `ArrayList`, `StringBuilder` are not.

---

### Q8: ConcurrentHashMap vs HashMap?

- **Category**: Java Collections / Concurrency
- **Difficulty**: Advanced

#### Key Answer / Explanation

While `HashMap` is not thread-safe, `ConcurrentHashMap` provides full concurrency of retrievals and high expected concurrency for updates.

1. **Locking Mechanism**: 
   - `HashMap`: No locks. Concurrent modification can lead to infinite loops (prior to Java 8) or data corruption.
   - `ConcurrentHashMap` (Java 8+): Uses node-level locking (CAS operations and `synchronized` on the first node of each bin/bucket). It no longer uses segment locking (like in Java 7).
2. **Null Keys/Values**:
   - `HashMap`: Allows one `null` key and multiple `null` values.
   - `ConcurrentHashMap`: Does **NOT** allow `null` keys or `null` values (throws `NullPointerException` to avoid ambiguity in concurrent environments).
3. **Performance**: `ConcurrentHashMap` is highly optimized for concurrent reads (no locks for `get()`) and minimizes contention on writes.

---

### Q9: CompletableFuture & Multithreading

- **Category**: Java Concurrency / Asynchronous
- **Difficulty**: Advanced

#### Key Answer / Explanation

`CompletableFuture` (introduced in Java 8) is a class that implements the `Future` and `CompletionStage` interfaces, allowing for asynchronous, non-blocking, and reactive programming.

- **Why it's better than `Future`**: Traditional `Future` blocks the thread when calling `.get()`. `CompletableFuture` allows chaining callbacks (`thenApply`, `thenAccept`, `thenCompose`) that execute automatically when the result is ready.
- **Combining Futures**: You can combine multiple futures using `allOf` (waits for all to complete) or `anyOf` (completes when the first one finishes).
- **Exception Handling**: Provides built-in methods like `exceptionally()` and `handle()` to gracefully recover from async failures.

---

### Q10: JVM, Heap, Stack & Garbage Collection (GC)

- **Category**: JVM Internals
- **Difficulty**: Advanced

#### Key Answer / Explanation

1. **JVM (Java Virtual Machine)**: The runtime engine that loads Java bytecode (`.class` files), verifies it, and executes it via interpretation and JIT (Just-In-Time) compilation.
2. **Heap Memory**: The runtime data area where all objects and JRE classes are allocated. It is shared among all threads. It's the primary area managed by Garbage Collection.
3. **Stack Memory**: Each thread has its own private JVM stack, storing local variables, method call frames, and partial results. It's fast, LIFO, and automatically cleaned up when method execution finishes.
4. **Garbage Collection (GC)**: 
   - The process of automatically reclaiming heap memory by deleting unreachable objects.
   - **Common Algorithms**: G1 GC (default in newer Java versions, splits heap into regions), ZGC (low latency, scalable), Parallel GC (high throughput).

---

### Q11: Streams & Parallel Streams

- **Category**: Java 8 Features
- **Difficulty**: Intermediate

#### Key Answer / Explanation

1. **Streams**: A sequence of elements supporting sequential and parallel aggregate operations. They don't store data but process data from a source (like collections). Operations are pipelined (intermediate operations like `filter`, `map` are lazy, and terminal operations like `collect`, `forEach` trigger execution).
2. **Parallel Streams**: Created via `collection.parallelStream()`. It splits the data into multiple chunks and processes them concurrently using the common `ForkJoinPool`.
3. **When to use Parallel Streams**: 
   - Use for CPU-intensive tasks on large datasets where order doesn't strictly matter.
   - **Avoid** if tasks involve I/O, database calls, or synchronization, as they can block the shared `ForkJoinPool` and degrade overall JVM performance.

---

### Q12: Difference between map() and flatMap() in Java 8 Streams?

- **Category**: Java 8 Features
- **Difficulty**: Intermediate

#### Key Answer / Explanation

Both are intermediate operations used to transform data, but they differ in how they handle nested structures.

1. **`map()`**:
   - Takes a `Function` that produces one output value for each input value (1:1 mapping).
   - If the transformation returns a stream, `map()` results in a Stream of Streams (e.g., `Stream<Stream<String>>`).
   - Example: Transforming a list of strings to their lengths.
2. **`flatMap()`**:
   - Takes a `Function` that produces a stream of values for each input value, and then *flattens* the resulting streams into a single stream (1:N mapping).
   - It "unwraps" the nested streams.
   - Example: Flattening a `List<List<String>>` into a single `List<String>`.

---

### Q13: Explain synchronized vs Lock.

- **Category**: Java Concurrency
- **Difficulty**: Intermediate

#### Key Answer / Explanation

Both are used to achieve thread safety by controlling access to a shared resource, but `java.util.concurrent.locks.Lock` (like `ReentrantLock`) provides more advanced features.

1. **`synchronized`**:
   - Implicit locking (built into the language).
   - Automatically releases the lock when the block/method exits or throws an exception.
   - Rigid: Cannot be interrupted while waiting for a lock, cannot attempt a non-blocking lock try (`tryLock`).
2. **`Lock` (e.g., `ReentrantLock`)**:
   - Explicit locking. You must manually call `lock()` and importantly `unlock()` (usually in a `finally` block).
   - **Advanced Features**:
     - `tryLock()`: Attempt to acquire the lock without blocking indefinitely.
     - `lockInterruptibly()`: Can be interrupted by another thread while waiting.
     - **Fairness**: Can be configured as "fair" (longest waiting thread gets the lock next) to prevent thread starvation.
