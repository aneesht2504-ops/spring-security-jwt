# Spring Security JWT Project – Complete Learning Guide

This project is a Spring Boot application that demonstrates JWT-based authentication and authorization using Spring Security. It includes:

- User registration and login
- JWT access token generation
- Refresh token rotation
- Secure access to employee endpoints
- Database-backed user and refresh-token persistence
- Stateless Spring Security configuration

The focus is not just “login and logout,” but the complete request flow from HTTP request to database fetch to authorization decisioggb g bghn.

---

## 1. Project Goal

The application is built to protect resources with authentication and authorization. A user signs up, signs in, receives a JWT access token and refresh token, and then sends that token in the Authorization header for access to protected endpoints.

This is a classic Backend API design pattern for modern applications.

---

## 2. High-Level Architecture

At a high level, this project follows this flow:

1. Client sends request to API.
2. Spring Security intercepts the request.
3. JWT filter checks Authorization header.
4. JWT is validated using the secret key.
5. User is loaded from the database.
6. Authentication is stored in Spring Security Context.
7. Controller handles the request.
8. Service layer executes business logic.
9. Repository layer interacts with MySQL.
10. Response is sent back to the client.

A simplified flow:

```mermaid
flowchart TD
    A[Client] --> B[Controller]
    B --> C[Service Layer]
    C --> D[Repository Layer]
    D --> E[(MySQL Database)]

    F[HTTP Request] --> G[Security Filter Chain]
    G --> H[JwtAuthenticationFilter]
    H --> I[JwtService]
    I --> J[UserRepository]
    J --> E
    H --> K[SecurityContext]
    K --> B
```

---

## 3. Repository Structure

This is the actual project layout:

```text
spring-security-jwt/
├── pom.xml
├── README.md
├── learning.md
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── jwt/
│   │   │               ├── SpringSecurityJwtApplication.java
│   │   │               ├── config/
│   │   │               │   ├── JwtAuthenticationEntryPoint.java
│   │   │               │   ├── JwtAuthenticationFilter.java
│   │   │               │   ├── ModelMapperConfig.java
│   │   │               │   └── SecurityConfig.java
│   │   │               ├── controller/
│   │   │               │   ├── AuthController.java
│   │   │               │   └── EmployeeController.java
│   │   │               ├── dto/
│   │   │               │   ├── EmployeeDto.java
│   │   │               │   ├── RefreshTokenRequest.java
│   │   │               │   ├── SignInRequest.java
│   │   │               │   ├── SignUpRequest.java
│   │   │               │   ├── TokenResponse.java
│   │   │               │   └── UserDto.java
│   │   │               ├── entity/
│   │   │               │   ├── Employee.java
│   │   │               │   ├── RefreshToken.java
│   │   │               │   └── User.java
│   │   │               ├── repository/
│   │   │               │   ├── EmployeeRepository.java
│   │   │               │   ├── RefreshTokenRepository.java
│   │   │               │   └── UserRepository.java
│   │   │               └── service/
│   │   │                   ├── AuthService.java
│   │   │                   ├── EmployeeService.java
│   │   │                   ├── JwtService.java
│   │   │                   ├── RefreshTokenService.java
│   │   │                   └── impl/
│   │   │                       ├── AuthServiceImpl.java
│   │   │                       ├── EmployeeServiceImpl.java
│   │   │                       ├── JwtServiceImpl.java
│   │   │                       └── RefreshTokenServiceImpl.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-local.properties
│   │       ├── application-dev.properties
│   │       └── application-prod.properties
└── target/
```

---

## 4. Dependency and Technology Stack

The project uses the following technologies:

- Java 17
- Spring Boot 3.3.1
- Spring Web
- Spring Data JPA
- Spring Security
- MySQL
- JWT (jjwt library)
- Lombok
- ModelMapper

Important dependency in `pom.xml`:

