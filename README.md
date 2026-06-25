# Spring Cloud Config Server & Config Client

## Overview

This project demonstrates centralized configuration management using **Spring Cloud Config Server** and **Spring Cloud Config Client**.

The Config Server retrieves configuration properties from a Git repository and serves them to multiple client applications. The Config Client fetches its configuration during startup from the Config Server.

---

## Architecture

```text
                    +------------------+
                    |   Git Repository |
                    | application.yml  |
                    +--------+---------+
                             |
                             |
                             v
                    +------------------+
                    |  Config Server   |
                    |  Port : 8888     |
                    +--------+---------+
                             |
                             |
                             v
                    +------------------+
                    |  Config Client   |
                    |  Port : 8080     |
                    +------------------+
```

---

## Technologies Used

* Java 17
* Spring Boot
* Spring Cloud Config Server
* Spring Cloud Config Client
* Maven
* Git

---

## Project Structure

```text
config-server/
│
├── src/main/java
├── src/main/resources
│   └── application.yml
└── pom.xml

config-client/
│
├── src/main/java
├── src/main/resources
│   └── application.yml
└── pom.xml
```

---

# Config Server Setup

## Dependencies

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
```

## Main Class

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

## application.yml

```yaml
server:
  port: 8888

spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/your-repository/config-repo
```

---

# Configuration Repository

Create a Git repository containing configuration files.

Example:

```text
config-repo
│
├── greet.yml
└── welcome.yml
```

Example `user-service.yml`

```yaml
app:
  message: Welcome from Config Server
```

---

# Config Client Setup

## Dependencies

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

## application.yml

```yaml
spring:
  application:
    name: user-service

  config:
    import: optional:configserver:http://localhost:8888
```

---

## Reading Properties

```java
@RestController
public class WelcomeController {

    @Value("${app.message}")
    private String message;

    @GetMapping("/msg")
    public String getMessage() {
        return message;
    }
}
```

---

# Running the Application

## Step 1: Start Config Server

```bash
mvn spring-boot:run
```

Verify:

```text
http://localhost:8888/user-service/default
```

Expected Response:

```json
{
  "name": "user-service",
  "profiles": ["default"]
}
```

---

## Step 2: Start Config Client

```bash
mvn spring-boot:run
```

Access:

```text
http://localhost:8080/msg
```

Output:

```text
Welcome from Config Server
```

---

# Configuration Refresh (Optional)

Add Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Controller

```java
@RefreshScope
@RestController
public class WelcomeController {

    @Value("${app.message}")
    private String message;

    @GetMapping("/msg")
    public String getMessage() {
        return message;
    }
}
```

application.yml

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh
```

Refresh Configuration

```bash
POST http://localhost:8080/actuator/refresh
```

---

# API Endpoints

| Endpoint                   | Description                    |
| -------------------------- | ------------------------------ |
| `/msg`                     | Returns configuration property |
| `/actuator/refresh`        | Reloads configuration          |
| `/{application}/{profile}` | Config Server endpoint         |

---

# Benefits of Spring Cloud Config

* Centralized configuration management
* Externalized configuration
* Environment-specific properties
* Dynamic configuration updates
* Easy management of microservices

---

## Author

Siddharth

### Happy Coding 🚀
