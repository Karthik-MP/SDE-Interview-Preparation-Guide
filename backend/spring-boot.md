# Spring Boot & Spring Framework Interview Questions & Answers

---

### Q1: Why do we use Dependency Injection?

- **Category**: Spring Framework / Core Concepts
- **Difficulty**: Basic

#### Key Answer / Explanation

**Dependency Injection (DI)** is a design pattern implementing Inversion of Control (IoC), where an object's dependencies are injected by the framework (Spring container) rather than created directly by the object itself using `new`.

#### Benefits:
- **Loose Coupling**: Components do not need to know the concrete implementation or instantiation logic of their dependencies.
- **Enhanced Testability**: Enables unit testing by injecting mock implementations (e.g., using Mockito).
- **Maintainability & Flexibility**: Allows swapping implementations (e.g., changing from `SmsNotificationService` to `EmailNotificationService`) by changing configuration without modifying business logic code.
- **Centralized Lifecycle Management**: Spring manages creation, configuration, wiring, and scope (Singleton, Prototype) of beans.

---

### Q2: What problem does DI solve?

- **Category**: Software Architecture / Design Patterns
- **Difficulty**: Basic

#### Key Answer / Explanation

DI solves several key software development problems:

1. **Tight Coupling**: Without DI, classes instantiate their dependencies directly (`private PaymentService service = new PaypalPaymentService();`), making code rigid and dependent on concrete implementations.
2. **Hard-coded Dependencies**: Makes it impossible to change component behavior without recompiling source code.
3. **Difficult Unit Testing**: Classes that instantiate internal services cannot be easily isolated in unit tests without invoking real DB connections, network calls, or third-party APIs.
4. **Code Duplication**: Eliminates repetitive initialization code across multiple classes.

---

### Q3: What are the different types of Dependency Injection?

- **Category**: Spring Core
- **Difficulty**: Basic

#### Key Answer / Explanation

Spring supports three primary types of Dependency Injection:

1. **Constructor Injection** *(Recommended)*:
   - Dependencies are passed via the class constructor.
   - **Why recommended**: Promotes immutability (`final` fields), guarantees all required dependencies are present at object instantiation time, and avoids `NullPointerException`.
   ```java
   @Service
   public class OrderService {
       private final PaymentService paymentService;

       public OrderService(PaymentService paymentService) {
           this.paymentService = paymentService;
       }
   }
   ```

2. **Setter Injection**:
   - Dependencies are provided via public setter methods (`@Autowired` on setter).
   - Use case: Optional dependencies that can be reconfigured or injected later.

3. **Field Injection**:
   - Injection performed directly onto fields via `@Autowired`.
   - **Discouraged**: Makes testing difficult without Spring container reflection and hides dependencies.

---

### Q4: What is @Autowired?

- **Category**: Spring Annotations
- **Difficulty**: Basic

#### Key Answer / Explanation

`@Autowired` is a Spring annotation used for automatic dependency injection.

- **How it works**: Spring looks up a matching bean in the `ApplicationContext` by **type** (`byType`).
- If a single bean of that type is found, Spring injects it.
- If multiple beans of the same type exist, Spring attempts to match by **name** (`byName`). If ambiguous, it throws `NoUniqueBeanDefinitionException`.
- Starting in Spring 4.3, if a target component has only **one constructor**, `@Autowired` can be omitted on the constructor.

---

### Q5: What happens when a Spring Boot application starts?

- **Category**: Spring Boot Internal Architecture
- **Difficulty**: Intermediate

#### Key Answer / Explanation

When executing `SpringApplication.run(ApplicationClass.class, args)`:

1. **Initializer & Listener Setup**: Instantiates `SpringApplication`, loads `ApplicationContextInitializer` and `ApplicationListener` instances from `META-INF/spring.factories`.
2. **Start StopWatch & Environment Preparation**: Creates and configures the environment (properties, active profiles, environment variables).
3. **ApplicationContext Creation**: Creates appropriate context (e.g., `AnnotationConfigServletWebServerApplicationContext` for Web apps).
4. **Component Scanning & Bean Definitions**:
   - `@SpringBootApplication` triggers `@EnableAutoConfiguration`, `@ComponentScan`, and `@Configuration`.
   - Scans annotated classes (`@Component`, `@Service`, `@Repository`, `@RestController`).