- `spring-boot-starter-security`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-web`
- `jjwt-api`, `jjwt-impl`, `jjwt-jackson`
- `mysql-connector-j`
- `modelmapper`

This means the app is full backend API powered by Spring Boot and secured by Spring Security.

---

## 5. Core Application Setup

### `SpringSecurityJwtApplication.java`

This is the top-level Spring Boot launcher class.

Its job is simply to start the Spring Boot application:

```java
@SpringBootApplication
public class SpringSecurityJwtApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringSecurityJwtApplication.class, args);
    }
}
```

This bootstraps:

- Spring context
- Auto-configuration
- Security configuration
- JPA repository scanning
- Bean creation

---

## 6. Database and Entity Layer

### `User` Entity

The `User` entity is the main identity object.

It implements `UserDetails`, which is required by Spring Security.

Key logic:

- `id` is the primary key
- `email` is unique
- `password` is stored encoded
- `role` is stored like `ROLE_USER`
- `getAuthorities()` returns a Spring Security authority list
- `getUsername()` returns email

This is critical because Spring Security’s authentication process needs an object implementing `UserDetails`.

```java
@Entity
@Table(name = "users")
public class User implements UserDetails {
    ...
}
```

### `RefreshToken` Entity

This entity stores refresh tokens in the database.

Fields:

- `id`
- `token`
- `expiryDate`
- `user`

It represents a DB-managed refresh token that can be revoked or invalidated when needed.

### `Employee` Entity

This entity represents employee records created by a user.

Important relation:

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id", nullable = false)
private User user;
```

This means each employee belongs to a specific user. The user owns the employee data.

---

## 7. Repository Layer

Repository classes are interfaces extending `JpaRepository`.

### `UserRepository`

Purpose:

- store the user
- find by email
- check if email exists
- find by id

Example methods:

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    boolean existsByEmail(String email);
}
```

### `RefreshTokenRepository`

Purpose:

- save and fetch a refresh token
- find by token
- find token by user
- delete token by user id or user object

### `EmployeeRepository`

Purpose:

- persist employee records
- fetch employee list for a given user

```java
List<Employee> findByUser(User user);
```

This is how the app enforces that users see only their own employee records.

---

## 8. DTO Layer

DTOs are used to separate API payloads from database entities.

Examples:

- `SignUpRequest`
- `SignInRequest`
- `RefreshTokenRequest`
- `TokenResponse`
- `UserDto`
- `EmployeeDto`

Why this matters:

- Avoid leaking internal entity fields directly
- Prevent accidental exposure of password fields
- Keep API contracts cleaner and safer

---

## 9. Security Configuration

### `SecurityConfig.java`

This is the central security class.

Key beans:

- `UserDetailsService`
- `PasswordEncoder`
- `AuthenticationProvider`
- `AuthenticationManager`
- `SecurityFilterChain`

Important rules configured here:

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/auth/**", "/error").permitAll()
    .anyRequest().authenticated()
)
```

This means:

- auth endpoints are public
- all other endpoints require authentication

It also adds:

```java
.addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
```

This places our custom JWT authentication filter before Spring’s default username-password authentication filter.

The security filter chain also disables CSRF because this is a stateless API using JWTs.

```java
.csrf(AbstractHttpConfigurer::disable)
.sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
```

This is the classic stateless REST API design.

---

## 10. JWT Service Layer

### `JwtService.java`

This interface defines the JWT operations.

Methods typically include:

- `generateToken(UserDetails userDetails)`
- `extractUsername(String token)`
- `isTokenValid(String token, UserDetails userDetails)`

### `JwtServiceImpl.java`

This is where the JWT is actually created and validated.

Important behavior:

- Secret key loaded from `application.properties`
- Expiration time configured using `security.jwt.expiration-time`
- Subject is set to `userId` instead of email
- JWT is signed using HMAC SHA key
- Token is checked for expiration before acceptance

The JWT is built using the JJWT library:

```java
return Jwts.builder()
    .claims(extraClaims)
    .subject(subject)
    .issuedAt(new Date(System.currentTimeMillis()))
    .expiration(new Date(System.currentTimeMillis() + jwtExpiration))
    .signWith(getSignInKey())
    .compact();
```

The project stores the subject as:

```java
subject = String.valueOf(((User) userDetails).getId());
```

This means the JWT identifies the user by their database ID.

---

## 11. JWT Authentication Filter

### `JwtAuthenticationFilter.java`

This is the heart of the authentication process.

It extends `OncePerRequestFilter`, which guarantees it runs once per request.

