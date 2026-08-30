# Low-Level Design (LLD) & Design Patterns Interview Questions & Answers

---

### Q1: Design a Pizza Pricing Engine (Amazon)

- **Category**: Low-Level Design / Structural Patterns
- **Difficulty**: Advanced

#### Problem Statement
Design a pricing engine for a pizza shop. You should be able to price a pizza by picking a base and a size.
*Extension*: Now stack multiple toppings, combos, and promos. Adding a new add-on (like a new seasonal topping or discount) next quarter shouldn't require touching the core pricing code.

#### Key Answer / Explanation
This problem is a textbook use case for the **Decorator Pattern**.

- **Why Decorator?** It allows behavior (pricing logic) to be added to an individual object dynamically without affecting the behavior of other objects from the same class. Using a massive `if-else` block or subclassing (`CheesePizza`, `VeggiePizza`, `CheeseVeggiePizza`) leads to class explosion and violates the Open-Closed Principle (OCP).
- **Implementation**:
  1. Define a base interface `Pizza` with a method `double getPrice()`.
  2. Implement concrete components like `BasePizza` (e.g., Thin Crust, Regular).
  3. Create an abstract `PizzaDecorator` class implementing `Pizza` that holds a reference to a `Pizza` object.
  4. Create concrete decorators like `CheeseTopping`, `DiscountPromo` that extend `PizzaDecorator`. Each decorator adds its specific cost (or applies a multiplier) to the `getPrice()` of the wrapped object.

---

### Q2: Design a Playlist Mixer (Amazon)

- **Category**: Low-Level Design / Behavioral Patterns
- **Difficulty**: Advanced

#### Problem Statement
Design a service to merge songs from two sources (a DJ service and an automated recommendation service) into one continuous playlist.
*Extension*: Make the mix ratio swappable dynamically (e.g., equal split, custom weighting, "80% DJ"). Also, allow plugging in user-preference filters (e.g., "no explicit lyrics") without rewriting the mixer logic.

#### Key Answer / Explanation
This requires the **Strategy Pattern** for the mixing logic and the **Filter/Criteria Pattern** (or Decorator/Chain of Responsibility) for the filtering.

- **Swappable Mixing**: Create a `MixStrategy` interface with a method `List<Song> mix(List<Song> dj, List<Song> rec)`. Implement concrete strategies like `EqualSplitStrategy`, `EightyTwentyStrategy`. The `PlaylistMixer` context class takes a `MixStrategy` at runtime and executes it. This adheres to the Open-Closed Principle.
- **Pluggable Filters**: Create a `SongFilter` interface with a method `boolean test(Song s)`. The mixer can accept a `List<SongFilter>` and apply them dynamically before or after mixing, easily allowing new filters to be plugged in.

---

### Q3: Design an LRU Cache with Dependencies (Microsoft)

- **Category**: Low-Level Design / DSA Integration
- **Difficulty**: Advanced

