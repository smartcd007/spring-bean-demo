# Copilot Instructions for spring-bean-demo

## Project Overview

This is a **Spring Boot 3.5.7** web application (Java 17) demonstrating Spring bean management and dependency injection. The project uses Maven for build automation and follows standard Spring Boot conventions.

**Key Technologies:**

- Spring Boot 3.5.7
- Java 17
- Maven 3
- Spring MVC/Web (spring-boot-starter-web)
- JUnit 5 (spring-boot-starter-test)

## Architecture & Key Patterns

### Project Structure

```
src/main/java/com/charandeep/springbeandemo/
├── SpringBeanDemoApplication.java    # Application entry point with @SpringBootApplication
src/main/resources/
├── application.properties             # Spring Boot configuration (spring.application.name)
src/test/java/com/charandeep/springbeandemo/
├── SpringBeanDemoApplicationTests.java # Integration tests with @SpringBootTest
```

### Spring Bean Lifecycle & Dependency Injection

This project emphasizes Spring bean management. When implementing features:

- **Component Registration**: Use `@Component`, `@Service`, `@Repository`, `@Controller` annotations for bean registration
- **Dependency Injection**: Use constructor injection (preferred for testability) over field injection
- **Configuration Classes**: Create `@Configuration` classes with `@Bean` methods for complex bean definitions
- **Testing**: Use `@SpringBootTest` for integration tests (see `SpringBeanDemoApplicationTests.java` pattern)

### Minimal Bootstrap Pattern

The `SpringBeanDemoApplication` class demonstrates:

- Single `@SpringBootApplication` annotation (combines `@Configuration`, `@ComponentScan`, `@EnableAutoConfiguration`)
- Minimal `main()` method using `SpringApplication.run()`
- Auto-configuration handles component scanning from the base package `com.charandeep.springbeandemo`

## Build & Development Workflow

### Maven Commands

- **Build**: `./mvnw clean install` - Compiles, runs tests, packages JAR
- **Test**: `./mvnw test` - Runs tests only
- **Run**: `./mvnw spring-boot:run` - Starts the application (default port 8080)
- **Package**: `./mvnw package` - Creates executable JAR in `target/`

### Key Build Files

- `pom.xml` - Manages dependencies (spring-boot-starter-web, spring-boot-starter-test)
- `mvnw` (Unix) / `mvnw.cmd` (Windows) - Maven wrapper scripts (no Maven installation needed)

## Developer Conventions

### Package Structure

All classes follow the package pattern `com.charandeep.springbeandemo.*`:

- Keep new classes within this namespace unless creating a distinct subdomain
- Use lowercase package names following Java conventions

### Configuration

- Application name configured in `application.properties` as `spring.application.name=spring-bean-demo`
- Add environment-specific properties using `application-{profile}.properties` (e.g., `application-dev.properties`)

### Testing

- Test classes follow naming convention: `{Class}Tests.java` (e.g., `SpringBeanDemoApplicationTests.java`)
- Use `@SpringBootTest` for integration tests that need Spring context
- Use plain JUnit 5 `@Test` with assertions for unit tests of individual beans

## Common Tasks

### Adding a REST Controller

1. Create `@RestController` in `src/main/java/com/charandeep/springbeandemo/`
2. Use `@RequestMapping` for base path, `@GetMapping`/`@PostMapping` for endpoints
3. Inject dependencies via constructor
4. Write integration test in `src/test/java/` with `@SpringBootTest`

### Creating a Service Bean

1. Create class with `@Service` annotation
2. Inject dependencies (repositories, other services) via constructor
3. Write business logic
4. Test with `@SpringBootTest` or mock dependencies with `@Mock`

### Running the Application

- Via Maven: `./mvnw spring-boot:run` (convenient for development)
- Via packaged JAR: `java -jar target/spring-bean-demo-0.0.1-SNAPSHOT.jar`
- Default embedded Tomcat runs on `http://localhost:8080`

## Dependencies to Avoid Breaking

- **spring-boot-starter-web**: Required for MVC/REST functionality - don't remove
- **spring-boot-starter-test**: Provides JUnit 5, mocking, assertions - don't downgrade

## References

- [Spring Boot 3.5.7 Documentation](https://docs.spring.io/spring-boot/3.5.7/reference/)
- [Spring Dependency Injection Guide](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Boot Testing](https://docs.spring.io/spring-boot/3.5.7/reference/testing/)