Key steps:

1. Read the `Authorization` header.
2. Check if it starts with `Bearer `.
3. Extract JWT text after `Bearer `.
4. Parse token and get username/subject.
5. If no authentication already exists in the security context, validate the token.
6. Load user using `userRepository`.
7. If token valid, create a `UsernamePasswordAuthenticationToken`.
8. Set it in `SecurityContextHolder`.
9. Continue processing the request.

Important lines:

```java
String authHeader = request.getHeader("Authorization");
if (authHeader == null || !authHeader.startsWith("Bearer ")) {
    filterChain.doFilter(request, response);
    return;
}
```

Then:

```java
UserDetails userDetails = this.userRepository.findById(userId).orElse(null);
if (userDetails != null && jwtService.isTokenValid(jwt, userDetails)) {
    UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
        userDetails,
        null,
        userDetails.getAuthorities()
    );
    SecurityContextHolder.getContext().setAuthentication(authToken);
}
```

This tells Spring:

> “This request is authenticated as user X; allow the rest of the pipeline to proceed.”

---

## 12. Authentication Entry Point

### `JwtAuthenticationEntryPoint.java`

This class handles unauthorized requests.

If a user tries to access a protected API without a valid token, it triggers an authentication exception.

In normal behavior, when security denies access, the response is a 401 Unauthorized error.

---

## 13. Auth Flow End-to-End

Now let’s map the actual authentication flow from start to finish.

### A. User Signup

Endpoint:

```http
POST /api/auth/signup
```

#### Flow

1. Client sends `SignUpRequest` JSON with name, email, password, address, salary.
2. `AuthController.signup(...)` receives it.
3. `AuthServiceImpl.signup(...)` runs.
4. Checks if email already exists.
5. If no duplicate, it creates a new `User` entity.
6. Password is encoded using `BCryptPasswordEncoder`.
7. User is saved to the database.
8. Response returns a `UserDto`.

Example code:

```java
User user = User.builder()
    .name(signUpRequest.getName())
    .email(signUpRequest.getEmail())
    .password(passwordEncoder.encode(signUpRequest.getPassword()))
    .address(signUpRequest.getAddress())
    .salary(signUpRequest.getSalary())
    .role("ROLE_USER")
    .build();
```

This creates a normal user role.

### B. User Signin

Endpoint:

```http
POST /api/auth/signin
```

#### Flow

1. Client sends email + password.
2. `AuthenticationManager` authenticates using `DaoAuthenticationProvider`.
3. It uses `UserDetailsService` to fetch user by email.
4. Password is compared with the stored encoded password.
5. If correct, `JwtService.generateToken(user)` generates an access token.
6. `RefreshTokenService.createRefreshToken(user.getId())` creates and stores a refresh token.
7. Response includes:
   - accessToken
   - refreshToken
   - userId
   - email

Example response:

```json
{
  "accessToken": "...",
  "refreshToken": "...",
  "userId": 1,
  "email": "user@example.com"
}
```

---

## 14. Refresh Token Flow

Endpoint:

```http
POST /api/auth/refresh
```

### Refresh Token Service

`RefreshTokenServiceImpl` performs:

- find refresh token by token value
- verify if it is expired
- delete expired tokens
- create new refresh tokens

The flow is:

1. Client sends refresh token.
2. Repository checks if that refresh token exists.
3. `verifyExpiration()` checks `expiryDate`.
4. If valid, get the linked `User`.
5. Generate a new access token.
6. Rotate the refresh token by creating a new one and replacing the old one.
7. Return both tokens to client.

This is important for security and session continuity.

---

## 15. Employee Protected Endpoints

### `EmployeeController.java`

This controller is under `/api/employees`.

Endpoints:

- `POST /api/employees` – create employee
- `GET /api/employees` – list employees for authenticated user

These endpoints are protected by the global security config because not under `/api/auth/**` and require valid JWT authentication.

### `EmployeeServiceImpl.createEmployee()`

This service retrieves the authenticated user from the security context:

```java
Object principal = SecurityContextHolder.getContext().getAuthentication().getPrincipal();
```

Then it maps the employee DTO to an entity and sets the authenticated user as the owner of the employee.

### `EmployeeServiceImpl.getAllEmployees()`

