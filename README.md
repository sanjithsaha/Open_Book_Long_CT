Github link:https://github.com/sanjithsaha/Open_Book_Long_CT

Spring Boot assessment

Sanjith Saha 

ID: IT24044

Below are my answers. I have identified errors and suggested solutions.

## 1. Spring Boot

Without the @SpringBootApplication annotation the Spring Boot auto-configuration and/or component scanning could not occur. In addition, the import for SpringApplication was also missing, and thus the code would not even compile.

Whilst not mandatory, the args parameter has been included in the run() method so that our application can utilise command line arguments.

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

## 2. Stereotypes

Despite OrderService being a service, it ought to be annotated with @Service. However, this is not actually the root of the problem. Rather, it is because the OrderRepository was never created as a bean. Therefore, although Spring tries to inject this, it fails to do so as there is no corresponding definition (NoSuchBeanDefinitionException). An UnsatisfiedDependencyException is then thrown. Adding the @Repository annotation to the repository class solves this.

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
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

## 3. Dependency injection

The gateway variable is injected after the constructor, hence during execution of the init() method it remains null. Consequently, a NullPointerException is thrown.

Generally I would utilise constructor injection. Another option would be to implement a @PostConstruct method which runs POST-injection.

### Constructor injection

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

### @PostConstruct

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

gateway is injected and then init() is run.

## 4. DI ambiguity

There are two Notifier beans – EmailNotifier and SmsNotifier. Both can be injected into AlertService and so Spring is unable to determine which to use. Consequently, a NoUniqueBeanDefinitionException is thrown and our application will not start.

We can designate one as the default, or specify which bean is to be used.

### @Primary (default)

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

### @Qualifier (explicit)

```java
@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

I have used emailNotifier as this is the default bean name that Spring provides for EmailNotifier.

## 5. IoC

Explicitly creating instances of AppConfig contradicts the principle of enabling Spring to manage our beans. If this is continually done then multiple connection pools may be instantiated, however Spring will be unaware of these and so will never close them. In addition, we lose the singletons property of Spring’s configuration proxy.

It is better for Spring to inject our DataSource rather than us doing so.

```java
@Service
public class ReportService {

    private final DataSource ds;

    public ReportService(DataSource ds) {
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

## 6. JPA Entity

Aside from the absent semi-colon after the email field, the code would not compile. Even after this was corrected, JPA was unclear as to which field constituted the primary key. Therefore, I annotated this with @Id.

To further automate ID generation, I then added @GeneratedValue. Also, the import for jakarta.persistence was incorporated. Whilst not compulsory, it is considered best practice to implement getter and setter methods for our entity so that JPA can access our fields. Age has been maintained as it is also referred to in Q7.

```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private int age;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

## 7. JPA Repository

Spring Data repositories need to be interfaces and declare the relevant generic types – firstly the entity type and secondly the type of the ID. Since student IDs are Longs, the repository should be of type JpaRepository.

The findByNameAndAge() method searches for items by name and age. Originally, only a name was provided. Consequently, I introduced an age parameter. (This is also the reason for the necessity of an age field in our entity.) As our repository interface is already managed by Spring Data, there is no need to also add the @Repository annotation.

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

## 8. JDBC

I initially noticed that the city value was concatenated directly into our SQL string. This made our application vulnerable to SQL injection. To overcome this, I substituted the city value for a ? and then set its value via a PreparedStatement.

Moreover, JDBC resources were never closed. Were this functionality to be regularly called, we may deplete our connection pool. Fortunately, try-with-resources guarantees that all resources are closed, regardless of whether or not an exception is thrown.

### Plain JDBC

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

### Utilising JdbcTemplate: much shorter and resource closing is also managed.

```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

## 9. REST API

As this is a REST API, I changed the class annotation to @RestController so that JSON can be returned.

Within the GET method, the ID is included in the URL and so the @PathVariable annotation is required. Likewise, the POST method accepts JSON containing user details in the request body. Hence, the @RequestBody annotation is needed to transform this into a User object.

Whilst field injection could have been implemented for UserService, I chose to use constructor injection.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

## 10. REST semantics and error handling

If a client seeks details for a product that does not exist, an exception was previously thrown when .get() was called on an empty Optional. Most likely, the client then encountered a 500 error, rather than the correct 404. Properly handling a ‘not found’ scenario is therefore vital.

In addition, I revised the delete API to DELETE /api/products/{id}. As the HTTP verb already conveys what action is to be taken, there is no need to display this in the URL.

On successful deletion I return a 204 (No Content) status. If the product does not exist, I instead return a 404.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResponseStatusException(
                        HttpStatus.NOT_FOUND, "Product not found"));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

## Summary

| Q | Topic | Problem |
|---|-------|---------|
| 1 | Framework | Missing @SpringBootApplication and import |
| 2 | Stereotype | OrderRepository was not a bean and so could not be injected |
| 3 | DI | Field injection is performed POST-construction and so gateway was null |
| 4 | DI ambiguity | NoUniqueBeanDefinitionException |
| 5 | IoC | new AppConfig() bypasses the container |
| 6 | JPA entity | Lack of @Id annotation and missing semi-colon |
| 7 | JPA repository | Must be an interface that declares the correct generic types; failure to supply an age parameter |
| 8 | JDBC | Vulnerability to SQL injection; failure to close resources |
| 9 | REST controller | Missing @RestController, @PathVariable and @RequestBody annotations |
| 10 | REST semantics | Improper usage of Optional.get(); deleting via POST; inappropriate status codes |