5. **Auto-Configuration Execution**: Evaluates `@ConditionalOnClass`, `@ConditionalOnMissingBean`, etc. from Spring Boot starter dependencies.
6. **Bean Instantiation & Injection**: Instantiates beans, injects dependencies, executes `@PostConstruct` methods.
7. **Embedded Web Server Start**: Starts embedded Tomcat/Jetty server on specified port (default `8080`).
8. **Runners Execution**: Calls all `CommandLineRunner` and `ApplicationRunner` beans.

---

### Q6: If two classes implement the same interface, how does Spring decide which one to inject?

- **Category**: Bean Resolution
- **Difficulty**: Intermediate

#### Key Answer / Explanation

If classes `PaypalService` and `StripeService` both implement `PaymentService`, requesting `@Autowired private PaymentService paymentService;` causes Spring to throw `NoUniqueBeanDefinitionException`.

Spring resolves this ambiguity using the following mechanisms:

1. **Matching Field Name**: Spring uses the field/parameter name as a fallback qualifier.
   ```java
   @Autowired
   private PaymentService paypalService; // Injects PaypalService bean
   ```
2. **`@Primary` Annotation**: Marks one class as default preference.
3. **`@Qualifier("beanName")` Annotation**: Explicitly specifies target bean name at injection point.
4. **`@Resource(name = "beanName")` Annotation**: Standard Java annotation that matches by name first.

---

### Q7: @Primary vs @Qualifier?

- **Category**: Spring Annotations
- **Difficulty**: Basic

#### Key Answer / Explanation

| Feature | `@Primary` | `@Qualifier` |
| :--- | :--- | :--- |
| **Placement** | Defined at the **Bean Implementation level** (`@Component` / `@Bean`). | Defined at the **Injection Point** (`@Autowired` parameter/field). |
| **Scope** | Global fallback preference for a given interface type. | Explicit fine-grained selection of a specific bean. |
| **Precedence** | Lower priority than `@Qualifier`. | **Higher priority**. Overrides `@Primary` if both exist. |
| **Use Case** | Setting default strategy implementation when no specific choice is requested. | Choosing a specific implementation for a particular service/class. |

---

### Q8: What is @Transactional?

- **Category**: Spring Data / Transaction Management
- **Difficulty**: Intermediate

#### Key Answer / Explanation

`@Transactional` provides declarative transaction management powered by Spring AOP (Aspect-Oriented Programming).

#### Key Mechanics:
1. **Proxy Wrapping**: Spring creates a dynamic proxy around the target bean.
2. **Transaction Lifecycle**:
   - **Before method**: Opens/joins a database transaction.
   - **Method execution**: Executes business logic SQL operations within the transaction context.
   - **After method**: Commits the transaction if execution completes successfully.
3. **Rollback Behavior**:
   - By default, rolls back automatically on **unchecked exceptions** (`RuntimeException` and `Error`).
   - Does **NOT** roll back on checked exceptions unless configured: `@Transactional(rollbackFor = Exception.class)`.
4. **Propagation Modes**: Defines how transactions interact across nested method calls (e.g., `REQUIRED` (default), `REQUIRES_NEW`, `NESTED`).
5. **Isolation Levels**: Defines how data visibility works concurrently (e.g., `READ_COMMITTED`, `REPEATABLE_READ`).

---

### Q9: How does Spring Boot Auto-configuration work?

- **Category**: Spring Boot Internals
- **Difficulty**: Advanced

#### Key Answer / Explanation

Auto-configuration automatically configures your Spring application based on the jar dependencies present in the classpath.
- It is triggered by the `@EnableAutoConfiguration` annotation (which is part of `@SpringBootApplication`).
- It looks for `META-INF/spring.factories` (or `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` in Spring Boot 3+) in the imported jars to find auto-configuration classes.
- It uses `@Conditional` annotations (like `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`) to apply configurations only if certain conditions are met (e.g., configure a `DataSource` bean only if a database driver is on the classpath and no custom `DataSource` bean is already defined).

---

### Q10: Explain the Spring Bean Lifecycle.

- **Category**: Spring Core
- **Difficulty**: Advanced

#### Key Answer / Explanation

The lifecycle of a Spring Bean goes through several phases:
1. **Instantiation**: The Spring container instantiates the bean (usually via constructor).
2. **Populate Properties**: Dependencies are injected (Dependency Injection).
3. **Aware Interfaces**: If the bean implements interfaces like `BeanNameAware`, `ApplicationContextAware`, Spring passes the relevant context.
4. **Pre-Initialization**: `BeanPostProcessor.postProcessBeforeInitialization()` is called.
5. **Initialization**: 
   - Execution of `@PostConstruct` annotated methods.
   - Execution of `afterPropertiesSet()` (if `InitializingBean` is implemented).
   - Execution of custom `init-method` defined in config.