It fetches the currently authenticated user and loads employees for that user only:

```java
List<Employee> employees = employeeRepository.findByUser(user);
```

This ensures users cannot access another user’s employee list.

---

## 16. Full Request Lifecycle Example

### Example: Request to create employee

Request:

```http
POST /api/employees
Authorization: Bearer <JWT>
```

Flow:

1. Request enters Spring Boot server.
2. Filter chain begins.
3. `JwtAuthenticationFilter` checks Authorization header.
4. JWT is extracted and verified.
5. Subject = userId is read.
6. `UserRepository.findById(userId)` loads the user.
7. `isTokenValid()` confirms JWT signature and expiration.
8. `SecurityContext` receives authentication.
9. Request reaches `EmployeeController.createEmployee()`.
10. `EmployeeServiceImpl.createEmployee()` loads principal from context.
11. Service saves employee tied to the authenticated user.
12. Database persists employee row with `user_id` foreign key.
13. Response is returned to the client.

This is the central architecture pattern of the whole project.

---

## 17. Why this Project Matters Conceptually

This project demonstrates the following backend design patterns:

- JWT authentication
- Refresh-token rotation
- Stateless API protection
- Spring Security configuration
- Role-based access control preparation
- JPA entity-to-repository flow
- Service-based domain logic separation
- DTO-based request/response contracts

These are the same concepts used in production applications like:

- user management systems
- admin dashboards
- e-commerce APIs
- SaaS backends
- microservice auth gateways

---

## 18. Important Security Note

This project is a good educational example, but in production you should also add:

- HTTPS only
- stronger password rules
- logout revocation strategy
- token blacklist/Redis support
- rate limiting
- audit logging
- CSRF protection if using cookies
- proper role/authority-based authorization
- environment-specific secret management

---

## 19. `application.properties` Configuration

The project uses:

```properties
spring.application.name=spring-security-jwt
spring.profiles.active=local
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

security.jwt.secret-key=3cfa76f114ea762bc1050e685f02d4e8c1ea9c4266f8e7b1a20bf77a06c8b939
security.jwt.expiration-time=3600000
security.jwt.refresh-expiration-time=604800000
```

This means:

- database schema gets auto-created/updated
- SQL logs appear in console
- JWT secret is used to sign tokens
- access token lives for 1 hour
- refresh token lives for 7 days

---

## 20. End-to-End Repository Flow Summary

Here is the full flow in a single sequence:

1. User signs up.
2. User table stores encoded password.
3. User signs in.
4. AuthenticationManager validates credentials.
5. JWT is generated.
6. Refresh token is created and stored in DB.
7. Client receives token pair.
8. Client sends JWT in Authorization header.
9. `JwtAuthenticationFilter` validates token.
10. `UserRepository` loads the correct user.
11. SecurityContext sets authenticated principal.
12. Protected endpoint runs.
13. Service retrieves authenticated user.
14. Repository retrieves data tied to that user.
15. Controller sends JSON result to client.

This is the complete repository and security flow for this project.

---

## 21. Recommended Learning Path

If you want to understand this project deeply, read in this order:

1. `application.properties`
2. `SecurityConfig.java`
3. `User.java`
4. `UserRepository.java`
5. `AuthController.java`
6. `AuthServiceImpl.java`
7. `JwtServiceImpl.java`
8. `JwtAuthenticationFilter.java`
9. `RefreshTokenServiceImpl.java`
10. `EmployeeController.java`
11. `EmployeeServiceImpl.java`
12. `Employee.java`

This gives you the real architecture in a clean learning progression.

---

## 22. In One Sentence

This project is a complete example of a stateless JWT-based Spring Boot API where users authenticate with credentials, receive access and refresh tokens, and are authorized using a custom Spring Security filter before interacting with database-backed employee resources.

---

## 23. Final Notes

If you want to improve or extend this project later, good next steps are:

- add roles and admin endpoints
- add logout support
- add refresh-token revocation blacklist
- add email verification
- add unit/integration tests
- add DTO validation with Bean Validation
- add Swagger/OpenAPI docs

This project is an excellent starting point for becoming comfortable with real-world Spring Security, JWT, and repository-driven backend design.
