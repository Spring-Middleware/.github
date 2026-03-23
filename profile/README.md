# Spring Middleware

**Spring Middleware** is a modular Java framework designed to build distributed microservice platforms with consistent infrastructure patterns.

It provides a **registry-driven architecture** that standardizes how services communicate, discover each other, and expose APIs across a platform.

---

## 🚀 Key Capabilities

- **Service Discovery & Registry**
    - Centralized registry acting as a control plane
    - Dynamic service topology management
    - Node health monitoring and automatic cleanup

- **Declarative Service Communication**
    - Annotation-driven client generation
    - Automatic endpoint resolution
    - Distributed request context propagation
    - Standardized remote error handling

- **GraphQL Support**
    - Schema registration and discovery
    - Foundation for federation and composition
    - Integration-ready architecture for gateway evolution

- **Infrastructure Integrations**
    - Redis (Redisson)
    - MongoDB
    - RabbitMQ (auto topology provisioning)
    - JPA dynamic queries

- **Security**
    - API Key, Basic Auth, JWT, OIDC
    - Declarative protected paths configuration
    - Pluggable security resolution strategies

- **Observability & Resilience**
    - Structured error propagation
    - Fail-fast behavior
    - Retry and recovery patterns
    - Distributed tracing support

---

## 🧩 Architecture

Spring Middleware follows a **registry-driven microservice architecture**:

- A central **Registry Service** acts as the control plane
- Services register:
    - REST endpoints
    - GraphQL schemas
    - Node instances
- Clients dynamically resolve service locations at runtime

This enables:
- Loose coupling between services
- Runtime adaptability
- High resilience in distributed environments

---

## 📦 Distribution

Published on Maven Central:

io.github.spring-middleware:bom

Example:

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.github.spring-middleware</groupId>
            <artifactId>bom</artifactId>
            <version>latest</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

---

## 🛠 Tech Stack

- Java 21 (Virtual Threads ready)
- Spring Boot 3.x
- Spring Security
- GraphQL
- Redis / MongoDB
- RabbitMQ
- Docker / Kubernetes

---

## 🎥 Demo

- Distributed services with dynamic discovery
- Fail-fast behavior when nodes are down
- Automatic recovery when nodes come back
- Registry synchronization across nodes

---

## 📚 Philosophy

Spring Middleware is built around a simple idea:

> Microservice architecture should be **consistent, observable, and platform-driven**, not reinvented in every service.

---

## 🔗 Links

- GitHub: https://github.com/spring-middleware
- Maven Central: https://central.sonatype.com/artifact/io.github.spring-middleware/bom

---

## 👤 Author

Fernando Guardiola Ruiz  
Software Architect | Distributed Systems | Microservices Platforms

---

## ⭐ Contributing

This project is evolving. Contributions, feedback, and discussions are welcome.