6. **Post-Initialization**: `BeanPostProcessor.postProcessAfterInitialization()` is called (this is where AOP proxies are usually created).
7. **Destruction**: When context closes, `@PreDestroy`, `destroy()` (from `DisposableBean`), and custom `destroy-method` are executed.

---

### Q11: Explain the basics of Spring Security.

- **Category**: Security
- **Difficulty**: Intermediate

#### Key Answer / Explanation

Spring Security is a framework that provides authentication, authorization, and protection against common attacks.
- **Authentication**: Verifying *who* the user is (e.g., username/password, JWT, OAuth2). Driven by `AuthenticationManager` and `AuthenticationProvider`.
- **Authorization**: Verifying *what* the user can do (e.g., `@PreAuthorize("hasRole('ADMIN')")`).
- **Filter Chain**: Security is implemented via a chain of Servlet Filters (`SecurityFilterChain`). Requests pass through filters (like `UsernamePasswordAuthenticationFilter`, `JwtAuthenticationFilter`) before reaching the `DispatcherServlet`.
- **SecurityContextHolder**: Stores the authenticated `Authentication` object containing user details and authorities for the current thread.

---

### Q12: How do you optimize the performance of a Spring Boot application?

- **Category**: Performance Optimization
- **Difficulty**: Advanced

#### Key Answer / Explanation

1. **Database & JPA Optimization**:
   - Fix N+1 query problems using `JOIN FETCH` or `@EntityGraph`.
   - Use read-only transactions (`@Transactional(readOnly = true)`) to avoid Hibernate dirty-checking overhead.
   - Use pagination (`Pageable`) for large datasets.
   - Configure HikariCP connection pool settings optimally.
2. **Caching**: Integrate Redis or Caffeine via `@Cacheable` to cache slow/frequent DB queries or API responses.
3. **Asynchronous Processing**: Use `@Async` or message brokers (Kafka/RabbitMQ) for non-blocking background tasks like email sending.
4. **JVM & Tomcat Tuning**:
   - Tune JVM Heap Size (`-Xms`, `-Xmx`) and Garbage Collector (e.g., G1GC, ZGC).
   - Tune Tomcat thread pool size (`server.tomcat.threads.max`).

---

### Q13: Difference between @Component, @Service, and @Repository?

- **Category**: Spring Core Annotations
- **Difficulty**: Basic

#### Key Answer / Explanation

All three are specialized forms of Spring's stereotype annotations that mark a class as a Spring Bean, but they serve different semantic and technical purposes.

1. **`@Component`**: The most generic annotation. Marks any class as a Spring-managed component.
2. **`@Service`**: A specialization of `@Component`. Semantically indicates that the class holds business logic. No additional technical behavior is added beyond `@Component`, but it improves code readability and works well with AOP pointcuts targeting service layers.
3. **`@Repository`**: A specialization of `@Component` for Data Access Objects (DAOs). 
   - **Key Difference**: It triggers a `PersistenceExceptionTranslationPostProcessor` which automatically catches specific database exceptions (like `SQLException`) and translates them into Spring's unified, unchecked `DataAccessException` hierarchy.

---

### Q14: How do you handle exceptions in Spring Boot?

- **Category**: Spring Boot Error Handling
- **Difficulty**: Intermediate

#### Key Answer / Explanation

Spring Boot provides a highly robust, global error-handling mechanism using AOP.

1. **`@ControllerAdvice` or `@RestControllerAdvice`**:
   - Used to define global exception handlers across all controllers.
2. **`@ExceptionHandler(ExceptionClass.class)`**:
   - Defines a method within the advice class to handle a specific exception (e.g., `ResourceNotFoundException`).
3. **`ResponseStatusException`**:
   - For quick, localized error throwing without creating custom exception classes: `throw new ResponseStatusException(HttpStatus.NOT_FOUND, "User not found");`
4. **Custom Error Responses**:
   - Typically, a standardized DTO (e.g., `ApiErrorResponse` containing `timestamp`, `status`, `message`, `path`) is returned by the `@ExceptionHandler` method, ensuring all clients receive a consistent JSON error format.
