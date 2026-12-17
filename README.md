# Spring Boot Cognitive Skills Assessment

**Framework – JPA – Annotations – Dependency Injection – IoC – JDBC – REST API**

**Student Name:** Umme Kulsum  
**Student ID:** IT24052  
**Institution:** Mawlana Bhashani Science and Technology University (MBSTU)  
**Reference:** Spring Framework and Spring Boot Tutorial (springbasic.pdf)

Each answer below repeats the full question, lists every error found, and gives the corrected code.

---

## Question 1: Spring Boot Framework Basics

### Question

```java
package com.example.demo;

public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class);
    }
}
```

**Task:** Find the errors. Why will this app fail to start as a Spring Boot application?

### Errors and Explanation

1. Missing imports for `SpringApplication` and the annotation, so the file does not compile.
2. Missing `@SpringBootApplication`. Without it, there is no component scanning, auto-configuration, or embedded web server.
3. `args` is not passed to `run()`, so command-line properties such as `server.port=9090` never reach Spring.

### Corrected Code

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

**Note:** `@SpringBootApplication = @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan`.

---

## Question 2: Annotation Stereotypes

### Question

```java
@Repository
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;

    public List<Order> findAlLl() {
        return orderRepository.findAlLl();
    }
}

public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

**Task:** Identify the annotation misuse and why `OrderRepository` cannot be injected. How to fix?

### Errors and Explanation

1. Wrong stereotype: `@Repository` is on a service class. Business logic should use `@Service`.
2. `OrderRepository` has no stereotype (`@Repository` or `@Component`), so component scanning never registers it. It is not a bean, so injection fails with `NoSuchBeanDefinitionException`.

### Corrected Code

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

**Note:** `@Repository` also enables persistence-exception translation. Constructor injection makes the dependency explicit.

---

## Question 3: Dependency Injection and Lifecycle

### Question

```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    public PaymentService() {
        gateway.init();
    }
}
```

**Task:** What runtime error occurs, and why? Give TWO ways to fix it (hint: constructor injection, lifecycle callback).

### Errors and Explanation

1. `NullPointerException` (wrapped in `BeanInstantiationException`).
2. Why: the constructor runs first (lifecycle step 2). Field injection happens afterwards (step 3), so `gateway` is still null when `gateway.init()` is called.

### Corrected Code

**Fix 1: Constructor Injection (Recommended)**

```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Fix 2: Lifecycle Callback**

```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void initialize() {
        gateway.init();
    }
}
```

**Note:** `@PostConstruct` runs after injection is complete. Constructor injection also allows a final field.

---

## Question 4: Dependency Injection Ambiguity

### Question

```java
public interface Notifier {
    void send(String msg);
}

@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) {
        /* email */
    }
}

@Component
public class SmsNotifier implements Notifier {
    public void send(String msg) {
        /* sms */
    }
}

@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Task:** What exception is thrown at startup? Explain the cause and provide TWO fixes.

### Errors and Explanation

1. `NoUniqueBeanDefinitionException` (reported inside `UnsatisfiedDependencyException`).
2. Cause: two beans of type `Notifier` exist (`EmailNotifier` and `SmsNotifier`), and Spring cannot choose one for the constructor parameter.

### Corrected Code

**Fix 1: Mark a Default Implementation**

```java
@Component
@Primary
public class EmailNotifier implements Notifier {
    // implementation
}
```

**Fix 2: Choose Explicitly at the Injection Point**

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

**Note:** Default bean name = class name with a lowercase first letter (`smsNotifier`). Other options: name the parameter after the bean, or inject `List<Notifier>`.

---

## Question 5: IoC and Bean Configuration

### Question

```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {
    public void run() {
        DataSource ds = new AppConfig().dataSource();
        // use ds
    }
}
```

**Task:** Explain what violates the IoC principle here, and how to correct it. Why might this create multiple instances / bypass the container?

### Errors and Explanation

1. IoC violation: `ReportService` creates `AppConfig` with `new` and builds its own dependency instead of receiving a container-managed bean.
2. Bypasses the container: the new `AppConfig()` object is a plain, un-proxied instance outside Spring. It gets no CGLIB proxy, no singleton guarantee, no dependency injection, and no lifecycle callbacks.
3. Multiple instances: every call to `run()` builds a new `HikariDataSource` (a new connection pool each time), and none is closed on shutdown.

### Corrected Code

```java
@Service
public class ReportService {
    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

**Note:** Never call `new` on a class Spring manages. Declare the collaborator as a constructor parameter.

---

## Question 6: JPA Entity Mapping

### Question

```java
@Entity
public class Student {
    private Long id;
    private String name;

    @Column(name = "email")
    private String email

    public Student() {}
}
```

**Task:** Find AT LEAST THREE errors (syntax and JPA-related). How to fix?

### Errors and Explanation

1. Syntax error: missing semicolon after `private String email`.
2. No `@Id`: every entity needs a primary key, otherwise Hibernate fails with `No identifier specified for entity`.
3. No `@GeneratedValue`: the id would have to be assigned manually. Add a generation strategy.
4. No getters/setters: the data cannot be used by the application. The public no-arg constructor is already fine.

### Corrected Code

```java
@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    protected Student() {}

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

**Note:** Imports come from `jakarta.persistence.*` (Spring Boot 3 and later).

---

## Question 7: JPA Repository

### Question

```java
@Repository
public class StudentRepository extends JpaRepository<Student> {
    List<Student> findByNameAndAge(String name);
}
```

**Task:** Identify the errors (consider: class vs. interface, generics, derived query method parameters). Rewrite correctly.

### Errors and Explanation

1. Class instead of interface: a class cannot extend an interface. A Spring Data repository must be an interface.
2. Missing generic argument: `JpaRepository` needs two type arguments: entity type and ID type.
3. Parameter count: `findByNameAndAge` has two conditions, so it needs two parameters (name and age).
4. `@Repository` is unnecessary because Spring Data generates and registers the proxy itself. Student must also have a mapped age property.

### Corrected

**Submitted by:** Umme Kulsum  
**Student ID:** IT24052
