Github Repo : 

Spring Boot assessment

Sanjith Saha

ID: IT24044

Below are my answers. I have identified errors and suggested solutions.

Q1. Framework

The code does not include the important `@SpringBootApplication` annotation. This means that Spring Boot will not auto-configure and scan for components. Also, there is no import for SpringApplication, so the code will not compile.

Whilst it is not essential to pass the ‘args’ variable to the run method, if it is not done then our application will not have access to any command line arguments.

Solution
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

Q2. Stereotypes

As OrderService is a service class, it should be annotated with `@Service`. However, the real cause of error is that the OrderRepository has not been made a bean. Spring attempts to inject this, but cannot so throws an `UnsatisfiedDependencyException`. This is due to a `NoSuchBeanDefinitionException`. Adding `@Repository` to the repository class rectifies this.

Solution
```java
@Service
public class OrderService {

private final OrderRepository orderRepository;

public OrderService(OrderRepository orderRepository) {
this.orderRepository = orderRepository;
}

public List findAll() {
return orderRepository.findAll();
}
}

@Repository
public class OrderRepository {
public List findAll() { return new ArrayList<>(); }
}
```

Q3. Dependency injection

Within this example, the constructor is executed prior to Spring injecting the value into the ‘gateway’ field. Therefore, gateway is still null when the `init()` method is called, and a `NullPointerException` occurs.

Typically I would use constructor injection to resolve this. Alternatively, I could add a method with the `@PostConstruct` annotation to carry out the initialisation.

Solution 1: Constructor injection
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

Solution 2: Post-construct lifecycle callback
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
Spring first injects the gateway and then invokes the init method.

Q4. Dependency injection – ambiguity

There are two Notifier implementations present – EmailNotifier and SmsNotifier. Both of these fulfil the Notifier dependency in AlertService. As Spring does not know which one to utilise, it throws a `NoUniqueBeanDefinitionException`. Our application therefore does not start.

We can either declare a default bean or specify which one to use.

Solution 1: Add `@Primary` (default)
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

Solution 2: Add `@Qualifier` (specify explicitly)
```java
@Service
public class AlertService {
private final Notifier notifier;

public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
this.notifier = notifier;
}
}
```
I selected emailNotifier as the default bean name for EmailNotifier.

Q5. IoC

In this case, we are instantiating an AppConfig object. Although we do already have Spring to look after our beans, here we are doing this ourselves. Continually instantiating an AppConfig in this way could result in several connection pools being created. These will not be looked after or shut down by Spring as it did not instantiate them. Further, we lose the benefits of singleton behaviour that is provided by the Spring configuration proxy.

I would inject the DataSource into our service rather than instantiating it.

Solution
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

Q6. JPA entity

A semicolon is missing after the email field. Firstly, this will stop the code from compiling. Secondly, even once fixed, JPA does not automatically recognise which field is the primary key. We must therefore add `@Id`.

To allow Spring to automatically generate an ID I added `@GeneratedValue`. Although getters and setters are a good addition to an object, they are not essential for JPA to access fields. Further, the relevant persistence imports are required. The age field was also retained as it is referenced in question 7.

Solution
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

Q7. JPA repository

The repository should be an interface not a class. Further, the generic type and parameter for the ID must be specified. As student IDs are Long, our repository should be of type `JpaRepository`.

In the findByNameAndAge method, we are looking for an entity by both name and age. However, only the name is supplied. To rectify this, I added an age parameter. Clearly, the entity must also contain an age field. As Spring Data is already managing our interface, it is unnecessary to add a `@Repository` annotation.

Solution
```java
public interface StudentRepository extends JpaRepository {

List findByNameAndAge(String name, int age);
}
```

Q8. JDBC

Initially, I noted that the city value is concatenated directly into our SQL statement. This is susceptible to SQL injection attacks. A better method is to introduce a ‘?’ placeholder in our SQL and supply the city value using a `PreparedStatement`.

Further, JDBC resources are not being closed. Should this method be frequently invoked we may exhaust our connection supply. Fortunately, try-with-resources ensures that resources are closed, whether or not an exception is thrown.

Using raw JDBC
```java
public List getNames(String city) throws SQLException {
String sql = "SELECT name FROM users WHERE city = ?";
List names = new ArrayList<>();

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

By contrast, using `JdbcTemplate` results in less code and we are not responsible for closing the JDBC resources.
```java
public List getNames(String city) {
return jdbcTemplate.queryForList(
"SELECT name FROM users WHERE city = ?", String.class, city);
}
```

Q9. REST API – controller

As this is a REST API we wish to return information in JSON format. For this reason I altered my class from `@Controller` to `@RestController`.

For the GET method, the ID is specified within the URL so we must include `@PathVariable`. Likewise, for the POST method, user details are provided in the request body in JSON format. The `@RequestBody` annotation is thus required to map these details to a User object.

Although field injection could be used, I favour injection via a constructor for the UserService.

Solution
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

Q10. REST API – semantics and error handling

Imagine we attempt to retrieve information for a non-existent product. In the original code, invoking .get() on an empty optional causes an exception to be thrown. Rather than receiving a 404, our client may instead receive a 500 status. Appropriate handling of non-existent products is therefore important.

I would also reconfigure the delete endpoint to `DELETE /api/products/{id}`. As the HTTP verb already indicates the required operation, there is no requirement to further specify this in our URL.

Were a product to be deleted I would respond with a 204 (no content). If however the product could not be located then a 404 status should be returned.

Solution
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
public ResponseEntity delete(@PathVariable Long id) {
if (!repo.existsById(id)) {
return ResponseEntity.notFound().build();
}
repo.deleteById(id);
return ResponseEntity.noContent().build();
}
}
```

Summary

Q | Topic | Problem
--- | --- | ---
1 | Framework | No @SpringBootApplication and import
2 | Stereotypes | Incorrect annotation and non-bean repository
3 | DI | NPE: field injection occurs after construction
4 | DI ambiguity | NoUniqueBeanDefinitionException
5 | IoC | new AppConfig() ignores the container
6 | JPA entity | No @Id annotation and missing semicolon
7 | JPA repository | Interface not used; incorrect generic and parameter types
8 | JDBC | Susceptible to SQL injection; resources not closed
9 | REST controller | Lack of @RestController; absence of @PathVariable and @RequestBody
10 | REST semantics | Calling Optional.get(); delete using POST; inappropriate status codes
