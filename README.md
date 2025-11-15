# Spring Bean Demo

A minimal Spring Boot 3.5.7 web application demonstrating Spring bean management, dependency injection, and REST API development with Java 17.

## Overview

This project showcases core Spring Framework concepts:

- **Spring Bean Lifecycle**: Demonstrates how Spring manages bean creation and lifecycle
- **Dependency Injection**: Shows constructor-based dependency injection patterns
- **REST Controllers**: Implements HTTP endpoints using Spring MVC
- **Service Layer**: Separates business logic using `@Service` beans
- **Testing**: Includes unit tests with mocking and MockMvc

## Technology Stack

| Technology | Version |
|-----------|---------|
| Java | 17 |
| Spring Boot | 3.5.7 |
| Maven | 3.9+ |
| JUnit | 5 |
| Mockito | Latest |

## Project Structure

```
spring-bean-demo/
├── src/main/java/com/charandeep/springbeandemo/
│   ├── SpringBeanDemoApplication.java      # Application entry point
│   ├── controller/
│   │   └── HelloController.java            # REST controller with @GetMapping
│   └── service/
│       └── MessageService.java             # Service bean with business logic
├── src/main/resources/
│   └── application.properties              # Spring Boot configuration
├── src/test/java/com/charandeep/springbeandemo/
│   ├── SpringBeanDemoApplicationTests.java # Integration tests
│   └── controller/
│       └── HelloControllerTests.java       # Controller layer tests
├── pom.xml                                 # Maven configuration
└── README.md                               # This file
```

## Getting Started

### Prerequisites

- **Java 17+** installed and configured
- **Maven 3.9+** (or use the included Maven wrapper `mvnw`)
- A terminal/command prompt

### Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd spring-bean-demo
   ```

2. **Build the project:**
   ```bash
   ./mvnw clean install
   ```

   This command:
   - Compiles the source code
   - Runs all tests
   - Packages the application as a JAR

## Running the Application

### Option 1: Using Maven (Development)

Start the application with Spring Boot's embedded Tomcat server:

```bash
./mvnw spring-boot:run
```

The server starts on `http://localhost:8080` by default.

### Option 2: Using Packaged JAR (Production)

1. Build the package:
   ```bash
   ./mvnw package
   ```

2. Run the JAR:
   ```bash
   java -jar target/spring-bean-demo-0.0.1-SNAPSHOT.jar
   ```

## API Endpoints

### GET /hello

Returns a greeting message from the MessageService.

**Request:**
```bash
curl http://localhost:8080/hello
```

**Response:**
```
Hello from MessageService!
```

**Status Code:** `200 OK`

## Running Tests

Run all tests in the project:

```bash
./mvnw test
```

### Test Coverage

1. **HelloControllerTests** (`src/test/java/.../controller/HelloControllerTests.java`)
   - Tests the `/hello` endpoint
   - Uses `@WebMvcTest` for controller-only testing
   - Mocks `MessageService` using `@MockitoBean`
   - Verifies HTTP response status and content

2. **SpringBeanDemoApplicationTests** (`src/test/java/.../SpringBeanDemoApplicationTests.java`)
   - Integration test that loads the full Spring context
   - Uses `@SpringBootTest`
   - Verifies the application context loads successfully

### Test Output Example

```
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Architecture & Design Patterns

### Dependency Injection

The `HelloController` uses **constructor injection** to receive the `MessageService` bean:

```java
@RestController
public class HelloController {
    private final MessageService messageService;

    public HelloController(MessageService messageService) {
        this.messageService = messageService;
    }
    
    @GetMapping("/hello")
    public String hello() {
        return messageService.getMessage();
    }
}
```

**Benefits:**
- ✅ Immutability: Dependencies are final
- ✅ Testability: Easy to mock for unit tests
- ✅ Clarity: Required dependencies are explicit

### Bean Registration

Spring automatically discovers and registers components:

- `@SpringBootApplication`: Enables component scanning and auto-configuration
- `@Service`: Registers `MessageService` as a Spring bean
- `@RestController`: Registers `HelloController` as a REST endpoint bean

## Configuration

Application configuration is managed in `src/main/resources/application.properties`:

```properties
spring.application.name=spring-bean-demo
```

### Adding Environment-Specific Configuration

Create profile-specific property files:

- `application-dev.properties` (development profile)
- `application-prod.properties` (production profile)

Run with a profile:
```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
```

## Development Workflow

### Adding a New Endpoint

1. Inject required services via constructor in the controller
2. Add a new `@GetMapping` or `@PostMapping` method
3. Write tests in `HelloControllerTests.java`
4. Run `./mvnw test` to verify

### Adding a New Service

1. Create a class with `@Service` annotation
2. Inject dependencies via constructor
3. Implement business logic
4. Write integration tests using `@SpringBootTest`

## Troubleshooting

### Application Won't Start

**Error:** `Failed to bind to port 8080`

**Solution:** Change the port in `application.properties`:
```properties
server.port=8081
```

### Tests Fail to Run

**Error:** `BUILD FAILURE` during `./mvnw test`

**Solution:**
1. Ensure Java 17+ is installed: `java -version`
2. Clear Maven cache: `./mvnw clean`
3. Rebuild: `./mvnw test`

### Maven Wrapper Issues

**Error:** `mvnw: command not found` (on macOS/Linux)

**Solution:** Make the wrapper executable:
```bash
chmod +x mvnw
```

## References

- [Spring Boot 3.5.7 Documentation](https://docs.spring.io/spring-boot/3.5.7/reference/)
- [Spring Dependency Injection Guide](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Boot Testing Guide](https://docs.spring.io/spring-boot/3.5.7/reference/testing/)
- [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)

## License

This project is provided as-is for educational and demonstration purposes.

## Author

Created as a demonstration of Spring Boot best practices and bean management patterns.