#### Problem Statement
Design an LRU (Least Recently Used) Cache that evicts the least recently used entry when full.
*Extension*: Now entries have dependencies (e.g., you can't evict entry X while entry Y still depends on it). Eviction must respect the dependency order, not just recency.

#### Key Answer / Explanation
This transforms a standard DSA problem (LRU using Hash Map + Doubly Linked List) into a Graph problem combined with cache eviction.

- **Data Structure Modifications**: 
  - Each cache node must maintain an `in-degree` counter (how many items depend on it) and an Adjacency List of nodes it depends on.
- **Eviction Strategy**: 
  - Standard LRU evicts the tail of the Doubly Linked List. 
  - In this modified version, when eviction is triggered, you must traverse the linked list starting from the LRU end (tail) to find the **first node with an `in-degree` of 0**.
  - Once that node is evicted, you perform a **Topological Sort step**: decrement the `in-degree` of all nodes that the evicted node depended on. If this frees up other nodes (their in-degree becomes 0), they become eligible for future evictions based on their recency position in the list.

---

### Q4: Design a Configuration Management Service (Microsoft)

- **Category**: Low-Level Design / Behavioral Patterns
- **Difficulty**: Advanced

#### Problem Statement
Design a service to store and fetch config values by key.
*Extension*: Support layered overrides (`global` → `service` → `env`) and notify every subscriber the instant a value changes, without requiring them to poll the system.

#### Key Answer / Explanation
This requires a combination of the **Chain of Responsibility Pattern** and the **Observer Pattern**.

- **Layered Overrides (Chain of Responsibility)**:
  - Create a `ConfigProvider` interface with `String getValue(String key)`.
  - Instantiate providers in a chain: `EnvConfigProvider` -> `ServiceConfigProvider` -> `GlobalConfigProvider`.
  - When a key is requested, `EnvConfigProvider` checks if it has it. If yes, return it. If no, pass the request up the chain to the `ServiceConfigProvider`, and so on.
- **Instant Notifications (Observer)**:
  - The configuration manager acts as the `Subject` (Publisher).
  - Client services register as `Observers` (Subscribers) for specific keys or namespaces.
  - When a value is updated (via a write API), the manager iterates through the list of subscribers for that key and calls their `update(key, newValue)` callback/webhook instantly.

---

### Q5: Design an Access-Control Layer for a SaaS Tool (Walmart)

- **Category**: Low-Level Design / Behavioral Patterns
- **Difficulty**: Advanced

#### Problem Statement
Design an access-control module to decide whether a user is allowed to perform an action.
*Extension*: Support Role-Based (RBAC), Attribute-Based (ABAC), and Relationship-Based (ReBAC) access control simultaneously. The model must be swappable per resource without using massive `if-else` blocks.

#### Key Answer / Explanation
This requires a heavily decoupled **Strategy Pattern** combined with a **Factory** or **Registry**.

- **The Strategy**: Create an `AccessControlStrategy` interface with `boolean isAllowed(User u, Action a, Resource r)`.
- **Implementations**: `RBACStrategy` (checks roles against DB), `ABACStrategy` (evaluates rules engine based on user/resource attributes), and `ReBACStrategy` (checks graph relationships, e.g., "User is Manager of Owner of Resource").
- **Dynamic Swapping**: 
  - A `ResourceMetadata` config dictates which strategy applies to which resource (e.g., `Document` uses ReBAC, `Billing` uses RBAC).
  - An `AccessControlFactory` reads the resource type at runtime, instantiates/fetches the correct `AccessControlStrategy`, and executes the evaluation. The core engine remains clean and completely agnostic to the specific rules being applied.

---

### Q6: Design a Hospital Management System (Walmart)

- **Category**: Low-Level Design / Behavioral Patterns
- **Difficulty**: Advanced

#### Problem Statement
Model doctors, patients, and appointments to book a slot.
*Extension*: Handle the complex appointment lifecycle (booked, rescheduled, cancelled, no-show) and pluggable scheduling rules cleanly, treating them as states instead of boolean flags.

#### Key Answer / Explanation
This requires the **State Pattern** (for lifecycle management) and the **Strategy Pattern** (for scheduling rules).

- **State Pattern**:
  - Define an `AppointmentState` interface with methods like `cancel()`, `reschedule()`, `markNoShow()`.
  - Create concrete state classes: `BookedState`, `CancelledState`, `CompletedState`, `NoShowState`.
  - The `Appointment` context class delegates state transitions to the current state object. 
  - *Why?* If you are in `CancelledState` and someone tries to `reschedule()`, the `CancelledState` class simply throws an `InvalidTransitionException`. This eliminates nested `if (status == "CANCELLED")` checks scattered throughout the codebase.
- **Pluggable Scheduling Rules (Strategy)**:
  - Create a `SchedulingStrategy` interface (e.g., `FirstAvailableStrategy`, `DoctorPreferenceStrategy`). The booking engine uses this to find slots independently of the state machine.
